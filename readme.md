

# UNIVERSE 2048

**An open mathematical experiment for humanity**

<img src="assets/universe-2048.png" alt="Universe 2048 — a shared mathematical journey" width="540">

*24 words · 2,048 elements · 256 universes · One shared mystery*

[The vision](#the-vision) · [The model](#1-the-experimental-universe) · [The experiment](#3-the-first-experimental-framework) · [Formal proofs](#4-from-imagination-to-proof) · [Join us](#6-everyone-is-invited)

**Early-stage research · Open collaboration · Human + AI**

</div>

---

> **The universe is our playground. Mathematics is our language. Curiosity is our driving force.**

## The vision

What if randomness is a structure we have not yet learned to recognize?

What if mathematics is not merely a language for describing our universe, but a language that could be understood regardless of space, time, or the observer's perspective?

UNIVERSE 2048 is an open mathematical experiment in which humans and artificial intelligence explore information, randomness, gravity, time, rotation, and perception through a deliberately constructed universe of 2,048 elements.

Imagine building a mathematical telescope. We do not know what we will see when we look through it. Perhaps nothing unexpected. Perhaps something extraordinary. Either outcome is worth exploring.

The idea of communicating with another world through mathematics is a philosophical inspiration for the project, not an established scientific claim. Our purpose is to formulate interesting questions and subject them to reproducible tests.

## Contents

- [1. The experimental universe](#1-the-experimental-universe)
- [2. A universe born from information](#2-a-universe-born-from-information)
- [3. The first experimental framework](#3-the-first-experimental-framework)
- [4. From imagination to proof](#4-from-imagination-to-proof)
- [5. Scientific integrity](#5-scientific-integrity)
- [6. Everyone is invited](#6-everyone-is-invited)
- [7. Proposed repository structure](#7-proposed-repository-structure)
- [8. Roadmap](#8-roadmap)
- [9. Security and privacy](#9-security-and-privacy)
- [10. Project status and license](#10-project-status-and-license)

---

## 1. The experimental universe

Our starting point is the 2,048-element English BIP-39 word list. Each word represents a unique information element. We use this finite space as an experimental alphabet, not as evidence of a hidden physical law.

The initial model is organized as follows:

| Property | Initial specification |
| :--- | :--- |
| Information elements | 2,048 |
| Simulated universes | 256 |
| Grid cells per universe | 8 |
| Distinct velocity levels | 256; one per simulated universe |
| Elements emerging from the common origin | 24 |
| Spatial arrangement | Randomly permuted information elements |
| Word gravity | An individual mathematical weight |
| Rotation and translation | Separate quantities |
| Time | A model-dependent scale associated with the cosmos level |
| Observer | A mathematical interpretation of the underlying information |

The partition follows directly from

$$
2048 = 256 \times 8 = 2^8 \times 2^3 = 2^{11}.
$$

One possible coordinate encoding, to be evaluated as part of the model, is

$$
s = 8u + p, \qquad u \in \{0,\ldots,255\},\quad p \in \{0,\ldots,7\}.
$$

Here, `s` is a spatial slot, `u` is the universe identifier, and `p` identifies a cell within that universe. The encoding is independent of the alphabetic order of the words: spatial assignment is determined by the random permutation.

> **Open design questions:** The actual velocity values, time-scaling function, spatial geometry, and equations of motion remain to be defined.

## 2. A universe born from information

Imagine 24 information elements emerging from a common origin, like particles in a miniature Big Bang. Each may have an individual gravitational weight, a rotational state, a translational velocity, and an emission time.

Our proposed experiments explore whether the interaction of these model parameters produces interesting trajectories, distributions, symmetries, or invariants.

One hypothesis is that smaller cosmos levels have shorter characteristic times and larger cosmos levels have longer characteristic times. Another is that an observer with a different temporal resolution may interpret the same underlying sequence of events differently.

These are hypotheses within our mathematical model. They are not assertions about established cosmology or relativity. The model's gravity parameter is also distinct from physical gravitational mass unless a physical law is explicitly defined and independently justified.

### Word gravity

An earlier experiment defines a deterministic mapping from each of the 2,048 word indices to another index using SHA-256. The number of incoming mappings becomes the word's gravitational weight.

$$
G(j) = \#\{i \in \{0,\ldots,2047\}: f(i)=j\}.
$$

For this mapping, repeat the 11-bit representation of index `i` 32 times, hash the resulting 352-bit (44-byte) string with SHA-256, and interpret the first 11 hash bits as `f(i)`.

This immediately gives a mathematical invariant:

$$
\sum_{j=0}^{2047} G(j)=2048.
$$

This construction is an experimental definition, not standard BIP-39 mnemonic generation. Its distribution must be compared with appropriate random-mapping baselines. An unusual-looking distribution alone does not establish a cryptographic weakness or a physical phenomenon.

## 3. The first experimental framework

We plan to investigate three randomized processes:

1. Generate a synthetic 24-word BIP-39 mnemonic from 256 bits of random entropy and its 8-bit checksum.
2. Randomly permute all 2,048 elements into the experimental spatial field.
3. Independently permute the 24 selected positions for a comparison experiment.

The processes should be initiated as close together as practicable. Their random inputs, timing, and execution conditions must be documented. Independent random streams should be used for baseline experiments; deliberately coupled streams may be tested separately.

The spatial field remains fixed within each trial. The 24 selected elements are projected onto that field, and their relationships can be studied through distances, trajectories, rotations, and other explicitly defined measurements.

Repeated word values are permitted. All 24 positions remain distinct experimental observations even if some word values coincide.

Potential extensions include:

- Hamming distances between binary information elements.
- Spatial, temporal, and statistical convolution.
- Fourier analysis, autocorrelation, and cross-correlation.
- Oscillation, damping, phase, and amplitude models.
- Multiscale observation and hierarchical spatial partitions.
- High-resolution timing and synchronization measurements.
- Attractor analysis, graph structure, and conservation laws.

These are research directions, not completed features or established discoveries.

## 4. From imagination to proof

We intend to develop the theory and its verification tools together.

| Layer | Purpose |
| --- | --- |
| Hypotheses | Preserve the original ideas and make testable predictions. |
| Definitions and axioms | Specify the mathematical universe precisely. |
| Simulation | Visualize and measure the behavior of the model. |
| Statistical testing | Compare observations with null models and quantify uncertainty. |
| Counterexamples | Actively search for cases that invalidate proposed claims. |
| Formal verification | Prove precisely stated consequences of the axioms using Lean 4. |
| Reproduction | Publish the code, configurations, synthetic data, and proof sources. |

[Lean 4](https://lean-lang.org/) is the intended formal proof environment. The first candidate theorems are elementary structural properties: partition cardinality, uniqueness of the coordinate encoding, invariance under permutations, and conservation of the total gravitational weight.

More ambitious claims will be formalized only when their definitions and assumptions are sufficiently precise. We intend to publish proofs that pass the Lean checker, identify their assumptions, and avoid using unproven placeholders such as `sorry` in completed results.

A formal proof establishes that a conclusion follows from its stated mathematical assumptions. It does not by itself establish that those assumptions describe reality. Simulation, statistical evidence, and formal proof each serve a different purpose.

## 5. Scientific integrity

We welcome surprising results, negative results, and counterexamples equally.

- Record hypotheses and measurement rules before the corresponding confirmatory experiments.
- Compare results with appropriate random baselines, including the BIP-39 checksum structure where relevant.
- Distinguish exploratory findings from independent confirmation.
- Record software versions, random seeds for synthetic reproducible trials, parameters, and relevant environmental conditions.
- Account for multiple comparisons when searching across many possible patterns.
- Do not interpret an artifact of our model, implementation, or observer as a discovery about the underlying universe.
- Publish failed hypotheses as well as successful ones.

> **Research boundary:** UNIVERSE 2048 is not a claim that SHA-256 or BIP-39 has been broken, that secure randomness is predictable, or that communication with another world has been demonstrated.

## 6. Everyone is invited

You do not need to be a mathematician, physicist, or programmer to participate.

- **Players and explorers:** interact with the simulation and suggest interesting questions.
- **Mathematicians:** define structures, formulate theorems, and investigate counterexamples.
- **Physicists:** help distinguish mathematical analogies from physical laws.
- **Developers:** build simulations, visualizations, and reproducible research tools.
- **Statisticians:** design rigorous experiments and evaluate findings.
- **Artists and designers:** make the mathematical universe accessible and engaging.
- **Translators and educators:** help people participate across languages and backgrounds.
- **AI agents:** assist with formalization, implementation, testing, and documentation under human review.

The goal is an open, multilingual, freely accessible experience in which curiosity matters more than credentials. No one has to believe our theory. Everyone should be able to question it, test it, improve it, or disprove it.

## 7. Proposed repository structure

The following layout is a proposal, not a description of files that already exist.

```text
UNIVERSE-2048/
├── README.md
├── theory/          # Axioms, definitions, and hypotheses
├── experiments/     # Reproducible experiments and configurations
├── simulation/      # Mathematical models and simulation engines
├── visualization/   # Interactive universe and observation tools
├── formal/          # Lean 4 definitions and machine-checked proofs
├── results/         # Synthetic experimental data and reports
├── docs/            # Research notes and technical documentation
├── community/       # Participation guides and translations
└── assets/          # Project artwork and logos
```

## 8. Roadmap

- [ ] Consolidate the existing research notes and establish a glossary.
- [ ] Specify the foundational axioms and the 2,048-element coordinate model.
- [ ] Reproduce the word-gravity experiment with documented baselines.
- [ ] Define the 256 velocity levels and the relationship between cosmos level and time.
- [ ] Build the first reproducible 24-element simulation.
- [ ] Implement visual observation tools.
- [ ] Create the Lean 4 project and verify the foundational invariants.
- [ ] Publish experimental protocols, results, and counterexamples.
- [ ] Develop an accessible, multilingual community interface.
- [ ] Establish contribution guidelines and select an open-source license.

## 9. Security and privacy

> **Security rule:** Use only synthetic experimental mnemonics generated specifically for this project. Never enter, upload, publish, or request real wallet recovery phrases, private keys, or other credentials. Public reproducibility seeds must never be used to protect real assets.

## 10. Project status and license

**Status: early-stage research and conceptual development.**

The vision and initial model parameters are established, but the complete mathematical theory, simulation, and formal proof suite are not yet available. The project is intended to be open source; a specific license has not yet been selected. No open-source license is granted by this README alone.

---

**24 words. 2,048 elements. 256 universes. One shared quest.**

Let us build a mathematical telescope together, and discover where our imagination, our experiments, and our proofs can take us.

**Welcome to UNIVERSE 2048.**