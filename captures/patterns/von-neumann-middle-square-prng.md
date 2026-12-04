# von Neumann Middle-Square Pseudo-Random Number Generator

The middle-square method generates pseudo-random numbers by squaring the current value and extracting the middle digits. John von Neumann invented it in 1947 for ENIAC's neutron simulations because the machine could neither roll dice nor store enough random digits. Starting with a seed (e.g., 2,137), square it (4,566,769), take the middle four digits (5,667), repeat. Edge digits are discarded because they are predictable (the last two digits depend only on the seed's tail).

Despite looking patternless, middle-square sequences are short-lived: starting from 2,137, after 43 steps the sequence enters a 4-cycle (4100 → 8100 → 6100 → 2100 → 4100). Nearly two-thirds of four-digit seeds fall into this loop; about one in five collapse to zero (then stay zero). Every four-digit seed eventually lands in one of only eight traps. The ENIAC team used eight-digit seeds (longer cycles) and restarted from the original seed after 2,000 numbers, statistically testing the first 2,000 by hand.

## How it works

1. Pick a seed with an even digit count (4 or 8 digits).
2. Square it.
3. Pad with leading zeros to double the digit count.
4. Take the middle digits as the next number.
5. Repeat.

## Limitations

- Deterministic: same seed produces the same sequence.
- Short cycles and traps (loops, zero collapse).
- Hidden patterns may remain even in long-looking sequences.
- Predictable if the seed is known.

## See also

- [Monte Carlo Method: Random Sampling for Complex Outcomes](monte-carlo-method-random-sampling.md)
- [Linear Congruential Generators](linear-congruential-generators.md)

> Source: inbox/video/Randomness is a lie. Let me explain [uXuQF_PPg5U].md · processed 2026-12-03