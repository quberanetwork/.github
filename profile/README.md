<p>
<picture>
  <source media="(max-width: 600px)" srcset="https://raw.githubusercontent.com/quberanetwork/.github/main/profile/img/banner-phone.webp">
  <img alt="Gold chip with the Qubera mark, its wires in warm light" src="https://raw.githubusercontent.com/quberanetwork/.github/main/profile/img/banner.webp" width="100%">
</picture>
</p>

**Qubera is a decentralized compute network for the quantum era, powering SI, rendering and advanced workloads.** It connects all processing units in one network, for work that is too heavy for your own computer. Contributors share their hardware and get paid for work that passes its checks.

**Website**: [qubera.network](https://qubera.network)<br>
**Roadmap**: [qubera.network/roadmap](https://qubera.network/roadmap/)<br>
**X**: [x.com/quberanetwork](https://x.com/quberanetwork)<br>
**Telegram**: [t.me/quberanetwork](https://t.me/quberanetwork)

<h2></h2>

### Open source

**[render](https://github.com/quberanetwork/render)** turns a 3D scene into a film on your own computer. It takes scenes from Blender, and from Maya, Houdini, 3ds Max, Unreal and other 3D programs as USD or FBX. Check your scene first, see how long the render takes, and continue a render that stopped.

This renders the example scene, a gold teapot:

```text
$ python3 render film teapot.blend --out teapot
Scene     teapot.blend, 24 frames of 640 x 360 with 32 samples
Hardware  Apple M5 Ultra with Blender 5.2.3
Frames    ━━━━━━━━━━━━━━━━━━━━  24 of 24
Film      teapot/film.mp4
```

**[circuits](https://github.com/quberanetwork/circuits)** explains thirteen quantum circuits, from a coin flip to a hydrogen molecule, and runs them on your own computer.

This searches for one right answer out of eight:

```text
$ node circuits run grover --seed 1
000  ━                       7
001  ━                       6
010  ━                       8
011  ━                       6
100  ━                       6
101  ━━━━━━━━━━━━━━━━━━━━  952
110  ━                       6
111  ━                       9

101 came out most often.
```

<h2></h2>

### The network

**Qubera Cloud**: ask SI a question, or turn a 3D scene into a film.<br>
**Qubera Compute**: GPUs, NPUs, TPUs and quantum processors to train AI models, render 3D scenes and study molecules.<br>
**Quantum Simulator**: run a circuit on a regular computer before you use a quantum processor.<br>
**Quantum Agent**: describe an experiment in your own words, and get the circuit and its price.<br>
**Nodes and Qubera Q1**: connect your own computer and get paid for work that passes its checks.<br>
**Hardware Marketplace**: choose the hardware that runs your task, or offer your hardware at your own price.<br>
**Quantum Layer 1**: records payments publicly, with signatures built to resist quantum attacks.
