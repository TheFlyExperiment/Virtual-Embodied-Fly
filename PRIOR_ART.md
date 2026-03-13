# 📚 Prior Art: How This Compares

## The Landscape Before Eon's Demonstration

| Project | Organism | Neurons | Connectome-Derived? | Embodied? | Multi-Behavior? |
|---------|----------|---------|---------------------|-----------|-----------------|
| OpenWorm | *C. elegans* | ~302 | ✅ Partial | ✅ Limited | ❌ Very limited |
| DeepMind/Janelia MuJoCo Fly | *Drosophila* (RL) | N/A | ❌ | ✅ Full physics | ✅ |
| Shiu et al. 2024 (Nature) | *Drosophila* | 125,000+ | ✅ Full | ❌ Disembodied | N/A |
| **Eon Systems (this work)** | *Drosophila* | 125,000+ | ✅ Full | ✅ Full physics | ✅ |

---

## OpenWorm

**What it is**: A long-running open-source project to emulate the nervous system of *Caenorhabditis elegans*, a 1mm roundworm.

**Strengths**: Pioneered connectome-based neural emulation. Achieved some embodied simulation.

**Limitations**: *C. elegans* has only ~302 neurons — a nervous system so simple it borders on a reflex arc rather than a brain. Behavioral repertoire is highly limited. The gap between 302 neurons and 125,000 is not incremental; it spans multiple orders of magnitude of complexity.

---

## DeepMind & Janelia's MuJoCo Fly

**What it is**: A physically accurate simulation of a fruit fly body, controlled by a reinforcement learning policy trained to match biological fly behavior.

**Strengths**: Exceptional physics fidelity. Demonstrated that a simulated fly body can execute naturalistic movement.

**Limitations**: The controller is an RL policy — it was *trained to look like* a fly brain, not derived from one. There is no connectome underneath. When the body moves, it's because an AI learned to mimic biology, not because a biological circuit is running.

This is the key distinction: **mimicry vs. emulation**.

---

## Shiu et al., Nature 2024

**What it is**: The computational model of the full *Drosophila* brain underlying Eon's demonstration. Published by Eon senior scientist Philip Shiu and collaborators.

**Strengths**: Complete connectome coverage. 95% motor behavior prediction accuracy. The scientific foundation for everything Eon is building.

**Limitations at time of publication**: Disembodied. Motor outputs predicted but not actuated. A brain without a body.

---

## What Eon Added

The integration: connecting Shiu et al.'s brain model to NeuroMechFly v2's body simulation in MuJoCo, drawing on Özdil et al.'s work on centralized brain networks for body part coordination.

The result is not a new component — it's the synthesis that closes the loop. The brain had existed. The body had existed. The closed sensorimotor loop had not.

---

## Why the Distinction Matters

The difference between "trained to behave like a brain" and "is a brain running computationally" may seem subtle. It isn't.

An RL policy trained on fly behavior will generalize in ways the training distribution supports. An emulated connectome will generalize in ways the biological circuit supports — including novel stimuli, damage responses, and emergent behaviors that were never in any training set.

More fundamentally: one is a model of a brain. The other is a copy.
