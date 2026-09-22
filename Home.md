# UART

A configurable UART transmitter and receiver in Verilog, verified with
randomized stimulus and a functional coverage model.

This page covers the reasoning behind the design, the parts of UART that
are easy to get wrong, and what the verification actually proves.

---

## 1. Overview

| | |
|---|---|
| Frame | 1 start bit, 5–8 data bits (LSB first), optional parity, 1–2 stop bits |
| Configurable at runtime | baud divisor, data bits, parity on/off and even/odd, stop bits |
| Oversampling | 16x |
| Error detection | parity error, framing error |
| Language | Verilog |
| Verification | cocotb, 7 test groups, 16/16 functional coverage bins |
| Lint | clean under `verilator --lint-only -Wall` |

---

## 2. Why 16x oversampling

UART is asynchronous: there is no shared clock between the two ends,
only an agreed baud rate. The receiver has to work out, from the signal
alone, where each bit begins and ends.

The baud generator produces a tick at **16 times** the baud rate. The
receiver then:

1. waits for the line to fall (a candidate start bit),
2. counts **8 ticks** — half a bit time — and looks again,
3. if the line is still low, it is now aligned to the **middle** of the
   start bit,
4. from there, every 16 ticks lands in the middle of a data bit.

Sampling in the middle is what gives tolerance to baud-rate mismatch
between transmitter and receiver: the sample point can drift by nearly
half a bit before it falls off the end of the bit.

Step 2 doubles as **glitch rejection**. If the line has gone high again
by the mid-start check, the falling edge was noise and the receiver
returns to idle rather than decoding a garbage frame. There is a test
for exactly this (`test_start_bit_glitch_rejected`).

---

## 3. The 2-flop synchroniser

The `rx` pin is driven by a completely different clock domain — often a
different chip. A signal that changes close to a clock edge can put a
flip-flop into a metastable state, where its output is neither 0 nor 1
for some time.

```verilog
always @(posedge clk or negedge rst_n) begin
    if (!rst_n) begin
        rx_meta <= 1'b1;
        rx_sync <= 1'b1;
    end else begin
        rx_meta <= rx;        // may go metastable
        rx_sync <= rx_meta;   // given a full cycle to settle
    end
end
```

Nothing in the design looks at `rx` directly; everything uses `rx_sync`.
**This is the single most likely thing to be asked about in an
interview**, because it is the standard clock-domain-crossing question
and a UART is where most people meet it first.

Note the reset value is 1, not 0 — the UART idle state is high, and
resetting to 0 would look like a start bit.

---

## 4. Baud rate configuration

```
divisor = round(clk_freq / (baud * 16))
```

For example, at 50 MHz and 115200 baud: 50e6 / (115200 × 16) ≈ 27.

The divisor is a **runtime input, not a parameter**, so the baud rate can
be reprogrammed without resynthesising. That matters for a peripheral
that may need to talk to devices at different speeds.

The 16x factor means there is always some rounding error. At 50 MHz /
115200 the exact value is 27.13, so the real rate is about 0.5% off —
well inside the ~2% a UART tolerates, but worth knowing that the error
exists and where it comes from.

---

## 5. Module map

| File | Role |
|---|---|
| `rtl/baud_gen.v` | counter producing the 16x-baud tick |
| `rtl/uart_tx.v` | transmit FSM, shift register, parity accumulator |
| `rtl/uart_rx.v` | synchroniser, sampling FSM, shift register, error flags |
| `rtl/uart_top.v` | ties them together, shares one baud generator |

---

## 6. Transmitter details

FSM: `IDLE → START → DATA → PARITY → STOP1 → STOP2 → IDLE`, advancing one
bit every 16 ticks.

Two details worth pointing out:

- **Configuration is latched when a frame starts.** If the host changes
  the parity setting mid-frame, the frame in flight is unaffected. Only
  the next one picks up the new format.
- **`tx_start` is ignored while `tx_busy` is high.** A sender only has to
  wait for `tx_done` (or `!tx_busy`) before starting the next byte. The
  testbench hammers `tx_start` with a different byte mid-frame and
  checks the frame is not corrupted.

---

## 7. Receiver details

FSM: `IDLE → START → DATA → PARITY → STOP → IDLE`.

Bits arrive LSB first and shift in from the MSB end, so the payload has
to be right-aligned at the end:

```verilog
rx_data <= shreg >> (4'd8 - data_bits);
```

With 8 data bits this shifts by zero; with 5 it shifts by three.

Error flags, valid alongside `rx_valid`:

| Flag | Meaning | Usual cause |
|---|---|---|
| `parity_err` | received parity bit disagrees with computed parity | line noise, or mismatched parity settings |
| `frame_err` | the stop bit was not high | baud-rate mismatch, or the sender stopped mid-frame |

The payload is still delivered when an error is flagged, so the caller
decides what to do with it.

---

## 8. Verification

7 test groups, all passing. Two things about the approach are worth
noting:

**The receiver is checked against an independent model.** A testbench
that only loops `tx` into `rx` proves the two halves agree with each
other — including agreeing on a *wrong* interpretation of the protocol.
So the error-injection tests use a small **software UART written in
Python** that bit-bangs frames directly onto the `rx` pin. That also
makes it possible to send deliberately malformed frames, which the
transmitter would never produce.

**Functional coverage is measured, not assumed.** The randomized test
sweeps all 24 legal configurations (5–8 data bits × none/even/odd parity
× 1–2 stop bits) with several payloads each, and prints a coverage
report at the end:

```
coverage: 16/16 bins (100.0%)
```

Bins cover data-bit widths, parity modes, stop-bit counts, payload
classes (zero / max / low / high) and error classes (clean / parity /
framing).

| Test | What it proves |
|---|---|
| `test_loopback_directed` | known bytes survive a round trip at 8N1 |
| `test_all_configs_randomized` | every legal configuration works; builds the coverage report |
| `test_parity_error_detected` | a corrupted parity bit is flagged, and the flag clears afterwards |
| `test_framing_error_detected` | a stop bit held low is flagged, and the receiver recovers |
| `test_back_to_back_transfers` | no idle gap needed between frames |
| `test_start_bit_glitch_rejected` | a narrow low pulse is not decoded as a frame |
| `test_tx_busy_protocol` | mid-frame `tx_start` is ignored |

Run with:

```bash
cd tb && make
```

---

## 9. Bugs found while building this

1. **`data_bits` was 3 bits wide** and therefore could not hold the value
   8 — a genuine RTL bug that the first test run caught immediately.
   Widened to 4 bits.
2. **A testbench race:** the receiver flags `rx_valid` in the *middle* of
   the stop bit, which is slightly **before** the transmitter's
   `tx_done`. Code that waited for `tx_done` and only then looked for
   `rx_valid` missed the pulse entirely.
3. **A sampling race:** in loopback the one-cycle `rx_valid` pulse is
   exactly aligned to the rising clock edge, so sampling there raced
   with the DUT's own update. The monitor samples on the falling edge
   instead, where values are settled.

Bugs 2 and 3 are both *testbench* bugs, and both are the kind of thing
that makes a design look broken when it is not. Being able to tell the
difference is half of verification work.

---

## 10. Known limitations

- **No FIFOs.** The interface is one byte at a time; the host must keep
  up. Real UARTs have TX and RX FIFOs so software is not obliged to
  service every byte individually.
- **No bus interface.** Configuration and data are plain ports rather
  than memory-mapped registers behind APB or AXI-Lite.
- **Single mid-bit sample.** Majority voting over samples 7, 8 and 9
  would improve noise immunity.
- **No break detection, no flow control** (RTS/CTS), no auto-baud.

---

## 11. Possible next steps

- Add TX/RX FIFOs with configurable depth and a fill-level interrupt.
- Wrap the whole thing in an APB or AXI-Lite register interface so it
  becomes a drop-in SoC peripheral.
- Add majority-vote sampling and compare bit-error behaviour with
  injected noise.
- Prototype on an FPGA and talk to a real host over a USB-serial cable —
  the point where "the testbench passes" becomes "it actually works."
