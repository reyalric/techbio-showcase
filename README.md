# TechBio — DNA Compute (showcase)

**TechBio** is a lab research management app for organising scientific and laboratory workflows. Version **1.7.0** adds **DNA Compute**, a set of DNA sequence, DNA storage and DNA computing tools that run locally on the phone. DNA Compute was built with **Grok Build**.

- Google Play: https://play.google.com/store/apps/details?id=com.techbio.app
- Website: https://sreevijay.com/
- Source code: private (this repo contains only screenshots and release notes)

---

## What TechBio does

- **Experiment tracking** for planning and recording research work
- **Protocols** to create, save and run lab procedures
- **Equipment inventory** to track lab equipment
- **Lab shopping list** for supplies and reagents
- **Timers** for incubations and protocol steps
- **Cloud sync** so lab records stay in sync

## New in 1.7.0: DNA Compute

DNA Compute opens from the dashboard and from Research Tools. Every calculation runs on the device. A result is uploaded only when the user saves it to an experiment or protocol they already have.

| Tool | What it does |
| --- | --- |
| **Sequence tools** | Reverse complement, GC content, melting temperature, molecular weight, six-frame translation, ORF finding, hairpin / 3′ self-complementarity check |
| **DNA storage** | Encode text or a small file into DNA, decode it, and check the round trip |
| **Strand displacement** | Simulate AND, OR and NOT logic gates built from DNA strands |
| **Adleman solver** | Encode a small directed graph as DNA and find Hamiltonian paths the way Adleman's 1994 experiment did |

### Sequence tools
- Reverse complement
- GC content and AT count
- Melting temperature (Tm), chosen automatically by length:
  - Wallace rule for oligos shorter than 14 nt
  - SantaLucia nearest-neighbour model for 14–60 nt
  - Salt-adjusted estimate above 60 nt (or when the sequence has ambiguous bases)
- Molecular weight (single- and double-stranded)
- Six-frame translation
- ORF finding
- Hairpin and 3′ self-complementarity check

### DNA storage
- Encodes text or a file of up to 4 KB into a DNA strand.
- One base per bit: **0 = A or C**, **1 = G or T**. The encoder picks the option that avoids repeating the previous base and keeps GC content near 50%.
- A CRC-32 of the payload is stored with the data, so a truncated or edited strand fails the check instead of decoding into wrong data.
- Decoding shows a round-trip check confirming the recovered bytes match the original.

### Strand-displacement logic gates
- Wire **AND**, **OR** and **NOT** gates and choose which input strands (A, B, C) are in the tube.
- The simulation traces each toehold-mediated displacement step and lists the oligo sequence for every signal.
- This is a domain-level logic model, not a kinetics solver.

### Adleman-style Hamiltonian path solver
- Directed graphs with up to **8 vertices**.
- Each vertex is a **20 nt oligo**; each edge is a splint oligo (the reverse complement of the source vertex's 3′ half plus the target vertex's 5′ half).
- The app lists the steps that mirror the lab procedure (ligation, PCR between start and end, length selection, affinity purification) and shows the paths that survive.

## Screenshots

<table>
  <tr>
    <td align="center"><img src="screenshots/01-dna-compute-hub.png" width="240" alt="DNA Compute hub"><br><sub>DNA Compute hub</sub></td>
    <td align="center"><img src="screenshots/02-sequence-tools.png" width="240" alt="Sequence tools"><br><sub>Sequence tools</sub></td>
    <td align="center"><img src="screenshots/03-dna-storage.png" width="240" alt="DNA storage"><br><sub>DNA storage, round trip matches</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="screenshots/04-strand-displacement.png" width="240" alt="Strand-displacement logic gates"><br><sub>Strand-displacement gates</sub></td>
    <td align="center"><img src="screenshots/05-adleman-graph.png" width="240" alt="Adleman solver graph"><br><sub>Adleman solver: graph setup</sub></td>
    <td align="center"><img src="screenshots/06-adleman-path.png" width="240" alt="Adleman solver result"><br><sub>Adleman solver: surviving path</sub></td>
  </tr>
</table>

## Quality

- `flutter analyze`: no errors (only pre-existing style infos and warnings remain)
- Test suite: 87 tests passing

## Roadmap

| Target date | Milestone |
| --- | --- |
| Dec 15, 2026 | Release TechBio 1.7.0 with DNA Compute on Google Play |
| Dec 24, 2026 | Grok-powered research assistant (via a Firebase backend) that explains protocols and DNA sequences |
| Jan 7, 2027 | Public beta of DNA Compute export/import, with weekly build logs |

Full changelog: [RELEASE_NOTES.md](RELEASE_NOTES.md)

---

Built by Arun SreeVijay (Rey Alric), SreeVijay Enterprises.
