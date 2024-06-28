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