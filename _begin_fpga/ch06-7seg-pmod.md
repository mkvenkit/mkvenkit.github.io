---
title: "Project: 4×7-Segment PMOD"
description: "Build a 4-digit stopwatch on the 7-segment PMOD - drive two cascaded 74HC595 shift registers, convert binary to BCD with double dabble, time-multiplex the digits, and read a single button as start, stop, and reset."
chapter_num: 6
prev_url: /begin-fpga/ch05-uart-tx/
prev_title: "Project: UART Transmitter"
next_url: /begin-fpga/ch07-vga-pmod/
next_title: "Project: VGA PMOD"
published: true
---

{% include begin-fpga/svg-anim-assets.html %}

In this chapter we build a working stopwatch. The four-digit 7-segment PMOD shows the elapsed time as `SSS.T`: the left three digits count whole seconds from `000` to `999`, and the rightmost digit counts tenths of a second. A single button starts and stops the watch, and a double press resets it. It is a small project, but it pulls together several ideas that come up again and again in digital design: driving a display through shift registers, converting a binary count to decimal digits without a divider, time-multiplexing, and reading a mechanical button cleanly.

All source lives under `examples/7seg_stopwatch/` in the companion repository.

**Tools used:**
- [Icarus Verilog](http://iverilog.icarus.com/) (`iverilog`) - simulation
- [GTKWave](http://gtkwave.sourceforge.net/) - waveform viewer
- [Yosys](https://yosyshq.net/yosys/) + [nextpnr](https://github.com/YosysHQ/nextpnr) - synthesis and place-and-route for iCE40

---

## The Hardware

The 7-segment PMOD carries two cascaded `74HC595` shift registers feeding an `FJ4401AG` common-cathode four-digit display. The trick of the board is that the FPGA needs only three signals to drive all four digits.

{% include begin-fpga/ch06-fig1-hardware.html %}

The first register, U1, sources the eight segment lines (`a` through `g` plus the decimal point `DP`) through 150R current-limiting resistors. The second register, U2, selects which digit is lit: each of its outputs drives an NPN transistor that sinks one digit's common cathode to ground. Because the display is common-cathode, a segment lights only when its anode is high and its digit's cathode is pulled low. The two registers form one 16-bit chain: data clocked into U1 overflows into U2, so a single serial stream sets both the segments and the digit select.

Only one digit is ever enabled at a time. The design refreshes the four digits one after another, fast enough that the eye blends them into a steady four-digit reading. This is standard time-multiplexing, and it is why four digits cost only a few pins instead of thirty-two.

Plug the PMOD into `PMOD_2` (board header J3), on the top row. Three FPGA pins carry the data:

| Signal | PMOD pin | J3   | iCE40 pin | Role |
|--------|----------|------|-----------|------|
| `ser`   | 1 | J3.1 | 27 | serial data into U1 |
| `srclk` | 2 | J3.3 | 25 | shift clock, both registers |
| `rclk`  | 3 | J3.5 | 21 | latch clock, both registers |

The 12 MHz clock is on pin 35, and the user button SW3 is on pin 6, active low with an on-board pull-up.

---

## One Counter, Four Digits

The display reads `SSS.T`, but internally there is only one number: a 14-bit counter of tenths of a second called `tenths`, running from `0` to `9999`. A value of `1234` means 123.4 seconds. After `9999` it wraps back to `0`. Keeping a single binary counter, rather than four separate decimal digits, makes the counting logic trivial. The work of turning that one number into four decimal digits happens later, on the way to the display.

The design has four parts, and we build them in order: the timebase and counter, the binary-to-BCD converter, the segment and frame encoder, and the shift-out state machine that lights the display. A fifth block reads the button.

---

## Timebase and Counter

A prescaler divides the 12 MHz clock down to one tick every 100 ms. At 12 MHz that is 1,200,000 cycles per tick.

```verilog
parameter TENTH_CYC = CLK_HZ / 10;     // 100 ms timebase

reg [$clog2(TENTH_CYC)-1:0] tcnt = 0;
wire tick = (tcnt == TENTH_CYC - 1);
```

`tick` is a single-cycle pulse that fires ten times a second. The prescaler is held in reset while the watch is stopped, so timing always resumes from a whole tenth instead of from a partial one:

```verilog
// freeze the timebase while stopped so timing starts clean on a resume
always @(posedge clk) begin
    if (double_click || !running || tick) tcnt <= 0;
    else                                  tcnt <= tcnt + 1'b1;
end

always @(posedge clk) begin
    if (double_click)
        tenths <= 14'd0;
    else if (running && tick)
        tenths <= (tenths == 14'd9999) ? 14'd0 : tenths + 1'b1;
end
```

The counter only advances on a `tick` while `running` is set. A double click clears it to zero.

---

## Binary to BCD with Double Dabble

The counter is binary, but the display needs one decimal digit per position. Dividing by ten to peel off decimal digits is expensive in an FPGA, so instead we use the **double-dabble** algorithm, also called shift-and-add-3. It converts a binary number to packed BCD using only compares, adds, and shifts, which is exactly the kind of work an FPGA does cheaply. The same technique appears in the [ultrasonic distance project](https://electronut.in/fpga-ultrasonic-7seg/).

The idea is to shift the binary number left, one bit at a time, into a set of 4-bit BCD columns sitting above it. Before each shift, any BCD column holding 5 or more has 3 added to it. Why 3? A binary shift doubles a value and rolls over at 16, but a decimal digit must roll over at 10. A digit that is 5 or more will become 10 or more when doubled, so adding 3 first (which becomes 6 after the shift) carries the excess into the next column at the right moment. Doing it before every shift keeps each column a valid decimal digit the whole way through.

{% include begin-fpga/ch06-fig2-double-dabble.html %}

After as many shifts as the input is wide, the columns hold the decimal digits. In Verilog it is a short function with no multiply or divide:

```verilog
function [15:0] bin2bcd;
    input [13:0] bin;
    integer i;
    reg [29:0] s;                 // [13:0] binary, [29:14] four BCD nibbles
    begin
        s = 30'd0;
        s[13:0] = bin;
        for (i = 0; i < 14; i = i + 1) begin
            if (s[17:14] >= 5) s[17:14] = s[17:14] + 4'd3;
            if (s[21:18] >= 5) s[21:18] = s[21:18] + 4'd3;
            if (s[25:22] >= 5) s[25:22] = s[25:22] + 4'd3;
            if (s[29:26] >= 5) s[29:26] = s[29:26] + 4'd3;
            s = s << 1;
        end
        bin2bcd = s[29:14];
    end
endfunction
```

The 14-bit input needs 14 shifts. The result is four BCD nibbles, which map to the display like this:

```verilog
wire [15:0] bcd = bin2bcd(tenths);
wire [3:0] d_th = bcd[3:0];    // tenths           -> DIG4 (rightmost)
wire [3:0] d_s0 = bcd[7:4];    // seconds ones     -> DIG3 (gets the point)
wire [3:0] d_s1 = bcd[11:8];   // seconds tens     -> DIG2
wire [3:0] d_s2 = bcd[15:12];  // seconds hundreds -> DIG1 (leftmost)
```

The decimal point sits after DIG3 to render `SSS.T`.

---

## Segment Encoding

Each decimal digit becomes a pattern of lit segments. The `seg7` function is a lookup table: given a digit 0 through 9, it returns the seven segment bits, active high, with bit 0 as segment `a` through bit 6 as segment `g`. Active high suits the common-cathode display, where a segment lights when its bit is 1.

```verilog
function [6:0] seg7;
    input [3:0] v;
    case (v)
        4'd0: seg7 = 7'h3F;   4'd1: seg7 = 7'h06;
        4'd2: seg7 = 7'h5B;   4'd3: seg7 = 7'h4F;
        4'd4: seg7 = 7'h66;   4'd5: seg7 = 7'h6D;
        4'd6: seg7 = 7'h7D;   4'd7: seg7 = 7'h07;
        4'd8: seg7 = 7'h7F;   4'd9: seg7 = 7'h6F;
        default: seg7 = 7'h00;
    endcase
endfunction
```

For example, `7'h3F` is `0111111`, which lights segments `a` through `f` and leaves `g` dark: the six sides that draw a zero. The decimal point is added as an eighth bit, set only while DIG3 is being refreshed.

---

## The Frame and Multiplexing

To refresh one digit, the design builds a single 16-bit frame and shifts it out to the two registers. The low byte carries the eight segment bits for U1; the next nibble is a one-hot digit select for U2.

```verilog
wire [7:0]  seg8  = {cur_dp, seg7(cur_val)};
wire [15:0] frame = {4'b0000, onehot, seg8};
```

The frame is shifted out most-significant bit first. After 16 clocks on U1 and U2, the bits land in place: `frame[7:0]` becomes U1's segment outputs, and `frame[11:8]` becomes U2's one-hot digit select.

{% include begin-fpga/ch06-fig3-frame-timing.html %}

A small state machine walks through the four digits. For each digit it loads the frame, shifts all 16 bits out while toggling `srclk` on each bit, pulses `rclk` once to latch the shift registers to the output pins, then dwells about 1 ms so the digit is visibly lit before moving on. Latching only after all 16 bits are in means the outputs never show a half-shifted pattern.

```verilog
localparam ST_LOAD = 2'd0, ST_SHIFT = 2'd1, ST_LATCH = 2'd2, ST_DWELL = 2'd3;

always @(posedge clk) begin
    case (st)
        ST_LOAD: begin
            shreg  <= frame;
            bitcnt <= 5'd0;
            phase  <= 1'b0;
            srclk  <= 1'b0;
            rclk   <= 1'b0;
            st     <= ST_SHIFT;
        end

        ST_SHIFT: begin
            if (phase == 1'b0) begin
                srclk <= 1'b0;
                ser   <= shreg[15];   // present MSB while clock is low
                phase <= 1'b1;
            end else begin
                srclk <= 1'b1;        // rising edge shifts SER into U1
                shreg <= {shreg[14:0], 1'b0};
                phase <= 1'b0;
                if (bitcnt == 5'd15) st <= ST_LATCH;
                else                 bitcnt <= bitcnt + 1'b1;
            end
        end

        ST_LATCH: begin
            if (phase == 1'b0) begin
                srclk <= 1'b0;
                rclk  <= 1'b1;        // copy shift register to output latch
                phase <= 1'b1;
            end else begin
                rclk     <= 1'b0;
                phase    <= 1'b0;
                dwellcnt <= 0;
                st       <= ST_DWELL;
            end
        end

        ST_DWELL: begin
            if (dwellcnt == DWELL_CYC - 1) begin
                dig <= dig + 1'b1;   // next digit, wraps 3 back to 0
                st  <= ST_LOAD;
            end else
                dwellcnt <= dwellcnt + 1'b1;
        end
    endcase
end
```

Four digits at about 1 ms each give a refresh rate near 250 Hz, well above the flicker threshold. The `srclk` toggles between a low and a high phase for each bit so that the data is stable before every rising edge.

---

## The Button: Single Click, Double Click

One button has to mean three things: start, stop, and reset. Start and stop are the same single-click action toggling the running state; reset is a double click. Telling the two apart takes a little care, and the raw button signal is noisy, so it needs cleaning first.

{% include begin-fpga/ch06-fig4-button.html %}

The button is first synchronized through two flip-flops to bring it safely into the clock domain, then debounced by requiring the level to hold steady for about 5 ms before it counts. That produces a clean one-cycle `press` pulse:

```verilog
reg s0 = 1'b1, s1 = 1'b1;
always @(posedge clk) begin
    s0 <= sw3;
    s1 <= s0;
end
wire btn_raw = ~s1;               // 1 = pressed, input is active low
```

On a clean press the logic opens a window of about 375 ms. If a second press arrives inside that window, it is a double click and resets the watch. If the window expires first, it was a single click and toggles start or stop.

```verilog
always @(posedge clk) begin
    single_click <= 1'b0;
    double_click <= 1'b0;
    if (!waiting) begin
        if (press) begin
            waiting <= 1'b1;
            wcnt    <= 0;
        end
    end else begin
        if (press) begin              // second press inside the window
            double_click <= 1'b1;
            waiting      <= 1'b0;
        end else if (wcnt == DWIN_CYC - 1) begin
            single_click <= 1'b1;      // window expired, it was a single
            waiting      <= 1'b0;
        end else
            wcnt <= wcnt + 1'b1;
    end
end
```

The two result pulses, `single_click` and `double_click`, feed straight into the counter logic shown earlier: a single click flips `running`, a double click clears `tenths` and stops the watch.

---

## Build and Run

The `Makefile` runs the standard open-source flow: Yosys synthesizes, nextpnr places and routes, and `icepack` produces the bitstream.

```bash
make            # synthesize, place and route, pack -> 7seg_stopwatch.bin
make prog       # build and upload, auto-detects the board
make prog PORT=/dev/cu.usbmodemXXXX   # override the serial port
```

The PCF file assigns the pins from the table above:

```
set_io clk    35   # 12 MHz oscillator
set_io ser    27   # Pmod pin 1, J3.1  -> U1 SER
set_io srclk  25   # Pmod pin 2, J3.3  -> U1/U2 SRCLK
set_io rclk   21   # Pmod pin 3, J3.5  -> U1/U2 RCLK
set_io sw3    6    # user button, active low
```

Plug the PMOD into the top row of `PMOD_2`, flash the board, and the display should read `000.0`. A single press starts the count, another stops it, and a quick double press resets it to zero.

---

## Simulation

The testbench in `tb/tb_stopwatch.v` runs the whole design with the timing parameters shrunk so a full check finishes quickly. It reconstructs the two-register chain from the `ser`, `srclk`, and `rclk` signals exactly as the real 74HC595 pair would, then checks the parts that are easy to get wrong.

```bash
make sim        # requires iverilog and vvp
```

It confirms the double-dabble conversion against known values such as 1234 becoming the digits 1, 2, 3, 4; that the serial frame decodes to the right digit select and segment pattern with the decimal point only on DIG3; that the counter advances and wraps from 9999 back to 0000; and that a single click starts and stops while a double click resets. When everything passes it prints `ALL TESTS PASSED`.

---

## Summary

This chapter turned one binary counter into a four-digit stopwatch. The ideas worth carrying forward are that a display can be driven through cascaded shift registers with only a handful of pins; that double dabble converts binary to decimal using only shifts and adds, so no divider is needed; that time-multiplexing lights many digits from shared segment lines by scanning fast; and that a noisy button becomes a reliable input once it is synchronized, debounced, and given a short window to tell a single press from a double.

In the next chapter we move from a handful of digits to hundreds of thousands of pixels, generating a VGA signal from the iCE40.
