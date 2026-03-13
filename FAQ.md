# ❓ FAQ: First Multi-Behavior Brain Upload

---

**Q: Wait, they uploaded a brain?**
A: Essentially, yes. They took the complete wiring diagram of a fruit fly brain — mapped from real electron microscopy data — and ran it as a computational simulation connected to a physics-simulated body. The "upload" is the connectome running on hardware instead of biology.

**Q: Is the fly brain conscious?**
A: Almost certainly no. Consciousness is still poorly understood, and there's no strong reason to think a fruit fly has subjective experience even in biological form. The demonstration is about *behavior*, not experience.

**Q: Isn't this just AI?**
A: No. AI systems (like GPT or RL agents) are *trained* from data. This system is *derived* from biology — the structure comes from real electron microscopy scans of actual tissue. The behavior emerges from the connectome's circuit dynamics, not learned weights.

**Q: Why a fruit fly?**
A: The fruit fly (*Drosophila melanogaster*) has been a model organism for neuroscience for over a century. It has a nervous system complex enough to be interesting and simple enough to map completely — 125,000 neurons versus ~86 billion in humans. It was the achievable target.

**Q: What is MuJoCo?**
A: A physics simulation engine widely used in robotics and AI research. It accurately models physical dynamics like contact, friction, and inertia — making it suitable for simulating a fly body moving through space.

**Q: What's the significance of "closing the sensorimotor loop"?**
A: Previous brain emulations either ran in isolation (no body) or controlled a body via AI (not real connectome dynamics). Closing the loop means: sensory input flows in → neural activity propagates through the real connectome → motor commands flow out → the body moves → new sensory state feeds back. This full cycle had never been demonstrated before.

**Q: How far away is a mouse brain emulation?**
A: The mouse brain has ~70 million neurons — 560× the fly's count. Eon is currently collecting the connectomic and functional data needed. Timelines are uncertain; the data collection and computational challenges are substantial.

**Q: What about a human brain?**
A: The human brain has ~86 billion neurons — roughly 688,000× the fly's count. This is a long-horizon goal. The fly demonstration establishes that the *approach* works; scaling it is the remaining challenge.

**Q: Where can I learn more?**
A: [eon.systems](https://eon.systems) — and look up the Shiu et al. 2024 Nature paper for the underlying science.
