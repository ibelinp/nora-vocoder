CC ?= cc
CFLAGS ?= -O3 -ffast-math -std=c99 -Wall -Wextra
.PHONY: all check clean
all: nora test_nora latency_test lock_test rekey_test
nora: nora_cli.c nora.c rx.inc notch.inc nora.h
	$(CC) $(CFLAGS) -o $@ nora_cli.c nora.c -lm
test_nora: test_nora.c nora.c rx.inc notch.inc nora.h
	$(CC) $(CFLAGS) -o $@ test_nora.c nora.c -lm
latency_test: latency_test.c nora.c rx.inc notch.inc nora.h
	$(CC) $(CFLAGS) -o $@ latency_test.c nora.c -lm
lock_test: lock_test.c nora.c chansim.c rx.inc notch.inc nora.h chansim.h
	$(CC) $(CFLAGS) -o $@ lock_test.c nora.c chansim.c -lm
rekey_test: rekey_test.c nora.c chansim.c rx.inc notch.inc nora.h chansim.h
	$(CC) $(CFLAGS) -o $@ rekey_test.c nora.c chansim.c -lm
check: test_nora
	./test_nora ../weights/nora.bin testdata
clean:
	rm -f nora test_nora latency_test lock_test rekey_test
