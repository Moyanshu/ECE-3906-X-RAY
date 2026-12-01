XCOM TX integration notes

1. Add these source files to Vivado:
   main.v
   ft245_rx.v
   enc_8b10b_comb.v
   tx_serializer.v
   pkg_8b10b.vh
   XCOM_TX.xdc

2. Keep the existing IP:
   clk_wiz_0
   fifo_async_8

3. Clock Wizard expected ports:
   clk_in1, clk_out1, clk_out2, locked
   clk_out1 = 62.5 MHz
   clk_out2 = 100 MHz

4. FIFO expected ports:
   wr_clk, rd_clk, din[7:0], wr_en, dout[7:0], rd_en, full, empty
   IMPORTANT: tx_serializer currently consumes fifo_rdata before asserting
   fifo_ren at the symbol boundary. Configure FIFO read mode as FWFT
   (First-Word Fall-Through), or adapt the read-side control if using
   Standard mode. Check the generated IP port list and read latency.

5. XDC:
   All pin assignments are taken from the supplied XDC explanation.
   rst_n has no pin assignment because the exact reset/button pin was
   not provided. Add the correct pin from the schematic before bitstream
   generation; otherwise Vivado may report an unconstrained port/DRC error.

6. Timing:
   The XDC multicycle constraint assumes the FTDI data bus is valid by
   the LATCH sampling edge and the RD# low interval is 40 ns.
   Confirm this against the actual FT2232H timing requirements and board
   interface wiring.
