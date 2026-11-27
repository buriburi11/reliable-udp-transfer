# Reliable File Transfer over UDP

A TCP-style reliable transport, built on top of UDP in Java 21. The sender splits a file into 1,000-byte segments and pushes them through a lossy, delaying, reordering proxy to a receiver. It recovers from loss with:

- a **sliding window** with cumulative ACKs
- **slow start and congestion avoidance** (AIMD on `cwnd`)
- a **Jacobson/Karels** adaptive retransmission timeout, plus **Karn's algorithm** (no RTT samples taken from retransmitted segments)
- **fast retransmit** on the third duplicate ACK
- exponential RTO backoff on timeout

```text
sender ──DATA──▶ proxy (drop / delay / jitter / reorder / bandwidth cap) ──▶ receiver
       ◀──ACK───                                                       ◀──
```

## What I built vs. what was provided

This was Project 2 for a computer networks course. The instructor supplied the starter environment and gave permission to publish it.

**I implemented** the sender's protocol logic in `sender.java`:

| Method | Responsibility |
|---|---|
| `sendStep()` | One tick of the send loop: fill the window, check the single DATA timer, fire timeout recovery, choose the next poll delay |
| `fillWindow()` | Send while `nextSeqNum < base + min(cwnd, maxWindow)`; start the timer only when the flight goes from empty to non-empty |
| `handleAck()` | Classify a raw ACK as advancing, duplicate, or stale |
| `handleAdvancingAck()` | Slide `base`, take a Karn-eligible RTT sample, credit `cwnd`, restart or stop the timer |
| `handleDuplicateAck()` | Count duplicate ACKs; on the third, halve `ssthresh`, set `cwnd`, retransmit `base` once per loss event |
| `handleTimeout()` | Double the RTO, set `cwnd` to 1, retransmit the whole outstanding flight |
| `applyAckCredits()` | Slow start (+1 per ACKed segment) below `ssthresh`, additive increase above it |
| `updateRtt()` | `SRTT`/`RTTVAR` smoothing (α = 1/8, β = 1/4) and `RTO = SRTT + 4·RTTVAR`, clamped to 100 ms–60 s |

**Provided by the instructor:**
- `proxy.java` and `receiver.java`
- `test-transfer.sh`
- the sender's startup and argument parsing, its socket I/O (`transmitFirst`, `retransmit`, the ACK reader thread) and its log formats
- the test inputs `test.txt`, `empty.bin`, `medium.bin` and `long.bin`

The receiver is **Go-Back-N**: it discards out-of-order segments and re-ACKs the last in-order one. That shapes how loss recovery behaves (see below).

## A loss, traced

Here `long.bin` (48 segments) is sent with a 15 ms delay, a window cap of 8, and segment 5 dropped once by the proxy:

```bash
MAX_WINDOW=8 bash test-transfer.sh long.bin --delay-ms 15 --drop-data-once 5
```

```text
ACK ack=4 rtt=34.682
CWND cwnd=6 ssthresh=64 phase=slow_start
DUP_ACK ack=4 count=1          ← segments 6, 7, 8 arrive; receiver still wants 5
DUP_ACK ack=4 count=2
DUP_ACK ack=4 count=3
FAST_RETRANSMIT seq=5          ← third duplicate: resend 5 without waiting for the timer
CWND cwnd=3 ssthresh=3 phase=congestion_avoidance
RESEND seq=5 reason=fast_retransmit
ACK ack=5                      ← hole filled, but Go-Back-N threw away 6–10
TIMEOUT base=6 resending=5 rto_before=100.000 rto_after=200.000
RESEND seq=6 reason=timeout
...
STATS segments_sent=48 retransmissions=6 dup_acks=5 timeouts=1 final_cwnd=8 avg_rtt=33.631
PASS: received bytes match long.bin
```

Fast retransmit repairs the hole in one round trip. Because the receiver doesn't buffer future segments, the rest of the flight still has to come back on the timer.

## Bugs I fixed

Commit `19170ca` fixed two bugs in my first full implementation (`e88e848`). I re-ran `e88e848` on the trace above to confirm both. Run unmodified, it crashes on the first ACK (the second bug), so to see the first bug on its own I ran it with only the RTTVAR fix patched in:

- **Fast retransmit could never fire.** The once-per-loss guard was inverted: `fastRetransmittedBase == base` instead of `!=`. Since `fastRetransmittedBase` starts at −1, the condition was never true. On the trace above, the old sender logs five duplicate ACKs, never retransmits, and waits out the full RTO before resending all six outstanding segments.
- **The first RTT sample crashed the sender.** `updateRtt()` set `estimatedRttMs` on the first sample but left `deviationMs` as `null`. Computing `SRTT + 4·RTTVAR` then unboxed a null `Double`, threw inside the ACK-reader thread, and the transfer died with `Error: ACK reader failed`. The fix initializes `RTTVAR = sample / 2`, as RFC 6298 specifies.

## What I would improve next

- **SACK-style recovery.** With a selective-repeat receiver and SACK blocks, a single loss would cost one retransmission instead of a fast retransmit plus a timeout.
- **Fast recovery (NewReno).** Inflate `cwnd` on each additional duplicate ACK so the sender keeps sending during recovery instead of stalling.

## Requirements

- Java 21 or later (the scripts use Java source-file mode with `--source 21`)
- Bash and the standard `timeout`, `cmp`, and `realpath` utilities to run the
  integration script

No separate compilation or dependency installation is needed.

## Quick test

From the project directory, run:

```bash
bash test-transfer.sh test.txt
```

The script starts a receiver and proxy on local ports, runs the sender, and
checks that the received bytes exactly match the input. On success it prints
`PASS`. It also prints the temporary directory containing logs and the received
file; inspect `sender.log`, `proxy.err`, and `receiver.log` there to see the
transfer behavior.

To exercise recovery from a dropped DATA segment:

```bash
MAX_WINDOW=2 bash test-transfer.sh medium.bin --delay-ms 15 --drop-data-once 1
```

The script accepts an input file followed by any supported proxy options. Its
defaults can be overridden with `MAX_WINDOW`, `DEADLINE`, `RECEIVER_PORT`, and
`PROXY_PORT` environment variables.

## Run the components manually

Open three terminals in the project directory. Use ports that are available on
your machine.

1. Start the receiver, giving it an existing output directory:

   ```bash
   mkdir -p received
   java --source 21 receiver.java 9002 received --verbose
   ```

2. Start the proxy and configure it to forward to the receiver:

   ```bash
   java --source 21 proxy.java \
     --listen-port 9001 \
     --receiver-host 127.0.0.1 \
     --receiver-port 9002 \
     --verbose
   ```

3. Start the sender with the proxy address and the file to transfer:

   ```bash
   java --source 21 sender.java 127.0.0.1 9001 test.txt --verbose
   ```

The receiver writes a completed transfer as `<transfer-id>.received` in the
output directory. The sender prints transfer events and summary statistics.
For a repeatable transfer ID, add `--transfer-id <id>` to the sender command.

## Command-line options

### Sender

```text
java --source 21 sender.java <proxy_host> <proxy_port> <file_path> [options]
```

- `--max-window <segments>`: maximum sender window, from 1 to 32 (default 32)
- `--transfer-id <id>`: use a chosen transfer ID; allowed characters are
  letters, digits, `.`, `_`, and `-` (1 to 64 characters)
- `--verbose`: enable additional diagnostics
- `--help`: print usage

The sender divides the file into segments of up to 1,000 bytes. A file may
contain up to 65,535 segments.

### Proxy

Required options:

- `--listen-port <port>`
- `--receiver-host <host>`
- `--receiver-port <port>`

Optional network simulation options:

- `--data-loss <0..100>` and `--ack-loss <0..100>`: randomly drop DATA or ACK
  packets by percentage
- `--delay-ms <milliseconds>` and `--jitter-ms <milliseconds>`: add delay
- `--reorder-percent <0..100>` and `--reorder-extra-ms <milliseconds>`: reorder
  packets by adding extra delay to selected packets
- `--bandwidth-kbps <rate>`: limit bandwidth
- `--drop-data-once <seq[,seq...]>` and `--drop-ack-once <ack[,ack...]>`: drop
  selected sequence numbers once
- `--seed <number>`: make random network simulation repeatable
- `--verbose`: print proxy diagnostics

## Files

- `sender.java`: reads and segments a file, tracks ACKs and timers, and
  retransmits data as needed
- `proxy.java`: forwards traffic between sender and receiver and can simulate
  packet loss, delay, reordering, and bandwidth limits
- `receiver.java`: reassembles segments, verifies the completed file, and
  writes it to the output directory
- `test-transfer.sh`: starts a local receiver and proxy, runs a transfer, and
  verifies the output against the input
