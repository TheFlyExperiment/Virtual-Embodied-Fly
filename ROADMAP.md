# 🗺️ Roadmap: From Fly to Human

## Where We Are

```
████████████████████ COMPLETE
Drosophila melanogaster (fruit fly)
125,000 neurons | 50M synaptic connections
Multi-behavior embodied emulation: ✅ DONE
```

## Next: The Mouse

```
░░░░░░░░░░░░░░░░░░░░ IN PROGRESS
Mus musculus (house mouse)
~70,000,000 neurons | ~560× the fly
Target: complete connectome + functional recording
Tools: expansion microscopy + calcium/voltage imaging
```

## Long Horizon: Human

```
░░░░░░░░░░░░░░░░░░░░ FUTURE
Homo sapiens
~86,000,000,000 neurons | ~688,000× the fly
Requires: massive scale-up of connectomics infrastructure
```

---

## Why the Mouse Is the Critical Test

The jump from fly to mouse isn't just bigger — it's a different class of problem:

- **Data volume**: A mouse connectome will require orders of magnitude more electron microscopy
- **Functional complexity**: Mouse brains support learning, memory, emotion — not just sensorimotor loops
- **Embodiment complexity**: A mouse body has more degrees of freedom, more complex sensory systems

If the mouse brain can be emulated with behavioral fidelity, the path to human-scale becomes a question of engineering, not of scientific principle.

---

## Data Collection Strategy

Eon is combining two complementary approaches:

### Structural (the wiring)
**Expansion microscopy** physically enlarges brain tissue before imaging, allowing higher-resolution maps of synaptic connections across large volumes.

### Functional (the activation)
- **Calcium imaging**: fluorescent indicators light up when neurons fire, allowing activity to be recorded across thousands of neurons simultaneously
- **Voltage imaging**: captures the electrical signals neurons use to communicate, with higher temporal precision than calcium imaging

Tens of thousands of hours of functional recordings are being collected to capture how the connectome *activates* during real behavior — not just what connects to what, but when and how strongly.

---

## The Scientific Bet

Eon's core hypothesis: **structure determines function at sufficient fidelity**.

If you have a complete, accurate wiring diagram *and* the synaptic weights that correspond to a brain in a particular state, you can run that brain computationally and recover its behavior.

The fly demonstration is the first empirical test of that hypothesis at whole-brain scale with embodied behavior. It passed.

The mouse will be the next test — at 560× the scale.
