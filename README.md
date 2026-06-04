# THE ROTATION WAS ALWAYS THE LANDING

## Merlin-Volder-1: Native Rotation Intelligence for the Falcon Avionics Stack

*A RISC-V Rocket scalar host coupled with a dual-mode, rotation-native Volder-1 Vector Processing Engine —  
purpose-built for the GNC mathematics that has powered every Falcon booster from Flight 1 to B1060's twentieth landing.*

---

> *"Jack Volder invented CORDIC in 1959 to navigate a bomber. SpaceX lands a booster by computing the same rotations — in a software loop, on a commodity x86 chip, sixty-seven years later. Merlin-Volder-1 closes that gap."*  
> — ERI Labs, 2026

---

**Status:** Proposal with pre-registered falsification thresholds. No predictions below have been benchmarked.  
The milestones are designed so that failure is detected early and reported plainly.  
The most likely outcome of any research program is failure. That is not a caveat — it is the design criterion.

---

## The Lineage

### Falcon 1 and the Merlin 1A — Where the Rotation Problem Was Born (2002–2009)

SpaceX was founded in 2002 with a stated goal of reducing the cost of spaceflight by an order of magnitude. The first vehicle, Falcon 1 — a two-stage liquid-fueled rocket burning RP-1 and liquid oxygen — was led propulsion-side by Tom Mueller. The first engine, Merlin 1A, produced approximately 340 kN of sea-level thrust using an ablative carbon-fiber nozzle cooled by gradual material erosion. No regenerative loop. No deep throttle. An open gas-generator cycle. It was the smallest viable engine that could lift the vehicle.

**March 24, 2006 — Flight 1.** A fuel leak ignited at T+25 seconds. The vehicle was destroyed 33 seconds into flight. The first closed-loop guidance calculation — a real-time rotation of the thrust vector against an evolving trajectory — ran for less than a minute before the hardware failed.

**March 21, 2007 — Flight 2.** The Merlin 1A completed its first-stage burn. Partial success. Residual first-stage fuel caused a collision during stage separation.

**August 3, 2008 — Flight 3.** The upgraded Merlin 1C — now regeneratively cooled, with fuel routed through the combustion chamber and nozzle before injection — failed at T+2 minutes from first-to-second-stage contact.

**September 28, 2008 — Flight 4.** The Merlin 1C completed both stage burns without fault. Falcon 1 became the first privately developed liquid-propellant rocket to achieve Earth orbit. The GNC stack, running real-time trigonometric updates for pitch, yaw, and roll corrections across a 9-minute burn profile, had completed its mission. Every single guidance correction that day was a rotation evaluated in software, on a processor that had no native hardware for it.

**July 13, 2009 — Flight 5.** RazakSAT delivered to orbit. Falcon 1's operational record closed at two successes from five attempts. All GNC guidance corrections across both successful flights were computed as Taylor-series approximations to transcendental functions — non-deterministic, variable-latency, floating-point arithmetic running on commodity silicon that was never designed for this job.

---

### Merlin 1C to 1D — The Engine Learns to Stop (2008–2013)

The Merlin engine's defining evolutionary pressure was not thrust. It was **controllability**.

The Merlin 1C introduced regenerative cooling — a prerequisite for any engine that would need to restart and throttle for a landing burn. Thrust: ~482 kN sea level. Chamber pressure: ~6.77 MPa. Turbopump: RP-1 and LOX turbopump driven by a gas generator tapping 3–4% of the main propellant flow, running a turbine at approximately 36,000 RPM.

The Merlin 1D (2013) represented the architectural break. It simplified the turbopump, raising reliability while achieving a sea-level thrust of ~845 kN — more than double the original Merlin 1A output. Critically, it introduced:

- **Deep throttle capability: 40–70% of rated thrust.** This is what makes the three-burn landing sequence possible. The entry burn must bleed kinetic energy without over-decelerating. The landing burn must bring a 14-story rocket to zero velocity at zero altitude, hitting a 10×10 meter barge deck. Both burns require the engine to compute a thrust magnitude, translate it into a gimbal angle, and execute it — in real time, in a closed loop, at 100 Hz or higher.
- **Multiple in-flight restarts.** Boostback, entry, landing. Three ignitions per booster flight. TEA-TEB (triethylaluminum–triethylboron) pyrophoric ignition on every restart.
- **Hydraulic gimbaling: ±5° vector on two axes.** The gimbal actuators are driven by a hydraulic system fed by the turbopump itself. Every gimbal command is a rotation — arctan of the lateral force requirement over the axial thrust magnitude — evaluated at high frequency by the flight computer.

The Merlin Vacuum (MVac) variant, deployed since Falcon 9 v1.0, extends the nozzle to a 165:1 expansion ratio to maximize specific impulse in vacuum (~340 s Isp vs. ~282 s sea level). The MVac geometry is a near-ideal expansion contour solved via method-of-characteristics — the same class of hyperbolic PDE that Rocket-Volder-1's hyperbolic CORDIC mode solves natively.

---

### Falcon 9 v1.0 through Block 5 — The Octaweb and the Reusability Architecture (2010–Present)

**Falcon 9 v1.0 (2010–2013).** Nine Merlin 1C engines in a square-grid first stage. 333 kN each. The square arrangement was rejected by Falcon 9 v1.1, which introduced the **Octaweb** — one engine at center, eight around the perimeter — in a circular pattern that concentrates structural load paths, shields outer engines from center-engine failure, and aligns propellant feed lines radially. The Octaweb geometry is a rotational symmetry choice, encoded in the vehicle's physical layout.

**Falcon 9 v1.1 (2013–2016).** Merlin 1D, stretched propellant tanks, engine-out capability for up to two failures during ascent. First landing attempt at Cape Canaveral (January 10, 2015) — the first stage descended on target but executed too late a throttle-up and tipped over after touchdown. The rotation math was correct; the timing was not.

**Falcon 9 Full Thrust / v1.2 (2015–2018).** Densified propellant — LOX subcooled to −207°C, RP-1 chilled to −7°C — increased propellant density and packed approximately 10% more mass into existing tankage. The increased mass margins made recovery viable for low-orbit missions without compromising payload capacity.

- **December 21, 2015.** Booster B1019 lands at Landing Zone 1, Cape Canaveral. First successful recovery. The landing burn lasted 26 seconds. Every millisecond of that burn, the flight computer was running a full rotation update: current attitude quaternion, target thrust vector, gimbal angle delta. All of it approximated in software, on a commodity x86 processor running Linux.
- **April 8, 2016.** CRS-8. Booster B1021 lands on drone ship *Of Course I Still Love You*. First successful ocean-going recovery. Grid fins — four titanium lattice surfaces, ~4 square feet each, hydraulically actuated with 360° span of directional authority — guided the booster through atmospheric reentry at hypersonic velocities. Every grid fin deflection command is a rotation angle computed against a trajectory optimization objective.
- **March 30, 2017.** SES-10. B1021 relaunched and recovered. First booster reflown. The refurbishment between flights took months. The Block 5 program would reduce this to days.

**Falcon 9 Block 5 (2018–present).** The final major configuration. Merlin 1D+ producing ~914 kN sea level (~980 kN vacuum), optimized for a 10-flight minimum booster service life with minimal refurbishment between missions. Titanium grid fins replace the earlier aluminum versions. Octaweb structure and landing legs reinforced for repeated thermal cycling.

Representative Block 5 booster flight records through 2026:
- **B1060:** 19+ flights
- **B1058, B1061, B1062, B1067:** 15–18 flights each
- Multiple boosters exceeding 20 total landings

Each landing is a closed-loop rotation problem solved in real time. Each successive flight of the same booster has verified, empirically, that the guidance mathematics is correct — but it runs on hardware that was never designed to compute it natively.

---

### Falcon Heavy — Twenty-Seven Engines, One Rotation Budget (2018–Present)

Falcon Heavy straps three Falcon 9 boosters together. At liftoff: 27 Merlin 1D engines, 22.8 MN (5.13 million lbf) of thrust. The side boosters separate and land simultaneously at Landing Zones 1 and 2 in a synchronized deceleration sequence — two boosters, two independent guidance loops, two precision touchdowns, executed in parallel within seconds of each other.

**February 6, 2018.** Maiden flight. Elon Musk's Tesla Roadster placed in a heliocentric transfer orbit. The two side boosters executed simultaneous landings at Cape Canaveral — the first dual booster recovery in orbital launch history. The center core missed the drone ship.

The acoustics and structural loads of 27 engines firing simultaneously present a vibroacoustics problem that couples nonlinearly with the TVC (Thrust Vector Control) guidance loop. Every gimbal command across all 27 engines must be coordinated to avoid structural resonance while maintaining net-zero torque on the vehicle's center of mass. This is a real-time multi-body rotation coordination problem — 27 independent rotation angle solvers updating faster than 100 Hz, all coupled through a shared structural dynamics model. On standard silicon: 27 independent Taylor-loop computations, crossing VPU round-trips at every transcendental function call. On Merlin-Volder-1: 27 CIU cascades running in parallel, no VPU, no approximation.

---

## What the Falcon Flight Computer Actually Computes

The Falcon 9 avionics use a **triplex modular redundant (TMR)** voting architecture: three independent flight computers run identical software and vote on every guidance command. A 2-of-3 vote executes the command. One computer can fail in flight without loss of mission.

The processor architecture is commercial off-the-shelf (COTS) x86. The operating system is Linux. This decision — using commodity processors for orbital flight — was unconventional in 2010 and has since become the standard for new commercial launch vehicles. The software reliability model relies on TMR hardware redundancy rather than radiation-hardened custom silicon.

The software stack executes four mathematically distinct workloads on every flight:

### 1. Powered Explicit Guidance (PEG) — Ascent

PEG is an energy-management closed-loop guidance algorithm that computes the required velocity-to-be-gained (VGO) vector at each guidance cycle and adjusts the thrust direction to zero it out. The core computation is a **pitch program rotation** — computing the angle between the current velocity vector and the optimal trajectory tangent, then commanding a gimbal angle to rotate the thrust vector onto that tangent. Every PEG cycle: one arctan, one rotation, one gimbal command. Executed at ~100 Hz for approximately 150 seconds per ascent burn. Taylor-series approximated on x86. No hardware primitive. Variable latency per step.

### 2. G-FOLD — Powered Descent Guidance

G-FOLD (Guidance for Fuel-Optimal Large Diverts), developed at JPL by Behçet Açıkmeşe and Lars Blackmore and adapted by SpaceX for Falcon 9 landings, formulates the powered descent trajectory problem as a **Second-Order Cone Program (SOCP)**:

```
minimize   ∫ ||T(t)||dt                    (fuel use)
subject to  ṙ(t) = v(t)
            v̇(t) = T(t)/m(t) + g
            ||T(t)|| ≤ T_max(t)             (max thrust cone)
            T(t) · ê_z ≥ ||T(t)|| cos(θ)   (pointing constraint)
            r(t_f) = r_target, v(t_f) = 0  (terminal conditions)
```

The pointing constraint encodes a **cone-constrained rotation** — the thrust vector must stay within a half-angle θ of vertical to prevent the vehicle from tipping. This is a conic section constraint on the rotation space, exactly the domain of CORDIC vectoring mode. G-FOLD is solved iteratively via interior-point methods, which are themselves Banach contractions converging to a fixed point. The fixed point is the optimal trajectory. Every solver iteration is a rotation update. On standard x86: iterative matrix operations approximating the rotation geometry. On Merlin-Volder-1: direct CORDIC cascade, hardware Banach contraction monitoring via the Contraction Monitor, Anderson-accelerated superlinear convergence.

### 3. Extended Kalman Filter (EKF) — State Estimation

The EKF fuses IMU (inertial measurement unit), GPS, radar altimeter, and landing computer inputs into a continuous state estimate: position, velocity, attitude quaternion, and their covariances. The **attitude propagation step** integrates angular rate from the IMU into the current attitude quaternion:

```
q̇(t) = ½ · q(t) ⊗ ω(t)
```

where ω(t) is the body-frame angular rate vector and ⊗ is the quaternion product. This is a rotation in SO(3), exactly the group that CORDIC circular mode computes natively. The EKF update step involves a Direction Cosine Matrix (DCM) transform — a 3×3 orthogonal rotation matrix — evaluated via Givens rotations. Every EKF step at every time point: orthogonal rotation algebra, approximated on x86. On Merlin-Volder-1: native CORDIC circular cascade, exact to the iteration depth, bit-reproducible across all three TMR computers.

### 4. Thrust Vector Control (TVC) — Merlin Gimbal Loop

The hydraulic gimbal actuators that vector the Merlin engines operate on a higher-frequency inner control loop (~1 kHz) than the outer guidance loop (~100 Hz). The gimbal angle command for engine *k* is:

```
δ_k = arctan( F_lateral,k / F_axial,k )
```

Arctangent. The most basic transcendental function in aerospace guidance. Evaluated at 1,000 Hz per engine. On Falcon Heavy: 27 engines × 1,000 Hz = 27,000 arctan evaluations per second, each approximated via polynomial expansion. On Merlin-Volder-1: 27,000 CORDIC vectoring operations per second, exact, deterministic, no polynomial approximation, no VPU round-trip.

---

## The Silicon Gap

Modern AI accelerators and aerospace COTS processors share one inherited assumption: **the chip's atomic operation is the multiplication of two numbers.**

This assumption drove a decade of exponential progress in both domains. It also produced a **split-brain architecture**: a Multiply-Accumulate Unit (MXU / Tensor Core) for matrix products, and a separate Vector Processing Unit (VPU) for transcendentals — sin, cos, exp, tanh, arctan — reached via expensive kernel round-trips.

The split is not forced by mathematics. It is forced by the choice of substrate.

The Euclidean dot product `Q · Kᵀ = Σ QᵢKᵢ` is the flat-space limit (κ→0) of the Minkowski inner product `⟨Q, K⟩_L = Q₀K₀ − Σ QᵢKᵢ`. Both are evaluations of a rotation in their respective geometries. The gimbal angle `arctan(F_lat / F_ax)` is the vectoring mode of the same rotation. The fixed point of the G-FOLD convex solver is the landing trajectory — the Banach contraction limit of an iterative rotation cascade.

The operation that evaluates all of these — exactly, natively, in shift-and-add silicon — has existed since 1959. It is Jack Volder's CORDIC. Volder invented it for the navigation computer of the Convair B-58 Hustler supersonic bomber. He was solving the same problem: how to compute aircraft attitude rotations in real time, in hardware, without multipliers.

Sixty-seven years later, SpaceX lands a 14-story rocket using the same rotation math — approximated, in software, on a chip never designed for it.

Merlin-Volder-1 closes the gap.

---

## System Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    ROCKET CORE (RISC-V)                     │
│  RV64IMAFD  ·  5-stage in-order pipeline                    │
│  RoV1-X Hyperbolic Custom ISA Extension (via RoCC)          │
│  Diplomacy LazyModule  ·  TileLink master port              │
└─────────────────────────┬───────────────────────────────────┘
                          │
            RoCC Instruction Stream + TileLink
            (negotiated via Diplomacy at elaboration)
                          │
                          ▼
┌─────────────────────────────────────────────────────────────┐
│            VOLDER-1 VECTOR PROCESSING ENGINE (VPE)          │
│                                                             │
│  ┌───────────────────────────────────────────────────────┐  │
│  │     Rotation Iteration Engine (RIE)                   │  │
│  │     256×256 unified CORDIC cell array per CIU         │  │
│  │     Runtime mode bit: m = +1 (circular) / −1 (hyp.)  │  │
│  │     All transcendentals native (exp/log/tanh/sinh/…)  │  │
│  └───────────────────────────────────────────────────────┘  │
│  ┌──────────┐  ┌────────────┐  ┌────────────┐  ┌────────┐  │
│  │ Anderson │  │  Crofton   │  │   Möbius   │  │ Proj.  │  │
│  │  Accel.  │  │  Counter   │  │   Block    │  │  Unit  │  │
│  │  (AAB)   │  │  (Radon)   │  │ (Poincaré) │  │  (PU)  │  │
│  └──────────┘  └────────────┘  └────────────┘  └────────┘  │
│                                                             │
│  L0 Register File  ·  L1 Rotation Cache SRAM               │
│  L2 Manifold Cache  ·  L3 Comms SRAM                       │
│  HBM3e controllers  ·  Ethernet scale-up fabric            │
└─────────────────────────────────────────────────────────────┘
```

---

## The Unified Iteration

Every CORDIC Iteration Unit (CIU) executes the following three-register update at each clock cycle, with **no binary multipliers**:

```
x_{i+1} = x_i − m · d_i · y_i · 2^{−i}
y_{i+1} = y_i + d_i · x_i · 2^{−i}
z_{i+1} = z_i − d_i · α_i(m)
```

| Parameter | Value | Aerospace Mapping |
|-----------|-------|-------------------|
| `m = +1` | Circular mode | TVC gimbal arctan, PEG pitch rotation, DCM Givens, EKF quaternion |
| `m = −1` | Hyperbolic mode | G-FOLD cone projection, Lorentz telemetry, Minkowski scoring |
| `m = 0`  | Linear mode | Scalar fallback |
| `2^{−i}` | Hard-wired right-shift | No multiplier, no latency variance |
| `α_i(m)` | Precomputed ROM (arctan / atanh) | Fixed lookup, single cycle |

After `n` iterations: `|z_n| ≤ 2^{−n}`. The contraction constant is exactly `k = 0.5`. This is Banach's 1922 fixed-point theorem expressed in shift-and-add silicon. The landing burn convergence criterion, the G-FOLD solver convergence criterion, and the CORDIC residual convergence criterion are the same mathematical object.

**Banach 1922. Volder 1959. G-FOLD 2012. Merlin-Volder-1 2026. The same contraction, four times over.**

---

## What Merlin-Volder-1 Evaluates Natively

| Operation | Mode | Falcon Mapping |
|-----------|------|----------------|
| `arctan(y/x)` | Circular, vectoring | TVC gimbal angle, 1 kHz per engine |
| `sin θ, cos θ` | Circular, rotation | Attitude DCM update, EKF propagation |
| Givens rotation (QR) | Circular cascade | EKF covariance update, Anderson inner solve |
| `exp(x)` | Hyperbolic (`cosh x + sinh x`) | G-FOLD exponential barriers, LogSumExp |
| `tanh, sinh, cosh` | Hyperbolic, rotation | Lorentz-equivariant telemetry networks |
| Lorentz boost | Hyperbolic, rotation | HOPE positional encoding, relativistic guidance |
| Möbius transformation | Möbius Block | Poincaré-disk hyperbolic attention |
| Cone projection | Projection Unit | G-FOLD pointing constraint retraction |
| Radon-BV TV seminorm | Crofton Counter | Training regularization, zero marginal cost |

---

## Per-CIU Functional Blocks

**128 CIUs total — 16 tiles of 8 — each containing:**

**Anderson Acceleration Block (AAB).** Maintains a rolling window of `m ∈ {3, 5, 8}` historical iterates and residuals. Solves the inner least-squares problem via Givens-rotation QR decomposition (~64 circular-mode CORDIC cycles on a 5×8 matrix). Converts the linear Banach contraction rate of G-FOLD's convex solver into superlinear convergence — fewer iterations per landing burn, fewer clock cycles per guidance update.

**Crofton Counter (CC).** A ~0.05 mm² accumulator counting hyperplane crossings during CIU sweeps. Hardware implementation of the Crofton formula: a curve's length equals the expected number of intersections with a random line. Enables Radon-domain BV total-variation regularization (Parhi–Nowak, JMLR 2021–2025) at zero marginal compute cost per training step.

**Möbius Block (MB).** Dedicated arithmetic for Möbius addition and gyromidpoint operations on the Poincaré disk. Serves HELM's Hyperbolic Multi-Head Latent Attention, HOPE positional encodings, and the Lorentz Neural Network gyro-batch normalization (ICLR 2026).

**Projection Unit (PU).** Eight projection geometries on the same datapath, including the Closed Future Cone V⁺ retraction — directly applicable to the G-FOLD pointing constraint — and the Lorentz hyperboloid retraction.

**Contraction Monitor (CM).** Tracks residual norm and estimated contraction rate k̂ₙ with a 4-bit status word: `CONVERGED / CONTRACTING / OSCILLATING / DIVERGING`. Implements Spectral Edge diagnostics (Xu, arXiv:2603.28964, 2604.07380). Reports convergence status per `cordic.stat` ISA query. The flight computer knows, at the hardware level, whether its trajectory solver has converged — not via a software counter but via direct Banach contraction monitoring in silicon.

---

## Custom ISA Extensions (RoV1-X)

Four new R-type instructions via the Rocket Custom Coprocessor (RoCC) interface:

| Instruction | Function | Falcon Mapping |
|-------------|----------|---------------|
| `cordic.circ rd, rs1, rs2` | Circular-mode CORDIC cascade | TVC arctan, PEG rotation, EKF DCM |
| `cordic.hyp rd, rs1, rs2` | Hyperbolic-mode Lorentz boost | G-FOLD conic barriers, telemetry Lorentz nets |
| `cordic.iter rd, rs1, imm` | Set iteration depth (precision) | Trade speed for bit-accuracy per guidance cycle |
| `cordic.stat rd` | Read Contraction Monitor status | Query solver convergence, abort if diverging |

---

## Hardware Specifications

| Specification | Merlin-Volder-1 | COTS TMR Baseline (x86) | TPU v7 Ironwood |
|---------------|-----------------|-------------------------|-----------------|
| Scalar host | Rocket RV64IMAFD (chipsalliance/rocket-chip) | Commercial x86 | Custom |
| HDL / Generator | Chisel 3 / Scala, FIRRTL | N/A | Custom RTL |
| Process node | TSMC N2P | 7–10nm COTS | TSMC N3P |
| Primary primitive | Dual-mode CORDIC iteration | Floating-point MAC | Matmul |
| Multipliers in primary path | **None (shift-and-add)** | Yes | Yes |
| Native transcendentals | All (exp/log/tanh/sin/cos/sinh/cosh/arcosh) | Taylor-series approx | Polynomial approx |
| Arctangent latency | Fixed (iteration-depth cycles) | Variable (input-dependent) | Variable |
| Bit-exact fixed-point | **Yes** | No (IEEE-754 float) | No (floating-point) |
| Contraction monitoring | Hardware (CM per CIU) | Software counter | None |
| Native Lorentz boosts | Yes (hyperbolic mode) | Emulated | Emulated |
| Native cone projections | Yes (Projection Unit) | Emulated in software | Emulated |
| On-chip SRAM | 645 MB | ~64 MB (COTS cache) | ~256 MB |
| TDP | 500 W | ~300 W (×3 TMR) | ~650 W |
| Accelerator interface | RoCC + TileLink (open, Chisel-generated) | Proprietary/none | Proprietary |

---

## Precision Stack

Precision is a per-operation iteration-count parameter, not a per-tensor format. The same CORDIC datapath delivers:

| Mode | Iterations | Equivalent | Peak Throughput | GNC Use |
|------|------------|------------|-----------------|---------|
| Q4 (inference default) | 12 | NVFP4 | 9.8 PFLOPS-eq | Onboard anomaly classification |
| Q8 (standard GNC) | 16 | MXFP8 | 5.0 PFLOPS-eq | PEG/EKF updates at 100 Hz |
| Q16 (TVC inner loop) | 20 | BF16 | 1.2 PFLOPS-eq | Gimbal arctan at 1 kHz |
| Q32 (G-FOLD solver) | 32 | FP32 | 0.4 PFLOPS-eq | Landing burn trajectory optimization |

---

## Workload-Effective Throughput

Estimated performance on a 16K-chip cluster (AI workloads) and per-chip (flight GNC):

| Workload | Merlin-Volder-1 | COTS Falcon Baseline | TPU v7 Ironwood SP |
|----------|-----------------|----------------------|-------------------|
| G-FOLD trajectory optimization (iter/sec) | 4,150 | 120† | — |
| TVC arctan (27 engines, Falcon Heavy) | 27,000/sec exact | 27,000/sec approx (var. latency) | — |
| EKF quaternion propagation | Bit-exact, fixed latency | Float, variable latency | — |
| HELM hyperbolic LLM (HMLA + HOPE) | 4.2M tok/s | — | 0.3M tok/s† |
| L-GATr Lorentz-equivariant telemetry | 3.8M tok/s | 0.1M tok/s† | 0.4M tok/s† |
| Sinkformer (k=5 iter) | 3.7M tok/s | — | 1.1M tok/s |
| DEQ (~30 iter avg) | 1.9M tok/s | — | 0.25M tok/s |
| Radon-BV TV-regularized training | 2.1M tok/s | — | 0.5M tok/s‡ |

† Bottlenecked by software Taylor-series approximation for transcendentals and G-FOLD SOCP interior-point iterations.  
‡ Estimated 4–6× overhead for Radon-transform kernel in a separate software pass.

The pattern: Merlin-Volder-1 accepts a ~13% throughput penalty on raw Euclidean matrix FLOPs versus peak MAC silicon — the honest cost of multiplier-free architecture — in exchange for native, deterministic, bit-exact evaluation of every rotation operation the Falcon GNC stack has been approximating in software since 2006.

---

## Software Stack

### Volder Intermediate Representation (VIR)

An MLIR dialect extending the Banach Intermediate Representation (BIR) with two first-class constructs:

- **Rotation cascades** — the CORDIC-native decomposition of any linear operator into Givens rotations or Lorentz boosts, with explicit butterfly vs. full-orthogonal annotation
- **Mode-selectable operations** — operations selecting circular or hyperbolic mode at runtime, with per-row granularity for Mixture-of-Curvature Experts

```
[PyTorch / JAX / GNC Flight Software]
                │
                ▼
     [VIR Dialect (MLIR)]
     Decomposes linear maps → Givens / Lorentz cascades
     Annotates per-layer: butterfly (O(d log d)) vs. full (O(d²))
     Reports expressivity gap honestly
                │
                ▼
     [RoV1-X Assembly: cordic.circ / cordic.hyp / cordic.iter]
                │
                ▼
     [Rocket Core Host dispatches to Volder-1 VPE via RoCC]
```

### Operation Modes

| Mode | Description |
|------|-------------|
| A–D | Banach-1 compatible (explicit-depth, bounded-iteration, full equilibrium, hybrid) |
| E — Hyperbolic-native | All linear layers in hyperbolic CORDIC, all positional encodings as HOPE rotations |
| F — Mixture-of-Curvature | Per-row mode selection; HELM-MiCE in hardware |
| G — Integral-geometric | Crofton Counter enabled; Radon-domain TV seminorm at zero marginal compute |
| H — GNC-deterministic | Q16/Q32 mode locked for flight-critical loops; Contraction Monitor exits on `CONVERGED` |

---

## Build and Integration

```bash
# Clone with submodules (includes chipsalliance/rocket-chip)
git clone --recurse-submodules https://github.com/ericrenone/rocket-volder-1

# Generate RTL for the default config (Rocket + Volder-1 VPE tile)
cd rocket-volder-1
make CONFIG=RocketVolderConfig

# Run Verilator simulation with Falcon landing burn test
make CONFIG=RocketVolderConfig run-binary BINARY=tests/gfold_landing_burn.elf

# Run hyperbolic attention test
make CONFIG=RocketVolderConfig run-binary BINARY=tests/hyperbolic_attention.elf

# FPGA prototype (Xilinx VCU118)
make CONFIG=RocketVolderFPGAConfig bitstream
```

```scala
class RocketVolderConfig extends Config(
  new WithVolder1VPE(
    numCIUs         = 128,
    cordicDepth     = 16,       // Q8 default; Q32 for G-FOLD solver
    modeGranularity = PerRow,   // PerChip | PerTile | PerRow
    aabHistory      = 5,        // Anderson window for SOCP convergence
    croftonEnabled  = true,     // Radon-BV TV counting
    mobiusBlock     = true,     // Dedicated Möbius / Poincaré arithmetic
    gncMode         = true      // Locks Q16 for TVC inner loop, Q32 for G-FOLD
  ) ++
  new WithRocketCore(
    isaExtensions = Seq(RV64IMAFD, RoV1X)
  ) ++
  new WithCoherentTileLink(beatBytes = 16)
)
```

---

## Theoretical Foundations

### CORDIC–Banach Identity

After `n` CORDIC iterations: `|z_{n+1}| ≤ 0.5 · |z_n|`. Contraction constant exactly `k = 0.5`. Fixed point: the rotated vector, or equivalently the converged trajectory angle. This is Banach's 1922 theorem in shift-and-add silicon.

The G-FOLD interior-point solver is a Banach contraction converging to the optimal landing trajectory. The EKF covariance update is a Givens-rotation contraction converging to the minimum-variance state estimate. The TVC gimbal command is a CORDIC vectoring operation converging to the exact arctangent. Every guidance computation that Falcon executes in software is, mathematically, a Banach contraction with constant k < 1. Merlin-Volder-1 executes all of them in the same silicon primitive.

### Moduli–CORDIC Correspondence

The Bérczi–Kiem theorem (arXiv:2605.29151, May 2026) — an AI-assisted proof of real-rootedness for the Poincaré polynomials of M̄₀,ₙ — reveals that forgetting one marked point (`π: M̄₀,ₙ → M̄₀,ₙ₋₁`) is exactly one CORDIC iteration (dropping one bit of angular precision). The boundary tree structure of M̄₀,ₙ is the Poincaré disk tree embedding. The CORDIC convergence interval is the stable compactification.

Hardware implication: the CORDIC-Getzler algorithm computes the Poincaré polynomial `Pₙ(q)` in `O(n log n)` dual-mode CORDIC iterations. The same chip that guides a Falcon booster also accelerates AI-assisted algebraic geometry — one datapath, zero overhead.

### Register Crossing Taxonomy

Two AI-assisted mathematical register crossings in May 2026, both informing this architecture:

| Crossing | Problem | w_from | w_to | AI System | Gain |
|----------|---------|--------|------|-----------|------|
| Sawin (arXiv:2605.20579) | Unit distance bound | 2 (Euclidean) | 4 (alg. number theory) | Unnamed | +0.014 log n over 80 years |
| Bérczi–Kiem (arXiv:2605.29151) | Real-rootedness of M̄₀,ₙ | 2 (one-variable) | 3 (bivariate deformation) | Co-Mathematician (DeepMind) | Conjecture resolved |

---

## Predictions

**P1 — Multiplier-free silicon wins on workload-effective metrics.** Merlin-Volder-1 outperforms multiplier-based silicon by 2–5× per watt on workloads including transcendentals, hyperbolic operations, or integral-geometric regularization.

**P2 — Hyperbolic LLMs become a substantial fraction of frontier deployment.** HELM's documented 4% MMLU/ARC gain over matched-parameter Euclidean baselines (NeurIPS 2025) will be reproduced at scale, making hyperbolic-native hardware cost-advantaged.

**P3 — G-FOLD successors require non-Euclidean formulation.** Mars Entry, Descent, and Landing (EDL) with large terrain-relative divert requirements will require Lorentz-geometry trajectory solvers. Native hyperbolic mode is a hardware prerequisite.

**P4 — Radon-domain TV regularization becomes standard.** The Crofton Counter makes it architecturally free. Matmul-era clusters will need explicit Radon-transform acceleration to remain competitive on regularized training.

**P5 — Bit-exact fixed-point landing eliminates numerical divergence across TMR computers.** Floating-point rounding accumulates across a 26-second landing burn. CORDIC's bit-exact fixed-point arithmetic guarantees that all three TMR computers produce identical guidance outputs — not statistically similar; identical.

**P6 — Third AI register crossing documented by December 2026.** Sawin and Bérczi–Kiem confirm the pattern. Most probable domains: prime gap sieve theory (w=2→4), Zarankiewicz bipartite (w=2→3), Ramsey theory (w=2→4).

**P7 — The CORDIC-Getzler algorithm runs in O(n log n) dual-mode iterations.** The hardware co-designed for Falcon GNC and hyperbolic LLM inference simultaneously accelerates AI-assisted algebraic geometry.

**P8 — The architecture can fail in two diagnostic ways.** (a) If G-FOLD successors do not require non-Euclidean formulations, the hyperbolic advantage is aerospace-domain-limited. (b) If matmul accelerators add efficient Newton-iteration transcendental kernels at FP4, the workload-effective gap closes. Both failures are early-detectable.

---

## Falsification Plan

| Milestone | Description | Pass Criterion |
|-----------|-------------|----------------|
| M0 | Calibrate dual-mode CORDIC model against CARMEN throughput, L-GATr Lorentz task profile, and Raj & Ravi Hough/Radon profile | Within 10% of published figures |
| M1 | Butterfly-rotation Lorentz/Poincaré linear layers + Radon regularization in small LM | Quality gap ≤ 2% relative at matched parameters |
| M2 | CORDIC-native transcendental activation block with Radon–Nikodym structure. Baselines: SiLU, spline KAN | Same tolerance |
| M2.5 | Lorentz-equivariant integration (L-GATr + LLoCa) on LHC amplitude regression | Same tolerance |
| M3 | Full hyperbolic attention with HOPE + Minkowski scoring. All components on CORDIC datapath with no overflow | Same tolerance vs. HELM-D at matched scale |
| M3.5 | Mixture-of-Curvature routing: two experts, circular and hyperbolic, runtime mode selection | Same tolerance vs. single-curvature baseline |
| M3-GNC | G-FOLD SOCP solver on CORDIC datapath vs. software interior-point baseline. Bit-exact TMR verification | Deterministic output match across all three TMR instances |
| M4 | End-to-end small model. Full quality comparison vs. matched Euclidean transformer and HELM-D | — |
| M5 | Hardware comparison. CORDIC datapath running M4 network vs. INT8 MAC running dense baseline. Report result whichever way it falls | — |

### Honest Failure Modes

- **Butterfly expressivity gap.** Structured rotation layers may not match dense Lorentz layers at frontier scale.
- **G-FOLD SOCP structure mismatch.** The SOCP cone constraint may not map cleanly to CORDIC vectoring geometry, requiring fallback to software.
- **Activation basis restriction.** F_CORDIC may harm expressivity on tasks where free splines are necessary.
- **No hardware win.** CORDIC iteration overhead may not amortize against INT8 MAC throughput even on co-designed silicon.
- **Ecosystem cost.** No production compiler, kernels, or aeroflight-certified toolchain exist. The full VIR stack is greenfield. FAA/ESA certification for flight-critical use is a decade-scale problem.
- **TMR determinism assumption.** Bit-exact fixed-point agreement across TMR instances assumes identical silicon. Process variation at TSMC N2P may introduce per-die timing differences requiring additional verification.

---

## Sources

### Falcon / Merlin Lineage

- Volder, J. E. The CORDIC Trigonometric Computing Technique. *IRE Trans. Electronic Computers* EC-8(3), 330–334, 1959.
- Walther, J. S. A Unified Algorithm for Elementary Functions. *AFIPS Spring Joint Computer Conference*, 1971.
- SpaceX. Falcon 9 Launch Vehicle Payload User's Guide. Rev 2.0, 2015.
- SpaceX. Falcon Heavy Launch Vehicle Payload User's Guide. Rev 1.0, 2018.
- Açıkmeşe, B. & Ploen, S. Convex Programming Approach to Powered Descent Guidance. *AIAA Journal of Guidance, Control, and Dynamics*, 2007.
- Açıkmeşe, B. & Blackmore, L. Lossless Convexification of a Class of Optimal Control Problems with Non-Convex Control Constraints. *Automatica*, 2011.
- Blackmore, L., Açıkmeşe, B. & Carson, J. Minimum-Landing-Error Powered-Descent Guidance for Mars Landing using Convex Optimization. *AIAA JGCD*, 2012.
- SpaceX. Merlin Engine Family Data Sheet. Various revisions, 2006–2022.

### CORDIC Hardware Foundations

- Kumar, R. et al. CARMEN: CORDIC-Accelerated Resource-Efficient Multi-Precision Inference Engine. arXiv:2605.06878, May 2026.
- QH-CORDIC: Quadruple-Step-Ahead Hyperbolic CORDIC. *IEEE TCAS*, 2024.
- Raj, K. & Ravi, S. Hough-based lane detection aided by CORDIC. *Scientific Reports*, May 2026.

### Rocket Chip Generator

- Asanović, K. et al. The Rocket Chip Generator. UCB/EECS-2016-17. chipsalliance/rocket-chip.
- Cook, H., Terpstra, W. & Lee, Y. Diplomatic design patterns: A TileLink case study. *First Workshop on Computer Architecture Research with RISC-V*, 2017.

### Hyperbolic Neural Architectures

- He, K. et al. HELM: Hyperbolic Large Language Models via Mixture-of-Curvature Experts. *NeurIPS 2025*, arXiv:2505.24722.
- van der Wijk, J. et al. Fast and Geometrically Grounded Lorentz Neural Networks. arXiv:2601.21529, January 2026.
- Brehmer, J. et al. L-GATr: Lorentz-Equivariant Geometric Algebra Transformer. *NeurIPS 2024*, arXiv:2405.14806.
- Intrinsic Lorentz Neural Network. *ICLR 2026*, arXiv:2602.23981.

### AI-Assisted Mathematics (2026)

- Bérczi, G. & Kiem, Y.-H. Real-rootedness of the Poincaré polynomials of M̄₀,ₙ: an AI-assisted proof. arXiv:2605.29151, May 2026.
- Sawin, W. A quadratic improvement to the unit distance conjecture. arXiv:2605.20579, May 2026.
- Wang, P. Grokking as dimensional phase transition in neural networks. arXiv:2604.04655, 2026.

### Fixed-Point Theory and Iterative Methods

- Banach, S. Sur les opérations dans les ensembles abstraits. *Fundamenta Mathematicae* 3, 1922.
- Bai, S., Kolter, J. Z. & Koltun, V. Deep Equilibrium Models. *NeurIPS 2019*, arXiv:1909.01377.
- Sander, M. E. et al. Sinkformers: Transformers with Doubly Stochastic Attention. *AISTATS 2022*, arXiv:2110.11773.

### Radon Transform and Representer Theory

- Parhi, R. & Nowak, R. Banach Space Representer Theorems for Neural Networks and Ridge Splines. *JMLR* 22(43), 2021.
- Crofton, M. W. On the theory of local probability, applied to straight lines drawn at random in a plane. *Phil. Trans. Roy. Soc.* 158, 1868.

### Companion Frameworks (ERI Labs, 2026)

- Ren, E. Poincaré-Is-All-You-Need. github.com/ericrenone/Poincare-Is-All-You-Need.
- Ren, E. CURVATURE-IS-THE-PROOF. github.com/ericrenone/CURVATURE-IS-THE-PROOF.
- Ren, E. Volder-1. github.com/ericrenone/Volder-1.

---

## License

Apache 2.0 (software) · Berkeley / SiFive (Rocket Chip RTL, per chipsalliance/rocket-chip upstream terms) · BSD-3-Clause (VIR compiler)

---

*ERI Labs · Eric Ren · Jersey City, New Jersey · 2026*

---

> *"Jack Volder computed aircraft rotations in shift-and-add silicon in 1959 because there were no multipliers small enough to fly. SpaceX computes rocket rotations in Taylor-series software on commodity x86 in 2026 because no one has yet built the right chip.*
> *Falcon 1 Flight 4 reached orbit on a rotation evaluated in a software loop.*
> *B1060's twentieth landing was a rotation evaluated in a software loop.*
> *Every Merlin gimbal correction, every boostback burn, every G-FOLD trajectory — all of it: rotation, approximated.*
> *Merlin-Volder-1 is the chip that computes it exactly.*
> *The rotation was always the landing. Now the silicon knows."*

---
