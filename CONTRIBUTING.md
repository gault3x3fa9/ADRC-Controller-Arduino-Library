# Contributing to ADRC

Thanks for considering a contribution — this is a small library, so the bar is "correct, tested, Arduino-sized".

## Ground rules

- **API stability**: `ADRC`, `ADRC1` and `NLADRC` keep their current signatures and semantics. Additive changes are fine; breaking ones need a very good reason.
- **Float, not double**: the numeric core targets 32-bit MCUs; keep maths in `float` and document any precision assumption.
- **No dependencies**: the library must stay a drop-in `src/ADRC.h` + `src/ADRC.cpp` pair.

## Before you open a PR

Run the host test system (any C++ compiler, no hardware needed):

```bash
g++ -Wall -Wextra -I extras/test/stub -I src extras/test/host_test.cpp      src/ADRC.cpp -o host_test      && ./host_test
g++ -Wall        -I extras/test/stub -I src extras/test/robustness_test.cpp src/ADRC.cpp -o robustness_test && ./robustness_test
g++ -O2 -Wall    -I extras/test/stub -I src extras/test/benchmark.cpp       src/ADRC.cpp -o benchmark      && ./benchmark
g++ -O2 -Wall    -I extras/test/stub -I src extras/test/usage_campaign.cpp  src/ADRC.cpp -o usage_campaign && ./usage_campaign
```

All four must pass warning-free at `-Wall -Wextra -Wpedantic`. If you touch the control maths, also run the fuzz harness (see `extras/test/README.md`) and expect to justify numerical changes with numbers, not prose.

## Bugs and features

Open an issue first for anything that changes behaviour. Include: board, core version, a minimal sketch, and what you measured. Issues in English or Italian are both fine.
