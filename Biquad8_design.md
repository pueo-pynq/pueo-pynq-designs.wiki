# Biquad8 Design Registers

The biquad8 design implements an IIR filter using multiple techniques, including scattered lookahead and pipelining for the feedback portion and incremental processing for the remaining samples. The painfully full details are located in the PUEO DocDB firmware guidelines page.

# Register space

Note that none of the registers allow for readback: the data is directly written into DSP registers, which have no output capability. All
values will read back 0. The DSP registers are buffered and must be programmed in a chain: as in, you program the values sequentially and then
update all of them at the same time.

* 0x00: control register. Write 1 to update the entire IIR (make the programmed values active).
* 0x04: zero FIR values. First write is the coefficient of z^-1, second is the coefficient of z^0/z^-2.
* 0x10 : F chain (f FIR plus the coefficient of **f** in **F**)
* 0x14 : G chain (g FIR plus the coefficient of **g** in **G**)
* 0x18 : F crosslink (this is the coefficient of **g** in **F**
* 0x1C : G crosslink (this is the coefficient of **f** in **G**

Examples of calculating the parameters can be seen in 
https://github.com/barawn/pueo-dsp-python/blob/main/dsp/iir_biquad.py

# Buffer outputs

Currently, buffer 0 and 1 contain the output of the F and G crosslinks in samples[0] and [1] modulo 8 (e.g. 0,8,16,24 and 1,9,17,25, etc.). Buffer 2 and 3 show the _input_ to the biquad8s, which is the _gated_ data from whatever is connected to adc0/adc1.

Gated here means that _until you do a capture/acquire_, the data going into the biquad8s is **zero**, and it stays zero for some delay (currently 32 clocks, or 256 samples-ish - there will probably be a few clock difference on that from reality) until it starts up, and then the gate stays open for some delay (currently 64 clocks, or 512 samples) before closing again, after which all of the data should be zero.

So basically when you capture the data, it'll be zero for a while, then show a short capture of the ADC data (512 samples) and then drop back to zero.

The point of doing this is to allow for simulating what _should_ happen by essentially zeroing out the IIR once the feedback portions are implemented. Because the gate acts like an extremely high-frequency modulation (infinite rise time) we expect the IIR, once complete, to ring (damped oscillation) for some time after the gate opens and closes. Again, the point here is just to confirm that the data is acting as expected: because the IIR has feedback, there is "internal memory" (the y0/y1 values) which we do not know.