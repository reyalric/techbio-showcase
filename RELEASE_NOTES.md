# Release notes

## TechBio 1.7.0 (build 23) — December 2026

**DNA Compute**, built with Grok Build.

### New
- **DNA Compute hub** on the dashboard and under Research Tools, with four tools: Sequence tools, DNA storage, Strand displacement and Adleman solver.
- **Sequence tools**: reverse complement, GC content, melting temperature (Wallace for <14 nt, SantaLucia nearest-neighbour for 14–60 nt, salt-adjusted above 60 nt), molecular weight (ssDNA/dsDNA), six-frame translation, ORF finding, hairpin / 3′ self-complementarity check.
- **DNA storage**: encode text or a file up to 4 KB into DNA (one base per bit; 0 = A/C, 1 = G/T, chosen to avoid repeats and keep GC near 50%), decode it, and verify with CRC-32 and a round-trip check.
- **Strand displacement**: AND, OR and NOT gates with selectable inputs A/B/C, a step-by-step displacement trace and the oligo for each signal.
- **Adleman solver**: directed graphs up to 8 vertices, 20 nt vertex oligos and edge splints, with a list of the Hamiltonian paths that survive the simulated PCR, length and affinity filters.
- **Save results** into an existing experiment or protocol.

### Compatibility
- All DNA Compute calculations run on the device; no new API key or server endpoint.
- Saved results use the existing experiment and protocol data, so older app versions still read them.

### Quality
- `flutter analyze`: no errors
- 87 tests passing

## Earlier
- **TechBio 1.6.x**: lab research management features (experiment tracking, protocols, equipment inventory, lab shopping list, timers, cloud sync).
