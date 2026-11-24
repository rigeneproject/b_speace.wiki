# B-SPEACE Technical Wiki

**B-SPEACE** is the biological and bio-inspired computational layer of the **SPEACE** ecosystem, engineered as a modular peer of [`q_speace`](https://github.com/rigeneproject/q_speace) and `cellular_speace`.

It provides strictly typed, test-verified `Protocol` and `Adapter` abstractions for **bio-electric signal simulation**, **safety-gated computational organoids (Wetware-in-the-loop APIs)**, **closed-loop interoperability with `q_speace`'s hybrid classical–quantum kernel**, and architectural alignment with the **Industry P–Q–B** (Procedural–Quantum–Biological) paradigm.

> **Engineering & BCEL Boundary**: B-SPEACE is strictly a computational and software-interface framework. It makes **no claim** of biological consciousness, wetware sentience, moral agency, physical hardware qualification, universal quantum advantage, or non-local/FTL quantum communication.

---

## 1. Systemic Context: Industry P–Q–B

Within the broader **Industry P–Q–B** framework ([`docs/T002_INDUSTRY_PQB_FRAMEWORK.md`](https://github.com/rigeneproject/b_speace/blob/main/docs/T002_INDUSTRY_PQB_FRAMEWORK.md)), computational workflows integrate three complementary modalities in a closed loop:

| Layer | Designation | Role in Closed-Loop Workflows | SPEACE Implementation |
|---|---|---|---|
| **P** | Procedural (Classical) | Full classical stack (parallel compute, multiscale modelling, control, uncertainty governance, ablation evaluation) | `b_speace.orchestrator.BioOrchestrator`, `q_speace.vertical_slice` |
| **Q** | Quantum | Selected molecular/combinatorial subproblems evaluated against classical baselines under energy & `Sevo` gates | `b_speace.interop` → `q_speace` (`QuantumNeuralBridge`, `QuantumBrainSimulator`, `QuantumCostModel`) |
| **B** | Biological / Bio-inspired | Excitable bio-electric dynamics, MEA organoid substrates, and calibrated cell-free biomolecular threshold circuits | `b_speace.bioelectric`, `b_speace.organoid` *(+ planned `b_speace.biomolecular`)* |

**Core design rule — fail-closed uncertainty governance**:
- If quantum estimation uncertainty or the entropic efficiency gate (`Sevo = ΔU / ΔS_info`) fails, **P** blocks quantum dispatch and falls back to classical models.
- If biological telemetry (temperature, pH, viability, electrode impedance, or biosensor drift) or stimulation bounds violate the safety envelope, **P** blocks actuation fail-closed.

---

## 2. Modular Package Architecture

```text
b_speace/
├── bcel/           # Biological-Cybernetic Equivalence (BCEL) gate catalog
│   └── catalog.py  # Functional vs. accidental concept classifications
├── bioelectric/    # Bio-electric membrane simulation & bidirectional codecs
│   ├── types.py    # IonChannelParams, StimulationPulse, MembraneState, BioSignalFrame, EncodedBioFeatures
│   ├── protocols.py# BioElectricSimulator, BioSignalEncoder, BioSignalDecoder
│   └── adapters.py # BaseBioElectricAdapter, FitzHughNagumoAdapter, PopulationRateCodec
├── organoid/       # Wetware-in-the-loop async MEA contracts & safety interlocks
│   ├── types.py    # OrganoidLifecycleState, ElectrodeChannel, WetwareSafetyEnvelope, StimulationCommand, MEARecording
│   ├── protocols.py# OrganoidInterface, WetwareSafetyGate, WetwareTelemetrySink
│   └── adapters.py # BaseOrganoidAdapter, ChargeDensitySafetyGate, SimulatedOrganoidAdapter, InMemoryTelemetrySink
├── interop/        # Hybrid classical–quantum interoperability with q_speace
│   ├── types.py    # HybridBindingSpec, QuantumBioPacket, SevoAssessment, HybridTickResult
│   ├── protocols.py# QuantumKernelPort, BioQuantumAdapter
│   └── adapters.py # QSpeaceKernelAdapter, StandaloneQuantumKernelAdapter, BaseBioQuantumAdapter
├── orchestrator.py # BioOrchestrator & BioTickReport (closed-loop runtime)
└── cli.py          # Typer CLI entrypoint (`bspace`)
```

All cross-layer boundaries are defined as `@runtime_checkable` `typing.Protocol` interfaces so external hardware drivers, simulators, or research adapters can plug in via structural typing without forced inheritance.

---

## 3. Subsystem Specifications

### 3.1 Bio-Electric Simulation (`b_speace.bioelectric`)
- **Protocols**: `BioElectricSimulator`, `BioSignalEncoder`, `BioSignalDecoder`.
- **Reference Simulator (`FitzHughNagumoAdapter`)**: deterministic multi-channel excitable-membrane integrator using Heun's second-order Runge–Kutta scheme with symmetric ring-Laplacian diffusive (gap-junction) coupling, finite-value fail-closed checks, spike thresholding, and instantaneous power modeling (µW).
- **Codec (`PopulationRateCodec`)**: converts multi-channel `BioSignalFrame` sequences into `EncodedBioFeatures` (normalized activity distribution summing to `1.0`, phase angles in `[0, π]`, firing rate in Hz, Kuramoto phase-synchrony index, and Shannon entropy in bits) and decodes bounded `[0, 1]` control vectors back into charge-balanced biphasic `StimulationPulse` instructions.

### 3.2 Computational Organoids — Wetware-in-the-Loop APIs (`b_speace.organoid`)
- **Formal Async Lifecycle**:
  ```text
  OFFLINE -> CALIBRATING -> READY <-> STIMULATING -> SHUTDOWN
                               └──────────────────> FAULT
  ```
- **Fail-Closed Safety Interlock (`ChargeDensitySafetyGate` + `WetwareSafetyEnvelope`)**:
  Every `stimulate()` and `closed_loop_step()` call enforces hard biophysical limits before dispatch:
  - Peak voltage (`max_voltage_mv`, default `800.0 mV`) and current (`max_current_ua`, default `20.0 µA`)
  - Pulse duration (`max_pulse_duration_ms`, default `10.0 ms`) and frequency (`max_frequency_hz`, default `100.0 Hz`)
  - Per-phase charge density (`Q / A <= max_charge_density_uc_cm2`, default `30.0 µC/cm²`)
  - Charge-balanced biphasic waveform enforcement (`require_biphasic = True`)
  - Environmental & culture telemetry window (`35.5–38.0 °C`, `pH 7.2–7.55`, `viability_index >= 0.70`)
  - Typed exceptions: `OrganoidUnavailableError`, `OrganoidSafetyViolationError`, `OrganoidCalibrationError`, `OrganoidHealthError`.
- **In-Silico Reference Twin (`SimulatedOrganoidAdapter`)**: deterministic Multi-Electrode Array (MEA) twin backed by `BioElectricSimulator` with simulated electrode impedances and `InMemoryTelemetrySink` audit capture.

### 3.3 Hybrid `q_speace` Interoperability (`b_speace.interop`)
- **Zero Hard Import Dependency**: `b_speace` installs and tests standalone via `StandaloneQuantumKernelAdapter`, and automatically binds natively to `q_speace` via `QSpeaceKernelAdapter` whenever `q_speace` is present (`pip install -e ".[qspeace]"`).
- **Direct `q_speace` Mapping**:
  - `HybridBindingSpec` maps MEA/bio channel IDs to named qubit roles (`<= 16` qubits) and declares pairwise computational entanglement links (strictly information-binding; no-communication theorem).
  - `QSpeaceKernelAdapter` drives `q_speace.QuantumNeuralBridge`, `BrainQuantumCircuit` (`RY` phase encoding, `RZ` activity encoding, `CNOT` bindings), `QuantumBrainSimulator` (`phi_proxy()` + measurement), and `QuantumCostModel` (`energy_watts` + `Sevo > 1.5` gate).
  - Classical measurement outcomes are transformed into bounded `[0, 1]` feedback modulation vectors returned to the bio/organoid layer.

### 3.4 BCEL Gate (`b_speace.bcel`)
Mirrors `q_speace/bcel/catalog.py`. Every biological/cybernetic concept is explicitly registered as:
- **`functional`**: retained as a testable mathematical, control-theoretic, or software-safety rule (e.g., excitable ODEs, Laplacian coupling, charge-density interlocks, `Sevo` gating).
- **`accidental`**: non-operational biological metaphor removed in silicon and prohibited in runtime claims (e.g., organoid consciousness/sentience, vitalist agency, non-local bio-quantum signaling).

---

## 4. Installation & Quickstart

### Install
```bash
git clone https://github.com/rigeneproject/b_speace.git
cd b_speace
pip install -e ".[dev]"

# Optional native q_speace kernel integration:
pip install -e ".[qspeace]"
```

### CLI Commands (`bspace`)
```bash
bspace bcel list                           # Inspect functional vs. accidental BCEL classifications
bspace bio simulate -c 4 -s 20             # Run deterministic FitzHugh-Nagumo simulation
bspace organoid probe -c 4 -t 3            # Run in-silico MEA calibration & closed-loop probe
bspace bridge run -t 5 -c 4 --standalone   # Run BioOrchestrator with standalone quantum kernel
bspace bridge run -t 5 -c 4 --prefer-qspeace # Run BioOrchestrator bound to live q_speace kernel
```

### Python Closed-Loop Example
```python
import asyncio
from b_speace import BioOrchestrator

async def main() -> None:
    orch = BioOrchestrator(num_channels=4, prefer_qspeace=True, seed=42)
    try:
        reports = await orch.run(ticks=5)
        for r in reports:
            print(
                f"tick={r.tick} spikes={r.total_spikes} "
                f"phi={r.coherence_phi:.3f} sevo={r.sevo:.2f} "
                f"blocked={r.gate_blocked} backend={r.backend_name}"
            )
    finally:
        await orch.stop()

asyncio.run(main())
```

---

## 5. Worked Industrial Benchmark: Water-Treatment Filter Development

Documented in [`docs/T002_INDUSTRY_PQB_FRAMEWORK.md`](https://github.com/rigeneproject/b_speace/blob/main/docs/T002_INDUSTRY_PQB_FRAMEWORK.md), the reference Industry P–Q–B evaluation workflow tests whether closed-loop coordination reduces physical trials in filter material discovery:

- **Ablations**: `P-only` (incumbent classical surrogate + lab analytics) vs. `P + Q` vs. `P + B` vs. full `P + Q + B` triad (with periodic analytical verification such as LC-MS/ICP-MS).
- **Cross-scale feedback**: if `Q` predicts strong binding affinity but downstream cell-free screening (`B`) triggers early contaminant breakthrough, `P` schedules a lower-flow trial to test kinetic/contact-time limits before discarding the material.
- **Pre-registered metrics**: physical trials to target removal specification, wall-clock time, end-to-end energy, analytical agreement rate, and explicit separation of **fixed setup/calibration costs** vs. **marginal per-trial costs**.

---

## 6. Quality Gates & Engineering Discipline

Defined in [`AGENTS.md`](https://github.com/rigeneproject/b_speace/blob/main/AGENTS.md) and enforced via GitHub Actions ([`.github/workflows/ci.yml`](https://github.com/rigeneproject/b_speace/blob/main/.github/workflows/ci.yml)):

```bash
ruff check b_speace tests
black --check b_speace tests
mypy b_speace
python -m compileall -q b_speace
pytest -v
```

### Key References
- [`docs/T001_BSPEACE_ARCHITECTURE_SPEC.md`](https://github.com/rigeneproject/b_speace/blob/main/docs/T001_BSPEACE_ARCHITECTURE_SPEC.md) — Modular Architecture & Protocol/Adapter Specification
- [`docs/T002_INDUSTRY_PQB_FRAMEWORK.md`](https://github.com/rigeneproject/b_speace/blob/main/docs/T002_INDUSTRY_PQB_FRAMEWORK.md) — Industry P–Q–B Hybrid Architecture & Water-Treatment Worked Example
- [`AGENTS.md`](https://github.com/rigeneproject/b_speace/blob/main/AGENTS.md) — Engineering Modes, BCEL Gate, and Non-Negotiable Safety Invariants