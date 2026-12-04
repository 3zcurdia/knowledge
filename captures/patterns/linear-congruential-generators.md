# Linear Congruential Generators and Their Hidden Planes

A linear congruential generator (LCG) produces each pseudo-random number from the previous one by a linear rule: X_{n+1} = (a·X_n + c) mod m. The "mod" step wraps the value around a wheel of m positions, so the sequence stays bounded and eventually repeats. With small numbers the pattern is obvious; with large parameters, LCGs can run for enormous lengths before repeating (Java's LCG takes over 281 trillion steps).

The wheel analogy: start at 1, multiply by 3, wrap modulo 7. Because the multiplier and modulus are fixed, the values fall on parallel diagonals instead of a straight line.

## The unavoidable flaw: planes in 3D

Every LCG has a structural weakness. Take every three consecutive outputs and plot them as (x, y, z) coordinates. Because X_{n+2} is a linear function of X_{n+1} and X_n, all points lie on a set of parallel planes in the cube. The mod step creates the parallelism.

- RANDU (IBM, 1960s): multiplier/modulus chosen so badly that triples form only 15 planes with huge gaps — points never fall in large regions. Used in radioactive-decay simulations and NASA Skylab instruments.
- Modern LCGs (e.g., Java's): same plane structure, but planes are packed so tightly the cloud looks random.

## Practical notes

- Period length alone does not imply quality; statistical structure matters.
- Minecraft (Java edition) used Java's LCG to place resources per chunk.
- LCGs are fast and simple but unsuitable when unpredictability matters.

## See also

- [von Neumann Middle-Square PRNG](von-neumann-middle-square-prng.md)
- [Java LCG Internal-State Leakage](../observations/java-lcg-internal-state-leakage.md)
- [Minecraft Resource Prediction via LCG Seeds](../observations/minecraft-resource-prediction-via-lcg-seeds.md)

> Source: inbox/video/Randomness is a lie. Let me explain [uXuQF_PPg5U].md · processed 2026-12-03