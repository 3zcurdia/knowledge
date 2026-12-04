# von Neumann Extractor for Debiasing Random Bits

A von Neumann extractor converts a stream of biased but independent random bits into perfectly fair bits. Pair up the bits: if a pair is heads-tails, output 0; if tails-heads, output 1; if both match, discard the pair. Even with a heavily biased source, the two mixed outcomes are equally likely, so the surviving bits are unbiased — at the cost of a shorter output sequence (many pairs are discarded).

NIST uses this technique to debias the raw, biased outputs of quantum photon detectors into an even mixture of zeros and ones. The extractor requires independence between bits; if the bias changes over time, the guarantee breaks.

## Algorithm

1. Read two bits from the source.
2. If they differ, output 0 for 01 or 1 for 10.
3. If they are equal (00 or 11), discard both and repeat.

## Trade-offs

- Output length is unpredictable and often much shorter than input.
- Requires independent bits; not suitable for correlated sources.
- Does not increase entropy beyond what the source already contains.

## See also

- [Quantum Randomness and NIST Bell-Test Certification](../concepts/quantum-randomness-nist-bell-test-certification.md)
- [von Neumann Middle-Square Pseudo-Random Number Generator](von-neumann-middle-square-prng.md)

> Source: inbox/video/Randomness is a lie. Let me explain [uXuQF_PPg5U].md · processed 2026-12-03