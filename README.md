<!-- Animated typing header; static text below it is the fallback if the service is unavailable. -->
<div align="center">

# Himesh Soni

[![Typing SVG](https://readme-typing-svg.demolab.com?font=Fira+Code&size=20&pause=1200&color=38BDF8&center=true&vCenter=true&width=720&lines=Computer+Science+undergraduate;Quantum+computing+%C2%B7+Machine+learning+%C2%B7+Computer+vision;Building+systems%2C+asking+why+they+work)](https://git.io/typing-svg)

**B.Tech. Computer Science, BITS Pilani, Dubai Campus** · CGPA 9.69/10
Quantum computing · machine learning · computer vision · intelligent systems

[Portfolio](https://github.com/himeshsoni704/Portfolio) · [LinkedIn](https://www.linkedin.com/in/himesh-soni-994326310/) · [Email](mailto:himeshsoni704@gmail.com)

</div>

I'm a computer science undergraduate working at the intersection of physics
and computation: quantum key distribution under noise, ML reliability in
medical imaging, and efficient computer vision, alongside systems I build to
understand how things actually work. I helped start Qubits, our quantum
computing club, where I run introductory workshops, and I'm Vice President
of the Reflexions Photography & Videography Club.

Most of my projects start from one question: how do we tell a real signal
from noise that merely looks like one — and what did the model actually learn?

## Featured work

### [Quantum key distribution under noise](https://github.com/himeshsoni704/QuantumKeyDistribution)
Simulates BB84, BKM07, and E91 under channel noise and eavesdropping, then
tests whether ML/DL detectors learn attack signatures or just memorise a
distribution. Includes an eight-test leakage audit, feature ablations, and
generalisation tests across attack intensity and distance.
*Status: research code, paper in preparation; results are simulated, not hardware.*

### [Diabetic retinopathy reliability](https://github.com/himeshsoni704/retinopathy)
When should a retinal grading model defer instead of predict? Compares
quality, uncertainty, and task-specific error prediction as deferral signals
under image degradation, with patient-isolated splits.
*Status: pipeline implemented and smoke-tested on synthetic data; no clinical
or benchmark results claimed in the repo yet.*

### [Selective refinement for satellite segmentation](https://github.com/himeshsoni704/selective-refinement-segmentation)
A coarse SegFormer-B0 pass decides which tiles are worth extra compute
(skip / low / high refinement), predicting both corrections and damage before
spending it. On the recorded DeepGlobe six-class run: **0.6598 mIoU** over
81 images, with corrected vs. damaged pixels tracked explicitly
([metrics.json](https://github.com/himeshsoni704/selective-refinement-segmentation/blob/main/metrics.json)).

### [TerminalAI](https://github.com/himeshsoni704/terminalAi)
A local Linux agent that never sends my terminal to a cloud API: Ollama
(`qwen2.5-coder:7b`) proposes commands, ChromaDB retrieval grounds it in my
own notes and system snapshot, an LLM safety check plus my explicit
confirmation gate anything that runs.

### [RoadPulse](https://github.com/himeshsoni704/RoadPulse)
Hackathon-built smart-city road incident reporting: photo + GPS reports are
classified by Gemini, deduplicated by distance/type/time, confidence-scored
with device trust, and routed to the right department, with dispatch and
admin dashboards. End to end locally; no accuracy claimed without evaluation.

### [Indoor RF + crowd digital twin](https://github.com/himeshsoni704/indoor_rf_simulator)
Physics-first simulator of why Wi-Fi dies in one room and LoRa reaches the
house: Friis path loss, multi-wall attenuation, A* crowd agents, Gaussian
KDE density, and greedy max-coverage router placement — in the browser and
as an importable Python model.

## Elsewhere

- [Portfolio](https://github.com/himeshsoni704/Portfolio) — my portfolio site (React + 3D).
- Qubits quantum computing club: workshops and quantum-security sessions.
- Vice President, Reflexions Photography & Videography Club.

**Tools:** Python, C/C++, Java, JavaScript · PyTorch, OpenCV, scikit-learn · Linux, Git, Flask, React

*Curious about the assumptions behind a result, and what happens when they change.*
