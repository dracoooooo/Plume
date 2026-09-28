# Makefile for TAPs Coq formalization

.PHONY: all clean check stats

# Default target
all: TAPs.vo

# Compile the Coq files
TAPs.vo: TAPs.v
	coqc TAPs.v

# Check that the files compile
check: TAPs.vo
	@echo "TAPs.v compiled successfully!"

# Clean generated files
clean:
	rm -f *.vo *.glob *.vok *.vos .*.aux

# Show statistics
stats: TAPs.v
	@echo "Formalization Statistics:"
	@echo "  TAPs.v:"
	@echo "    Total lines: $$(wc -l < TAPs.v)"
	@echo "    Definitions: $$(grep -c '^Definition ' TAPs.v)"
	@echo "    Records: $$(grep -c '^Record ' TAPs.v)"
	@echo "    Theorems: $$(grep -c '^Theorem ' TAPs.v)"
	@grep -o 'TAP_[a-p]' TAPs.v | sort -u | wc -l | xargs echo "  TAP definitions:"
