CC ?= cc
CFLAGS ?= -O3 -ffast-math -std=c99 -Wall -Wextra
.PHONY: all check clean
all: nora2 test_nora2 latency_test lock_test rekey_test
nora2: nora2_cli.c nora2.c rx.inc notch.inc tables.h nora2.h
	$(CC) $(CFLAGS) -o $@ nora2_cli.c nora2.c -lm
test_nora2: test_nora2.c nora2.c rx.inc notch.inc tables.h nora2.h
	$(CC) $(CFLAGS) -o $@ test_nora2.c nora2.c -lm
latency_test: latency_test.c nora2.c rx.inc notch.inc tables.h nora2.h
	$(CC) $(CFLAGS) -o $@ latency_test.c nora2.c -lm
lock_test: lock_test.c nora2.c chansim.c rx.inc notch.inc tables.h nora2.h chansim.h
	$(CC) $(CFLAGS) -o $@ lock_test.c nora2.c chansim.c -lm
rekey_test: rekey_test.c nora2.c chansim.c rx.inc notch.inc tables.h nora2.h chansim.h
	$(CC) $(CFLAGS) -o $@ rekey_test.c nora2.c chansim.c -lm
check: test_nora2
	./test_nora2 ../weights/nora2.bin testdata
clean:
	rm -f nora2 test_nora2 latency_test lock_test rekey_test
