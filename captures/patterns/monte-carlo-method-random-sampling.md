# Monte Carlo Method: Random Sampling for Complex Outcomes

Monte Carlo simulation estimates the behavior of systems with too many possibilities to enumerate by running many random trials and averaging the outcomes. Stanislaw Ulam conceived the method in 1946 while recovering from encephalitis: playing solitaire, he realized that instead of solving 52! shuffles analytically (about 8 × 10^67 arrangements), one could deal 100 hands and count wins to get a statistical approximation. He applied the same idea to neutron transport at Los Alamos, where trillions of possible paths made exact calculation impossible. Each neutron's fate — bounce, fission, absorption — was decided by mapping measured probabilities onto random numbers (e.g., roll 1–3 bounce, 4–5 split, 6 absorb), and chains of interactions were followed step by step.

John von Neumann implemented the first computerized Monte Carlo run on ENIAC in 1947–1948, tracking 100 neutrons and their descendants through thousands of collisions in about 5 hours. The ENIAC could not roll dice or store enough random digits, so von Neumann devised the middle-square method to generate pseudo-random numbers on the fly.

## How a single trial works

- Start with a neutron (or card hand, or any stochastic process).
- At each interaction, draw a random number and map it to an outcome using measured probabilities for that neutron's speed and material.
- Update state (speed, direction) and repeat.
- Average results across many trials to estimate the aggregate (e.g., whether a chain reaction sustains).

## Why it matters

Monte Carlo turned an intractable combinatorial problem into a feasible statistical one, and spread from Los Alamos to physics, finance, and engineering. Its limitation: it needs a source of randomness; pseudo-random numbers suffice for simulation but introduce their own failure modes (loops, hidden patterns, predictability).

## See also

- [von Neumann Middle-Square PRNG](von-neumann-middle-square-prng.md)
- [Linear Congruential Generators](linear-congruential-generators.md)

> Source: inbox/video/Randomness is a lie. Let me explain [uXuQF_PPg5U].md · processed 2026-12-03