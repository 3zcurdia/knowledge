# Quantum Randomness and NIST Bell-Test Certification

Some quantum measurement outcomes are fundamentally unpredictable, unlike classical events such as coin tosses which are deterministic given full knowledge of initial conditions (Laplace's demon). NIST's goal is the best random number generator nature allows.

NIST certifies genuine randomness using entangled photon pairs. Each photon has polarization; the pair is produced in a superposition (both horizontal or both vertical) so the two photons share a quantum state no matter how far apart. They are sent to two measurement stations 110 m apart — far enough that no light-speed signal can travel between them during measurement. At each station, polarization is measured at one of two randomly chosen angles, chosen just before the photon arrives.

The stations' results are correlated more strongly than any locally predetermined answer could produce — a violation of Bell's inequality. Because the measurement choices are independent and the stations cannot communicate, the detector outputs contain genuine unpredictability.

## Purifying the bits

- Measurement choices need randomness too ("it takes randomness to make randomness"), taken from pretty-good sources.
- Raw detector outputs are biased (more zeros than ones). A von Neumann extractor converts biased but independent bits into perfectly fair bits at the cost of length.
- The freedom-of-choice loophole: an adversary might influence measurement choices. Using light from distant quasars to pick angles pushes that possibility billions of years back in time.

## Caveats

The certification assumes independent measurement choices, no faster-than-light signaling, accurate timing/distance, and faithful secure recording. Producing these bits requires heavy, carefully shielded equipment.

## See also

- [von Neumann Extractor for Debiasing Random Bits](../patterns/von-neumann-extractor-debiasing.md)
- [Cryptographically Secure PRNGs via Encryption](cryptographically-secure-prngs-via-encryption.md)

> Source: inbox/video/Randomness is a lie. Let me explain [uXuQF_PPg5U].md · processed 2026-12-03