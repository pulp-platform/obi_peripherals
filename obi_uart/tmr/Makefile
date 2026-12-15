# Copyright 2026 ETH Zurich and University of Bologna.
# Solderpad Hardware License, Version 0.51, see LICENSE for details.
# SPDX-License-Identifier: SHL-0.51
#
# Triplicated obi_uart (obi_uartTMR), generated with tmrg-sv
# (https://iis-git.ee.ethz.ch/kberszin/slang-tmrg, branch kberszin/cells-postfix, pip install .[sv]).
# Every flop is triplicated, voted and repaired from the voted value (vote_registers);
# clock and reset are shared, the UART pins stay single and are synchronized once (see the
# '// tmrg' comments in obi_uart/rtl and tmr.cfg).
#   make -C obi_uart/tmr        regenerate generated/ (checked in; produced with cad9a983)
# generated/obi_uart_wrapper.sv is a drop-in replacement for obi_uart (single OBI port, same
# module name, so not in Bender.yml: compile it instead of obi_uart/rtl/obi_uart.sv).

BENDER ?= bender
TMRG_SV ?= tmrg-sv

ROOT  := ../..
BUILD ?= build
GEN   := generated

LICENSE_HEADER := // Copyright 2026 ETH Zurich and University of Bologna.\n// Solderpad Hardware License, Version 0.51, see LICENSE for details.\n// SPDX-License-Identifier: SHL-0.51\n//

all:
	rm -rf $(BUILD) && mkdir -p $(BUILD)
	cd $(ROOT) && $(BENDER) script flist-plus -t rtl -D SYNTHESIS -D COMMON_CELLS_ASSERTS_OFF \
	  > $(CURDIR)/$(BUILD)/obi_uart.f
	$(TMRG_SV) -f $(BUILD)/obi_uart.f --top-module obi_uart --common-cells-postfix _obi -c tmr.cfg --wrapper \
	  --tmr-dir $(BUILD)/out | grep -v '^Wrote '
	@# the '// command:' header holds absolute paths: dropped; '// source :' made relative to
	@# the repository; license header added
	rm -rf $(GEN) && mkdir -p $(GEN)
	@for f in $(BUILD)/out/*.sv; do \
	  { printf '$(LICENSE_HEADER)\n'; grep -v '^// command:' $$f | \
	    sed 's|^// source : $(abspath $(ROOT))/|// source : |'; } > $(GEN)/$$(basename $$f); done

clean:
	rm -rf $(BUILD)

.PHONY: all clean
