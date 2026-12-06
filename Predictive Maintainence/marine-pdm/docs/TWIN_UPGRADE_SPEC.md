# Physics Twin Upgrade Specification

Status: draft version 1.0, written 6 Dec 2026 (IST) at the repo owner's request. Items marked PENDING need the owner's decision before an agent acts on them.
Audience: any coding agent or human contributor who touches `packages/simulator`, `packages/knowledge/src/seed.ts`, the degradation matrix, the RUL labels or the training recorder.
Read this whole file before changing simulator code. If something here conflicts with an older note in `CLAUDE.md`, `MEMORY.md` or `packages/simulator/CLAUDE.md`, this spec wins for upgrade work, and the conflict should be flagged in the pull request.

All paths below are relative to `Predictive Maintainence/marine-pdm/` unless they start with the repo root.

---

## 0. Why this upgrade exists

The current simulator is useful as a UI demonstrator, but it cannot serve as research evidence. An independent audit (6 Dec 2026) found four structural problems.

1. **The engine is a set of algebraic correlations.** `packages/simulator/src/mtu8000-physics.ts` computes each sensor as a mostly linear function of load and rpm tuned to a rated point, then `packages/simulator/src/physics.ts` smooths it with first-order lag filters (`LAG` alphas). Nothing is conserved. Fuel energy, air mass and heat do not have to balance.
2. **Faults are written directly onto sensors.** `packages/simulator/src/faults-mtu8000.ts` ramps a severity linearly to a cap in about 80 s (FAST) to about 20 min (SLOW), and every symptom is `severity x rootMax x weight` (see the PRINCIPLE block at the top of `packages/simulator/src/degradation-matrix.ts`). Symptoms are additive, single-signature and noise-free apart from uniform jitter.
3. **The twin grades itself.** The expected-behaviour baselines in `packages/knowledge/src/seed.ts` are a hand-written mirror of the plant equations (the file says so at the comment "All equations mirror mtu8000-physics.ts exactly"). `packages/simulator/tests/degradation-matrix.test.ts` forces the matrix weights to equal the plant's finite-difference partials. `packages/ui/src/services/rul.ts` inverts that same linear relation to produce "ground-truth" RUL, and `packages/ui/src/services/training-recorder.ts` computes its fault-free references from the plant equations. Healthy residuals are therefore zero plus noise by construction, and any learner that "discovers" the weights is recovering the simulator.
4. **Nothing is reproducible.** Noise comes from unseeded `Math.random()` (`shared/src/utils.ts` `addNoise`, `packages/simulator/src/sensor-failure.ts`, `packages/simulator/src/mtu8000-start-physics.ts`). Time comes from `Date.now()` and `setInterval` (`packages/simulator/src/engine.ts`, `packages/simulator/src/engine-state-machine.ts`). Data exists only when someone clicks through the UI, and it is stored in browser IndexedDB.

The goal of this upgrade is a twin whose symptoms **emerge from conservation laws and physical parameter changes**, whose degradation unfolds over **running hours with randomness**, whose sensors behave like **real alarm-monitoring sensors**, whose expected model is **structurally independent** of the plant, and whose datasets can be **regenerated bit-for-bit from a config file and a seed**.

The output of this twin is, and must always be described as, **physics-based simulated data**. It is never lab data, test-bench data or real engine data, however good the physics becomes.

---

## 1. Integrity rules for agents

These rules are not optional. A pull request that breaks one of them should be rejected.

1. **Label every output "physics-based simulated data".** This applies to dataset files, metadata JSON, the dataset card, UI captions for exported data, chart titles, README text and commit messages. Never write "lab data", "real data", "measured data", "field data" or "calibrated to a real engine" about twin output.
2. **No OEM documents.** Do not read, paste, paraphrase or derive parameters from manufacturer manuals, service documents, commissioning reports, maintenance schedules, alarm lists or vendor tag databases. Every default parameter must come from open published literature (with a DOI recorded in the parameter file) or be a clearly labelled generic engineering estimate.
3. **Do not copy the existing OEM-specific content into new files.** Section 11.3 lists where it lives. Removing it is pending the repo owner's decision, so until then leave it in place, do not spread it, and do not reuse its numbers as defaults for the new plant.
4. **The expected model must never import the plant.** Section 9 defines how this is enforced. Do not "fix" a residual by copying a plant equation into a baseline.
5. **One seeded random source.** No new `Math.random()` anywhere that affects simulated values. No wall-clock time inside the simulation.
6. **Keep tests green, or change them on purpose.** Every existing vitest suite must keep passing unless the pull request deliberately retires or rewrites it, says so in the description, and names the replacement test. The planned retirements are listed in Section 9.6.
7. **Never invent references.** Cite only works whose DOI resolves (Crossref or DataCite). If a method has no verified citation, describe it without one.
8. **SI units inside the model and in exported data.** Kelvin, pascal, kilogram per second, watt, radian per second. Display units (degrees Celsius, bar, rpm, g/kWh) are produced only at the UI adapter boundary.

---

## 2. Paper link

This twin supports a PHM 2027 conference paper (17th International Conference on Prognostics and System Health Management, KIT Karlsruhe, draft due 15 Jan 2027) on retrofittable fault diagnosis of legacy marine diesel engines from existing sensors. In that paper the twin is used **only as clearly labelled simulated evidence**, alongside public real-engine datasets. Its main scientific job is to quantify how much detection results are inflated when the simulator and the expected model share code, and to provide controlled fault and mismatch sweeps. It is not the main evidence and is never presented as measured data. The paper makes no remaining-useful-life claim, so any time-to-threshold label produced here is auxiliary.

---

## 3. Target architecture

### 3.1 Package layout after the upgrade

```
marine-pdm/
├── shared/src/
│   ├── rng.ts                     NEW  seeded PRNG with named substreams
│   ├── units.ts                   NEW  SI <-> display conversions, one place
│   └── utils.ts                   CHANGE addNoise takes an Rng, no Math.random
├── packages/simulator/src/
│   ├── plant/                     NEW  the truth plant (mean-value engine model)
│   │   ├── types.ts               PlantModel interface, TruthState, PlantInputs, PlantParams
│   │   ├── params/generic-20v.json default parameter set with a source field per value
│   │   ├── gas.ts                 gas properties, compressible flow function
│   │   ├── cylinders.ts           air and fuel flow, indicated work, per-cylinder exhaust energy
│   │   ├── turbocharger.ts        compressor and turbine maps, TC shaft dynamics, sequential cut-in
│   │   ├── receivers.ts           intake and exhaust receiver filling and emptying
│   │   ├── cac.ts                 charge-air cooler (effectiveness-NTU, pressure drop)
│   │   ├── shaft.ts               crankshaft dynamics, friction, propeller law, governor
│   │   ├── heat-network.ts        HT, LT, LO, sea-water loops, coolers, thermostats
│   │   ├── lube.ts                LO pump, viscosity, gallery pressure, bearings
│   │   ├── crankcase.ts           blow-by leak path and crankcase vent
│   │   ├── fuel.ts                common-rail pressure, fuel temperature, LHV
│   │   ├── integrator.ts          fixed-step RK4 and quasi-steady mode
│   │   └── mvem-plant.ts          assembles the above into PlantModel
│   ├── health/                    NEW  physical health parameters and degradation processes
│   │   ├── health-params.ts       the HealthVector type and nominal values
│   │   ├── fault-map.ts           fault id -> which health parameters move and how
│   │   ├── processes.ts           gamma, Wiener, fouling-asymptote processes
│   │   └── maintenance.ts         reset and imperfect-repair events
│   ├── operations/                NEW  ambient, sea water, load profiles, hull, weather, fuel
│   ├── sensors/                   NEW  measurement chain (lag, noise, drift, quantisation, logging)
│   ├── legacy/                    MOVED the current correlation plant, frozen, for UI continuity
│   ├── runner.ts                  NEW  headless SimulationRunner with a virtual clock
│   ├── snapshot-adapter.ts        NEW  TruthState + sensors -> EngineSnapshot (display units)
│   └── engine.ts                  CHANGE thin UI wrapper around SimulationRunner
├── packages/expected/             NEW  expected-behaviour models, independent of the plant
├── packages/datagen/              NEW  headless CLI dataset generator
├── configs/                       NEW  scenario, fleet and mismatch configs (YAML)
├── validation/                    NEW  Aalto trend checks and literature sanity checks (scripts + reports)
└── docs/
    ├── TWIN_UPGRADE_SPEC.md       this file
    └── DATASET_CARD.md            NEW  template filled at release
```

Keep the import rules in the root `CLAUDE.md`. New packages need a `src/index.ts` barrel, a Vite alias in `packages/ui/vite.config.ts`, and a `tsconfig.json` extending `tsconfig.base.json`. Add `datasets-out/` to `.gitignore` (the existing `.gitignore` already ignores `build/` and `dist/`, so do not write datasets there).

### 3.2 The PlantModel interface

```ts
// packages/simulator/src/plant/types.ts
export interface PlantInputs {
  speedSetpoint_radps: number;      // governor setpoint, from the operations layer
  loadMode: 'propeller' | 'constantSpeed';
  powerDemand_W?: number;           // used when loadMode = constantSpeed
  ambient: { T_K: number; p_Pa: number; relHumidity: number };
  seaWater_T_K: number;
  fuel: { LHV_Jpkg: number; T_K: number };
  propeller: { hullFoulingFactor: number; weatherFactor: number; torqueRipple_Nm: number };
  clutchEngaged: boolean;
}
export interface PlantModel {
  readonly params: PlantParams;
  init(inputs: PlantInputs, health: HealthVector): TruthState;   // settle to steady state
  step(state: TruthState, inputs: PlantInputs, health: HealthVector, dt_s: number): TruthState;
  outputs(state: TruthState): TruthOutputs;                         // all physical quantities, SI
}
```

`LegacyPlant` (a wrapper around the existing `tickPhysics` and `snapshotFromState`) and `MvemPlant` both implement it. `SimulatorEngine` picks one by config, defaulting to `legacy` until milestone P2 is accepted, then to `mvem`.

### 3.3 Virtual clock and headless runner

`runner.ts` owns simulated time `t_s` (seconds since episode start) and `runningHours_h` (engine running-hour meter). It calls `plant.step` with a fixed internal step, applies the sensor chain at the logging rate, and emits records. It must never call `Date.now()`, `performance.now()` or `setInterval`. `engine.ts` keeps its public API (`subscribe`, `injectMTUFault`, `quickStart` and so on) but drives the runner from `setInterval` in the browser only. `engine-state-machine.ts` takes elapsed time from the runner instead of `Date.now()`. `FaultConfig.startedAt` becomes simulated time.

---

## 4. Workstream 1, mean-value engine model

### 4.1 Design

Replace the algebraic correlations with a mean-value engine model (MVEM). An MVEM averages over the engine cycle, so it resolves seconds-scale dynamics without crank-angle detail. It is the standard modelling level for engine monitoring and control. Method references (all DOI-verified, see Section 14): Hendricks and Sorenson 1990 for the mean-value concept, Eriksson and Nielsen 2014 for engine and turbocharger component models, Moraal and Kolmanovsky 1999 for turbocharger maps, Baldi, Theotokatos and Andersson 2015 for a combined mean-value and zero-dimensional model of a large marine four-stroke diesel, and Theotokatos et al. 2018 for an extended MVEM of a marine engine across operating settings.

Generic engine class. A 20-cylinder V-type (two banks of 10) four-stroke high-speed marine propulsion diesel, about 9 MW at rated speed, common-rail injection, sequential turbocharging with two turbochargers per bank, single-stage charge-air cooling on the LT circuit, and a fixed-pitch propeller as default load. Derive geometry from a design brake mean effective pressure and a mean piston speed chosen within open-literature ranges for high-speed engines. Do not copy any manufacturer datasheet.

State vector (per bank where marked).

| State | Symbol | Unit |
|---|---|---|
| Crankshaft speed | omega_e | rad/s |
| TC shaft speed, 4 rotors | omega_tc,k | rad/s |
| Intake receiver pressure and temperature (per bank) | p_ir, T_ir | Pa, K |
| Exhaust receiver pressure and temperature (per bank) | p_er, T_er | Pa, K |
| HT water, LT water, LO sump temperatures | T_HT, T_LT, T_LO | K |
| Cylinder-wall lumped metal temperature (per bank) | T_w | K |
| Bearing temperatures, 11 main bearings | T_b,j | K |
| Rail pressure | p_rail | Pa |
| Crankcase gauge pressure | p_cc | Pa |
| Governor integrator | x_gov | - |

### 4.2 Equations

All quantities SI. Subscript i is a cylinder, k a turbocharger, j a bearing.

**Air path into the cylinders (speed-density).**

```
m_dot_ac = eta_vol(N, p_ir/p_er) * p_ir * V_d,bank * N / (120 * R_a * T_ir)       per bank
N = omega_e * 60 / (2*pi)                                                          rev/min
```

`eta_vol` is a smooth parametric map (for example a quadratic in N plus a term in the pressure ratio), with nominal values from the open literature for four-stroke turbocharged diesels.

**Fuel and combustion.**

```
m_f,i (per cycle) = u_gov * m_f,max * k_inj,i                     k_inj,i = injector delivery factor (health)
m_dot_f = sum_i m_f,i * N / 120
lambda   = m_dot_ac,total / (AFR_st * m_dot_f)                     smoke limiter clips u_gov so lambda >= lambda_min
Q_dot_f,i = m_f,i * N/120 * LHV * eta_comb,i                        eta_comb,i = combustion efficiency (health)
P_i = sum_i eta_ind(lambda, N) * Q_dot_f,i                          indicated power
```

`eta_ind` is a parametric indicated-efficiency map (peak value and falloff with lambda and speed as parameters).

**Friction and pumping.**

```
FMEP = c0 + c1*N + c2*N^2 + dFMEP_bearing(health) + dFMEP_visc(T_LO)
P_f  = FMEP * V_d,total * N / 120
PMEP = p_er - p_ir                                                  (gas-exchange work, sign kept)
P_b  = P_i - P_f - PMEP * V_d,total * N / 120
```

The FMEP polynomial form is a widely used empirical friction correlation; describe it as such without a citation unless a verified one is added.

**Per-cylinder exhaust energy and temperature.** Energy balance of each cylinder over the cycle.

```
m_dot_ex,i = m_dot_ac,i + m_dot_f,i - m_dot_bb,i
T_ex,i = T_ir + [ Q_dot_f,i * (1 - eta_ind,i - x_wall,i) + x_late,i * Q_dot_f,i ] / (cp_ex * m_dot_ex,i)
x_wall,i = fraction of fuel heat lost to the cylinder wall (parametric in load and T_w)
x_late,i = late-combustion fraction (health, from injector spray quality), which also reduces eta_ind,i
```

The exhaust receiver mixes the cylinder streams of its bank. Static cylinder-to-cylinder scatter comes from per-unit random draws of `eta_vol,i` and `k_inj,i` around 1 (Section 6.3), replacing the hard-coded `MTU8000_CYL_SPREAD` and `BSIDE_TEMP_BIAS` in `shared/src/mtu8000.constants.ts`. Bank asymmetry must emerge from bank-specific turbocharger and receiver parameters.

**Receivers (filling and emptying).** For each intake and exhaust receiver of volume V.

```
dp/dt = (gamma * R / V) * (m_dot_in * T_in - m_dot_out * T) - (gamma - 1)/V * Q_dot_loss
dT/dt = (R * T / (p * V * cv)) * (cp * m_dot_in * T_in - cp * m_dot_out * T - cv * T * (m_dot_in - m_dot_out) - Q_dot_loss)
```

Intake receiver inflow is the charge-air-cooler outlet, outflow the cylinder air flow. Exhaust receiver inflow is the mixed cylinder exhaust, outflow the turbine flow plus any wastegate or flap flow.

**Compressor (per TC).** Corrected quantities with reference conditions T_ref, p_ref.

```
N_corr = omega_tc / sqrt(T_in / T_ref)
phi    = m_dot_c * sqrt(T_in / T_ref) / (p_in / p_ref)                 corrected mass flow
pi_c   = MapPR(N_corr, phi / (1 - d_phi,c))                            generic parametric speed lines, fouling shrinks flow capacity
eta_c  = (eta_c,max - a1*(phi - phi_opt(N_corr))^2 - a2*(N_corr - N_opt)^2) * (1 - d_eta,c)
T_c,out = T_in * (1 + (pi_c^((gamma_a - 1)/gamma_a) - 1) / eta_c)
P_c     = m_dot_c * cp_a * (T_c,out - T_in)
p_in    = p_amb - dp_filter,  dp_filter = K_filter(health) * m_dot_c^2 / rho_amb
```

Use a generic parametric map (for example ellipse-shaped efficiency islands and speed lines that run from a surge line to a choke flow). Store map coefficients in `params/generic-20v.json`. Add a surge-margin output so tests can check the operating line stays inside the map.

**Turbine (per TC).**

```
m_dot_t = A_eff,t(health) * p_er / sqrt(R_e * T_er) * Psi(pi_t)       compressible nozzle flow, Psi the standard flow function
P_t     = m_dot_t * cp_e * T_er * eta_t(health) * (1 - pi_t^(-(gamma_e - 1)/gamma_e))
T_t,out = T_er * (1 - eta_t * (1 - pi_t^(-(gamma_e - 1)/gamma_e)))
pi_t    = p_er / p_t,out,  p_t,out = p_amb + K_exh(health) * m_dot_t^2 / rho_ex      exhaust back pressure
```

**Turbocharger shaft.**

```
J_tc * omega_tc * d(omega_tc)/dt = eta_mech,tc * P_t - P_c
```

Sequential turbocharging: rotors A1 and B1 are always on; A2 and B2 are cut in by air and exhaust flaps above a generic, parameterised cut-in condition with hysteresis. A cut-out rotor coasts down with a bearing-drag term. Do not reuse the cut-in thresholds in the current code (Section 11.3).

**Charge-air cooler (effectiveness-NTU).**

```
C_a = m_dot_c * cp_a,  C_w = m_dot_LT,cac * cp_w,  C_min = min, C_max = max, Cr = C_min / C_max
1/UA = 1/(h_a A_a) + R_f,cac,air(health)/A_a + R_f,cac,water(health)/A_w + 1/(h_w A_w)
h_a A_a = (h_a A_a)_ref * (m_dot_c / m_dot_c,ref)^0.8
NTU = UA / C_min
eps = (1 - exp(-NTU (1 - Cr))) / (1 - Cr exp(-NTU (1 - Cr)))           counterflow; use NTU/(1+NTU) when Cr = 1
T_ca,out = T_c,out - eps * C_min/C_a * (T_c,out - T_LT,in)
dp_cac  = K_cac(health) * m_dot_c^2 / rho
```

The `^0.8` exponent is the usual turbulent convection scaling; keep it as a parameter.

**Shaft, propeller law and governor.**

```
J_e * omega_e * d(omega_e)/dt = P_b - P_load
P_load = k_prop * (1 + f_hull) * (1 + f_weather) * N^3 + ripple            loadMode = propeller
P_load = powerDemand_W                                                     loadMode = constantSpeed
k_prop chosen so that the clean-hull propeller curve passes through a design point given in the config
u_gov  = clamp(Kp * e + x_gov, 0, 1),  dx_gov/dt = Ki * e,  e = (omega_set - omega_e)/omega_rated   anti-windup
```

Engine load in the snapshot becomes an output, `load = P_b / P_rated`, not an input. With a fixed-pitch propeller, load and speed are linked through the propeller law, which is physically correct. `constantSpeed` mode is kept for generator-type experiments.

**Heat network (effectiveness-NTU throughout).** A central cooling layout: sea water cools the LT loop in a central cooler; the LT loop cools the charge-air cooler, the LO cooler and the HT cooler; the HT loop cools the cylinder jackets.

```
Q_dot_jw   = x_jw(load) * Q_dot_f + share_jw * P_f                           heat into HT water
Q_dot_lo   = share_lo * P_f + x_pist(load) * Q_dot_f + Q_dot_bb,hot           heat into LO
Q_dot_htc  = (1 - u_HT) * eps_htc * C_min,htc * (T_HT - T_LT)                 HT cooler, R_f,htc(health) in UA
Q_dot_loc  = (1 - u_LO) * eps_loc * C_min,loc * (T_LO - T_LT)                 LO cooler, R_f,loc(health) in UA
Q_dot_cac  = eps_cac * C_min,cac * (T_c,out - T_LT)                            from the CAC block above
Q_dot_cc   = (1 - u_LT) * eps_cc * C_min,cc * (T_LT - T_SW)                    central cooler, sea-water side
C_HT dT_HT/dt = Q_dot_jw - Q_dot_htc - Q_dot_loss,HT
C_LO dT_LO/dt = Q_dot_lo - Q_dot_loc
C_LT dT_LT/dt = Q_dot_htc + Q_dot_loc + Q_dot_cac - Q_dot_cc
u_X = clamp((T_set,X + band_X/2 - T_X) / band_X, 0, 1)                         thermostatic bypass fraction (wax element)
```

The thermostats matter for realism. They hold loop temperatures near their set points, so a fouling cooler is masked until its bypass closes fully, after which temperatures rise. The current fixed `LT_COOLANT = 36` constant inside `tickPhysics` goes away; LT temperature becomes a state that responds to sea-water temperature once the LT thermostat saturates.

**Lube oil pressure.**

```
mu(T_LO) = viscosity law with parameters a, b, c (Vogel-type form mu = a * exp(b / (T - c)))
Q_pump   = D_pump * N_pump * eta_vol,pump(health, p)                      engine-driven positive-displacement pump
p_gal    = min(p_relief, Q_pump * R_eq(mu) - dp_filter(health, mu))
R_eq     = network of filter, gallery and bearing paths; bearing flow ~ c_j^3 / mu per bearing (c_j = clearance, health)
```

**Bearings.**

```
C_b dT_b,j/dt = P_visc,j + P_mix,j - (UA_b + m_dot_lo,j cp_lo) * (T_b,j - T_LO,in)
P_visc,j ~ mu * (omega_e r)^2 * (2 pi r L) / c_j                             hydrodynamic shear (Petroff-type)
S_j      = (r / c_j)^2 * mu * (N/60) / P_load,j                              Sommerfeld number
h_min/c  = S_j / (S_j + S_0)                                                 generic monotone film-thickness map
Lambda_j = h_min / sigma_rough
P_mix,j  = f_asp(Lambda_j; wear_j) * W_j * omega_e r                         asperity friction grows as Lambda falls
```

**Blow-by and crankcase.**

```
m_dot_bb,i = Cd * A_bb,i(health) * sqrt(2 * rho_cyl * dp_cyl,mean)
p_cc - p_amb = R_vent * (sum_i m_dot_bb,i) ^ n_vent - p_vent,suction
```

Blow-by removes trapped mass (slightly lower indicated power), adds hot gas heat to the LO, and raises crankcase pressure.

**Fuel system.**

```
C_rail dp_rail/dt = Q_HPpump(u_rail) - Q_inj - Q_leak(health)               rail pressure controller holds setpoint
SFOC [g/kWh] = m_dot_f * 3.6e9 / P_b                                         derived output only
```

### 4.3 Numerics

Two modes, both deterministic.

- **Dynamic mode.** Fixed-step RK4 at `dt_internal` between 2 ms and 10 ms (receivers are the stiff part). Use for transients and manoeuvring.
- **Quasi-steady mode.** Receivers and TC speeds are solved algebraically each step (Newton on the mass and power balances), thermal states are integrated at `dt = 0.1 s` to 1 s. Use for long runs.

Performance targets on one laptop core: dynamic mode at least 20 times faster than real time, quasi-steady mode at least 500 times faster than real time.

### 4.4 Files

- Add everything under `packages/simulator/src/plant/`.
- Move `mtu8000-physics.ts`, `physics.ts` and `mtu8000-start-physics.ts` into `packages/simulator/src/legacy/` unchanged, and wrap them in `LegacyPlant`. Update `packages/simulator/src/index.ts` exports so existing imports keep working.
- Add `snapshot-adapter.ts` so the MVEM fills the existing `EngineSnapshot` and `MTU8000Snapshot` fields in display units. The 52-tag map in `packages/ingestion/src/tag-map.ts` and the feature and decision packages must not need changes for P1.
- The start sequence (`start-sequence.ts`, `interlocks.ts`, `engine-state-machine.ts`) keeps working with both plants. In MVEM mode, cranking is a starter torque term on the shaft equation.

### 4.5 Acceptance tests (`packages/simulator/tests/mvem/`)

| Test | Pass condition |
|---|---|
| Energy balance closure | At 8 steady points from 25 % to 100 % load: fuel energy = brake power + exhaust enthalpy above ambient + HT + LT + LO heat + radiation term, within 2 % |
| Mass balance closure | Air in + fuel in = exhaust out + blow-by, within 0.5 % at steady state |
| Monotonic trends | Boost pressure, exhaust temperature before turbine, fuel flow and TC speed increase monotonically with load along the propeller curve |
| SFOC shape | SFOC versus load is bowl-shaped with its minimum between 60 % and 90 % load |
| Lambda range | Steady-state lambda stays above lambda_min at all loads, and is higher at part load than near rated |
| Compressor in map | Surge margin positive along the steady operating line with and without sequential cut-in |
| Load step | A 10 % propeller-demand step settles engine speed within the governor band, shows a TC speed lag, and produces a transient lambda dip clipped by the smoke limiter |
| Thermostat masking | Raising sea-water temperature from 5 °C to 25 °C changes HT outlet by less than 1 K while the HT thermostat is unsaturated |
| Steady state independent of step | Steady outputs in dynamic and quasi-steady modes agree within 0.5 % |
| Determinism | Same config and seed give identical outputs on two runs |
| Legacy untouched | All existing suites in `packages/simulator/tests/` still pass against `LegacyPlant` |

Steady-state targets are plausibility bands from open literature and physics, not single numbers copied from any engine. Do not reuse the rated-point targets currently pinned in `packages/simulator/tests/physics.test.ts` for the new plant (their provenance is under review, Section 11.3).

---

## 5. Workstream 2, faults as physical parameter changes

### 5.1 Design

Faults no longer touch sensor values. Each fault moves one or more **health parameters** in a `HealthVector`. The plant reads the health vector; symptoms emerge through the equations in Section 4, interact with each other, and change with load and ambient. The `severity x rootMax x weight` injection in `tickFaultsMTU8000` is retired for the MVEM plant.

```ts
// packages/simulator/src/health/health-params.ts
export interface HealthVector {
  k_inj: number[];          // 20, fuel delivery factor, nominal 1
  eta_comb: number[];       // 20, combustion efficiency multiplier, nominal 1
  x_late: number[];         // 20, late-combustion fraction, nominal 0
  sprayJitter: number[];    // 20, std of cycle-to-cycle eta_comb noise, nominal 0
  A_bb: number[];           // 20, blow-by leak area, m^2, nominal small > 0
  d_eta_c: number[];        // 4, compressor efficiency loss fraction
  d_phi_c: number[];        // 4, compressor flow-capacity loss fraction
  d_eta_t: number[];        // 4, turbine efficiency loss fraction
  d_A_t: number[];          // 4, turbine nozzle effective-area change fraction
  K_filter: number[];       // 2 air filters (per bank), loss coefficient
  R_f: { cacAir: number; cacWater: number; htc: number; loc: number; cc: number };  // m^2 K / W
  K_cac: number;            // CAC air-side pressure-loss coefficient
  lo: { pumpVolEff: number; filterK: number; reliefLeak: number };
  bearing: { clearance: number[]; wear: number[] };   // 11 each
  cwPumpHeadFactor: { HT: number; LT: number };       // cooling-water pump health
  railLeak: number;
  K_exh: number;            // exhaust system back-pressure coefficient
}
```

### 5.2 Fault-to-parameter mapping

The existing ids F01 to F09 are kept so the UI, the pattern library (`packages/knowledge/src/patterns-mtu8000-data.ts`) and the matcher (`packages/decision/src/patterns-mtu8000.ts`) keep working. F10 to F13 are new and correspond to the fault classes in the public Aalto dataset (Section 11.1), so they can be trend-checked.

| Id | Fault | Health parameters moved | Physical mechanism | Symptoms expected to emerge (not injected) |
|---|---|---|---|---|
| F01 | Single-cylinder injector fault | `k_inj[i]` down (nozzle clogging) and/or `x_late[i]` up, `eta_comb[i]` down (poor atomisation, dribbling) | Less fuel or late burn in one cylinder | Clogging lowers that cylinder's exhaust temperature while the governor raises fuel to the others; late burn raises it. Cylinder imbalance up, SFOC up, small mean-exhaust change |
| F02 | Multi-cylinder injector fault, bank A | As F01 on several bank-A cylinders | Shared fuel quality or rail issue on one bank | Bank A exhaust shift, bank-to-bank difference, TC A speed change, SFOC up |
| F09 | Multi-cylinder injector fault, bank B | As F02 on bank B | Same | Mirror of F02 |
| F03 | LO pressure loss | `lo.pumpVolEff` down, `lo.filterK` up, `lo.reliefLeak` up (configurable mix) | Pump wear, filter clogging, relief-valve leak | Gallery and last-bearing pressure down, filter dP up if filter-driven, bearing temperatures up through thinner films, LO temperature slightly up |
| F04 | Bearing wear or over-temperature | `bearing.clearance[j]` up, `bearing.wear[j]` up | Wear opens clearance and roughens surfaces, film ratio falls, asperity friction rises | Local bearing temperature up (strongly nonlinear near film breakdown), small gallery pressure drop, small FMEP rise |
| F05 | HT cooler fouling | `R_f.htc` up | Fouling resistance lowers UA | Nothing visible while the HT thermostat has margin; then HT and LO temperatures rise, exhaust and SFOC rise slightly |
| F06 | Turbocharger fouling | `d_eta_c[k]` up, `d_phi_c[k]` up, optionally `d_eta_t[k]`, `d_A_t[k]` | Compressor deposits lower efficiency and flow capacity | That TC slows, boost pressure down, lambda down, exhaust temperatures up, SFOC up, compressor outlet temperature up |
| F07 | Erratic injector spray | `sprayJitter[i]` up, `x_late[i]` up; liner wear raises the growth rate of `A_bb[i]` (Section 6.4) | Unstable spray and wall wetting | Noisy, oscillating exhaust temperature on that cylinder, a slow crankcase pressure trend rather than an alarm |
| F08 | Piston blow-by | `A_bb[i]` up on one or more cylinders | Ring and liner leakage | Crankcase pressure up, LO temperature up, small power and SFOC penalty |
| F10 | Air filter clogging (new) | `K_filter[bank]` up | Inlet pressure loss | Filter dP up, compressor inlet pressure down, boost pressure slightly down, small exhaust temperature rise |
| F11 | Charge-air cooler fouling (new) | `R_f.cacAir` and/or `R_f.cacWater` up, `K_cac` up | Lower CAC effectiveness and extra air-side loss | Charge-air temperature after cooler up clearly, exhaust temperatures up, boost roughly unchanged or slightly up |
| F12 | Turbine degradation (new) | `d_eta_t[k]` up, `d_A_t[k]` changed | Nozzle or blade deposits, erosion | Boost pressure down, turbine inlet and outlet temperatures up, TC speed down |
| F13 | Cooling-water pump degradation (new) | `cwPumpHeadFactor` down | Cavitation or wear reduces flow | Lower coolant flow, cooler effectiveness drops, LO and coolant temperatures rise at high load |

Rules.

- Each fault definition in `FAULT_DEFINITIONS` gains a `healthTargets` field (which parameters, direction, physical range at 100 % severity, units). The existing `FAULT_MAX_EFFECTS` table stays for `LegacyPlant` only.
- `severity` (0 to 1) remains the user-facing control in the UI. For MVEM it maps to health parameters through `fault-map.ts`, never to sensor offsets.
- Combining faults is natural: several faults may move the same parameter; combine per parameter by a declared rule (product of efficiency multipliers, sum of resistances, max of leak areas), documented in `fault-map.ts`.
- The ECS-style alarm preview and impact preview (`getECSAlarmPreview`, `getParameterImpactPreview` in `faults-mtu8000.ts`) cannot be computed from a linear weight any more. For MVEM they are computed by running the plant to steady state with and without the fault at the current operating point (a cached "what-if" solve).

### 5.3 Files

- Add `packages/simulator/src/health/health-params.ts`, `fault-map.ts`.
- Change `packages/simulator/src/faults-mtu8000.ts`: add `healthTargets`, add F10 to F13 definitions; keep the legacy tick path for `LegacyPlant`.
- Change `packages/knowledge/src/patterns-mtu8000-data.ts` and `packages/decision/src/patterns-mtu8000.ts` only to add F10 to F13 patterns if the UI should show them (optional in P2).
- Update `/help` and `/about` as the root `CLAUDE.md` describes for new faults.

### 5.4 Acceptance tests (`packages/simulator/tests/mvem/faults.test.ts`)

| Test | Pass condition |
|---|---|
| No sensor injection | Static check that no MVEM code path adds a fault-dependent offset to an output (grep test on `plant/` and `health/` for `FAULT_MAX_EFFECTS` and `rootMax`) |
| Direction table | For each fault at 50 % severity and 85 % load, the sign of the steady-state change of each listed symptom matches the table above |
| Load dependence | For F06, F11 and F12 the magnitude of the exhaust temperature change differs by at least 20 % between 40 % and 85 % load (symptoms are not load-invariant) |
| Nonlinearity | For F04 the bearing temperature rise from 0.5 to 1.0 severity is larger than from 0 to 0.5 |
| Thermostat masking | F05 below a severity threshold changes HT outlet by less than 1 K; above it the rise is clear |
| Interaction | F06 plus F11 together give a charge-air temperature and exhaust change that is not equal to the sum of the single-fault changes (difference above 5 %) |
| Healthy invariance | All health parameters nominal gives the healthy steady state exactly |

---

## 6. Workstream 3, degradation over running hours

### 6.1 Two clocks

- **Slow clock** (running hours). Health parameters evolve with step `dt_slow` (default 1 h of running time) driven by the operations profile. Load and temperature history change the rates.
- **Fast clock** (seconds). Within an episode of minutes to hours, the health vector is frozen (quasi-static), and the plant and sensors run at seconds resolution.

Datasets are produced either as **snapshot episodes** (for example 10 minutes at 1 Hz every 24 running hours) or as **continuous logs** at the IPMS logging rate in quasi-steady mode. The 80 s to 20 min ramps in `FAULT_GROWTH_RATES` remain for the interactive UI only, labelled "accelerated demo".

### 6.2 Stochastic processes

Use these process types (method references, DOI-verified: van Noortwijk 2009 for gamma processes in maintenance; Zhang et al. 2018 for Wiener-process degradation).

- **Gamma process** for monotone wear (bearing wear, blow-by area growth, injector nozzle wear, pump wear).
  ```
  X(t + dt) - X(t) ~ Gamma(shape = alpha(t + dt) - alpha(t), scale = beta)
  alpha(t) = c * t^b                    b = 1 stationary, b > 1 accelerating
  rate multiplier m(load, T) applied to the shape increment, so heavy running wears faster
  ```
- **Wiener process with drift** for quantities that can fluctuate and partly recover (compressor fouling between washes, filter dP with load-driven variation).
  ```
  X(t + dt) = X(t) + mu * m(load) * dt + sigma * sqrt(dt) * Z,   Z ~ N(0,1),  then clipped to its physical range
  ```
- **Asymptotic fouling** for heat exchangers. Mean `R_f(t) = R_f,inf * (1 - exp(-t / tau))`, with multiplicative gamma or lognormal noise on the increments. This is the classic asymptotic fouling form; describe it without a citation unless a verified one is added.
- **Sudden events** (optional) as a Poisson process with a low rate, for example an injector sticking, producing a step change in a health parameter.

### 6.3 Engine-to-engine scatter

Each simulated engine unit draws its own parameters from the seeded RNG substream `unit/<unitId>`.

- Static manufacturing scatter: `eta_vol,i`, `k_inj,i`, bearing clearances, cooler UA, compressor map shift, each lognormal or truncated normal around nominal with configurable spread (default 1 % to 3 %).
- Degradation-rate scatter: `c`, `b`, `beta`, `mu`, `sigma`, `R_f,inf`, `tau` per unit, lognormal with configurable coefficient of variation.
- Initial health: units may start part-worn (random age offset).

### 6.4 Interactions and overlap

Several processes run at the same time on every unit. Couple rates, not symptoms.

- Higher exhaust temperature (from F06 or F11) raises the turbine fouling rate.
- Blow-by raises LO contamination, which raises the LO filter clogging rate (F03 filter component).
- Lower LO pressure or higher LO temperature raises the bearing wear rate (an Archard-type rate proportional to asperity friction power, `dwear/dt = k_w * P_mix`).
- Erratic spray (F07) raises the blow-by area growth rate (replacing the fixed coupling constant `F07_blowby_coupling` used by the legacy plant).

### 6.5 Maintenance resets

`maintenance.ts` applies events from a schedule (by running hours) or from condition triggers (for example filter dP above a limit).

| Event | Effect |
|---|---|
| Compressor water wash | Restores a random fraction r ~ U(0.6, 0.9) of the compressor efficiency loss (imperfect repair) |
| Turbine wash or overhaul | Partial or full reset of turbine health |
| Air filter change | Full reset of `K_filter` |
| Cooler cleaning | Resets `R_f` to a small residual |
| Injector replacement | Resets that cylinder's injector parameters to new-part scatter |
| Bearing replacement | Resets clearance and wear to new-part scatter |
| Dry dock | Resets hull fouling (`operations/hull.ts`, Section 7.1) |

All maintenance intervals are configurable generic values. Do not use the maintenance task numbers or intervals referenced in the current code (Section 11.3).

### 6.6 Files and tests

Files: `packages/simulator/src/health/processes.ts`, `maintenance.ts`, plus fleet and life configs under `configs/`.

| Test | Pass condition |
|---|---|
| Gamma monotone | Gamma-process paths never decrease between maintenance events |
| Moments | Over 2,000 seeded paths, the sample mean and variance at t match the analytic gamma-process values within 3 % |
| Unit scatter | Two units with different `unitId` but the same seed have different parameters; the same `unitId` and seed reproduce exactly |
| Maintenance | A water wash reduces compressor efficiency loss by a fraction inside (0.6, 0.9) |
| Coupling | With all else equal, a unit with an induced F06 shows a higher turbine fouling increment than a healthy unit |
| Time scale | Default config produces alarm-level degradation only after hundreds to thousands of running hours |

---

## 7. Workstream 4, operations

### 7.1 Design (`packages/simulator/src/operations/`)

| Module | Model |
|---|---|
| `ambient.ts` | Air temperature, pressure and humidity as seasonal sinusoid plus diurnal sinusoid plus an Ornstein-Uhlenbeck (OU) disturbance; configurable climate presets (tropical, temperate, cold) |
| `seawater.ts` | Sea-water temperature, seasonal and route-dependent, slow OU disturbance; range covers cold to tropical water |
| `load-profile.ts` | Markov chain over operating modes HARBOUR (idle or declutched), MANOEUVRING (frequent speed steps, short dwell), TRANSIT (steady speed setpoint with small corrections), with configurable dwell-time distributions and transition matrix; generates the governor speed setpoint |
| `hull.ts` | Hull fouling factor `f_hull` growing with days since dry dock (configurable growth rate per year), reset at dry dock. Data-driven modelling of fouling-induced speed loss (Coraddu et al. 2019, DOI-verified) motivates including it |
| `weather.ts` | Sea state as a slow Markov process; added resistance `f_weather` and a torque ripple at the wave-encounter period scaled by sea state |
| `fuel.ts` | Fuel lower heating value drawn per bunkering event (truncated normal around a distillate value), fuel temperature with slow drift; bunkering events at configurable intervals |

The legacy `NORMAL`, `STRESS` and `FAULT` sim modes in `engine.ts` map to presets of these modules.

### 7.2 Tests

| Test | Pass condition |
|---|---|
| Profile statistics | Over a long seeded run, time fractions per mode match the stationary distribution of the configured Markov chain within 2 % |
| Ambient effect | At the same speed setpoint, hotter intake air gives lower air mass flow, lower lambda and higher exhaust temperature |
| Hull effect | Higher `f_hull` at the same speed setpoint gives higher brake power and fuel flow |
| Fuel effect | Lower LHV at the same power gives higher fuel mass flow and SFOC, and unchanged brake power |
| Variety | Two different seeds produce different operating histories; the same seed reproduces exactly |

---

## 8. Workstream 5, sensor models

### 8.1 Measurement chain

Every channel passes through the same ordered chain in `packages/simulator/src/sensors/`.

```
x_true (TruthOutputs, SI)
 -> sensor dynamics       first-order lag tau_s (thermocouples and RTDs seconds to tens of seconds; pressure transducers fast)
 -> unit bias b_unit      drawn once per engine unit and channel
 -> drift d(t)            random walk with small step, re-zeroed at recalibration events
 -> noise n(t)            white component plus AR(1) / OU correlated component
 -> quantisation          step q per channel (ADC and display resolution)
 -> failure modes         the existing five, from sensor-failure.ts (DROPOUT, DRIFT, SPIKE, INTERMITTENT, FREEZE)
 -> IPMS logging          sample-and-hold at logging period, optional dead-band (log only when |change| > db), timestamp jitter
 -> dropout gaps          two-state (good/bad) burst model for communication losses
 -> y_logged (with NaN for missing samples)
```

Per-channel parameters live in `packages/simulator/src/sensors/sensor-specs.json` with the channel id from `packages/ingestion/src/tag-map.ts`, the physical quantity, `tau_s`, noise sigmas, AR coefficient, quantisation step, logging period, dead-band and drift rate. These are generic sensor-class values, documented as engineering estimates.

The current `LAG` alphas and `NOISE` amplitudes in `physics.ts` belong to the legacy plant only. In MVEM mode, physical inertia comes from the plant states and sensor inertia from `tau_s`, so the two are no longer conflated.

### 8.2 Seeded randomness

- Add `shared/src/rng.ts`: a small, fast, well-tested PRNG (for example PCG32 or xoshiro128**) with `nextFloat()`, `normal()`, `gamma(shape, scale)`, `lognormal()`, and `substream(name)` which derives an independent stream from the master seed and a string by hashing. Adding a new consumer must not shift the numbers any existing consumer gets.
- Substream names: `unit/<id>`, `ops/ambient`, `ops/load`, `health/<process>/<unit>`, `sensor/<channel>/<unit>`, `failure/<channel>`, `maintenance/<unit>`.
- Change `addNoise` in `shared/src/utils.ts` to take an `Rng` (keep a deprecated overload for the legacy UI path that calls a module-level seeded default, not `Math.random`).
- Remove `Math.random()` from `packages/simulator/src/sensor-failure.ts` and `packages/simulator/src/mtu8000-start-physics.ts`. The remaining calls in `packages/ui/` (`AlertHistoryContext.tsx`, `AIDecisionPanel.tsx`, `useAssistantChat.ts`, `knowledge-store.ts`) create UI ids and do not affect simulated values; they may stay, but add a comment saying so.

### 8.3 Tests

| Test | Pass condition |
|---|---|
| No Math.random in simulation | A test scans `packages/simulator/src/` and `shared/src/` and fails on `Math.random` |
| Substream stability | Adding a dummy substream consumer leaves an existing channel's output unchanged |
| Lag | A step in the true value reaches 63 % in `tau_s` within 5 % |
| Noise autocorrelation | Lag-1 autocorrelation of the correlated component matches the configured AR coefficient within 0.05 over a long run |
| Quantisation | Logged values lie on the quantisation grid |
| Dead-band | With dead-band db, consecutive logged values differ by more than db or are separated by the max-hold period |
| Failure modes kept | All five legacy failure modes still produce their documented behaviour (port existing expectations) |

---

## 9. Workstream 6, breaking self-scoring

### 9.1 Principle

The truth plant and the expected model must be **structurally different code**, built from **different information**. The expected model may only see what a real operator would see: logged sensor data from healthy operation and operating-condition inputs. It never sees plant equations, plant parameters or health vectors.

### 9.2 Expected models (`packages/expected/`)

Two independent families, both trained on healthy data only.

1. **Data-driven healthy model.** For each monitored channel, a regression from operating conditions (speed, load or fuel index, intake air temperature and pressure, sea-water temperature, and lagged values where justified) to the expected value. Start with ridge regression on a polynomial or spline basis; allow gradient-boosted trees or a small neural network in the research pipeline. Training data comes from the exported files of a **training fleet** (unit ids and seeds disjoint from the test fleet), healthy periods only.
2. **Reduced physics model.** A deliberately simpler model of different form: quasi-steady, no receiver dynamics, constant compressor and turbine efficiencies, a lumped single-node cooling model and linearised heat rejection. Its few parameters are fitted to the training fleet's healthy data by least squares. It must not import or copy any function from `packages/simulator/`.

Residual `r = y_logged - y_expected`, then normalised by the healthy residual spread per operating regime. Detection and isolation logic (existing `packages/features` and `packages/decision`, or the research pipeline) consumes residuals only.

### 9.3 Enforcement

- `packages/expected/package.json` must not depend on `@marine-pdm/simulator`. A test (`packages/expected/tests/no-plant-imports.test.ts`) scans all sources under `packages/expected/` and `packages/knowledge/src/` for imports of `@marine-pdm/simulator`, paths containing `/plant/` or `/health/`, and fails if any exist.
- The expected models train on files written by `packages/datagen` (the file boundary), not on in-memory plant objects.
- Baseline curves for the live UI (`packages/knowledge/src/seed.ts`) become generated artefacts. `pnpm gen:baselines` fits the data-driven expected model on a training-fleet dataset and writes `packages/knowledge/src/baselines/generic-20v-healthy.json` (coefficients plus mathjs expression strings if the existing `BaselineStore` needs them). Hand-written mirrored equations are removed from `seed.ts` once the MVEM is the default plant. The `SensorDefinition` list in `seed.ts` stays.
- `packages/ui/src/services/training-recorder.ts` stops computing fault-free references from plant equations. It records logged sensor values and ground-truth labels; residuals are computed downstream by an expected model.

### 9.4 Mismatch levels

The plant gets configurable mismatch relative to whatever the expected model learned. Levels are set in `configs/mismatch/*.yaml`.

| Level | Plant parameter scatter | Model-form mismatch | Unmodelled effects | Use |
|---|---|---|---|---|
| L0 leaky | None; expected model = plant equations at nominal parameters | None | None | Reference arm only, to quantify inflation. Never reported as a result on its own |
| L1 | 1 % to 2 % per unit | Expected model = data-driven or reduced physics | None | Optimistic |
| L2 | 3 % to 5 % | As L1, plus training fleet in one climate preset and test fleet in another | Humidity, fuel LHV variation | Realistic |
| L3 | 5 % to 10 % | As L2, plus sensor biases and drift unknown to the model | Hull fouling and weather not provided as inputs | Pessimistic |

The L0 arm is the only place where plant code may be reused as an "expected model", it lives in `packages/expected/src/leaky-reference.ts` behind an explicit flag, and every output from it is tagged `leaky_reference: true`.

### 9.5 Reporting

`packages/datagen` plus a small evaluation script (`validation/eval-mismatch.ts` or a Python notebook under `validation/`) reports, per mismatch level and per fault: detection AUROC, true-positive rate at a fixed false-alarm rate per 1,000 running hours, mean detection delay in running hours after onset, isolation macro-F1, and the inflation `metric(L0) - metric(Lk)`. Results tables are written to `validation/reports/` with the config hash.

### 9.6 Tests and planned retirements

Tests.

| Test | Pass condition |
|---|---|
| No plant imports | As in 9.3 |
| Healthy residuals not trivially zero | At L1 or above, healthy residual standard deviation on test-fleet units exceeds the pure sensor-noise standard deviation by a margin (structural mismatch is present) |
| Inflation is measurable | On a reference config, AUROC at L0 is at least as high as at L2, and the report contains both |
| Fleet disjointness | Training and test fleets share no unit id and no unit substream seed |

Planned retirements (these are deliberate, per integrity rule 6).

1. `packages/simulator/tests/degradation-matrix.test.ts`, describe block "Degradation matrix ↔ physics — finite-difference (modeled weights == physics partials)" and the magnitude checks that pin `predictEffect` to the plant. In P0 this suite moves to `packages/simulator/tests/legacy/` and is scoped to `LegacyPlant` only. When MVEM becomes the default (end of P2) it is deleted, and `degradation-matrix.ts` becomes a **measured** sensitivity table generated from the plant by `pnpm gen:sensitivity` for the BI page and `/about` only. Nothing in `packages/expected/`, `packages/knowledge/` or the RUL code may read it.
2. `packages/ui/src/services/rul.ts` analytic RUL (inverting the linear matrix) is replaced by a **ground-truth time-to-threshold label** computed by the generator from the latent health trajectory it simulated. It is exported as an auxiliary label named `time_to_threshold_h` with a note that it is a simulation label, not an RUL estimate. `rul.test.ts` and `rul-quality.test.ts` are rewritten accordingly.
3. Root `CLAUDE.md` and `packages/simulator/CLAUDE.md` notes that say "do not change the physics because it desyncs the seed.ts mirror" stop applying once MVEM is the default. Update those notes in the same pull request that removes the mirror.

---

## 10. Workstream 7, reproducibility and release

### 10.1 Headless CLI generator (`packages/datagen/`)

```
pnpm datagen --config configs/scenarios/fleet-baseline.yaml --seed 20261206 --out datasets-out/fleet-baseline-v1 [--format csv|parquet|both] [--plant mvem]
```

- Runs in Node (via `tsx`), no browser, no UI imports.
- Config (YAML or JSON) declares: plant parameter file, fleet (number of units, training or test role, scatter), life length in running hours, maintenance policy, operations presets, fault scenarios (fault id, onset in running hours or "natural" from processes, severity path), sensor-spec file, mismatch level, episode sampling (snapshot or continuous, rates), output format.
- The config is validated against a JSON Schema in `packages/datagen/schema/config.schema.json`.

### 10.2 Outputs

```
datasets-out/<name>/
  data/unit-<id>.csv | .parquet        one file per unit (or partitioned by unit)
  labels/unit-<id>.csv                 per-row labels
  metadata.json
  config.resolved.yaml
  DATASET_CARD.md                      filled from docs/DATASET_CARD.md
  CHECKSUMS.sha256
```

Columns in SI with the unit in the name, for example `T_exh_cyl_A01_K`, `p_charge_air_Pa`, `omega_tc_A1_radps`, `p_lo_gallery_Pa`, plus `t_s`, `running_hours_h`, `unit_id`, `episode_id`, `op_mode`.

Labels per row: `fault_ids` (active faults), `health_*` latent values (optional, flagged as privileged information not to be used as model input), `severity_<fault>`, `maintenance_event`, `sensor_failure_<channel>`, `time_to_threshold_h` (auxiliary).

`metadata.json` must contain at least:

```json
{
  "data_kind": "physics-based simulated data",
  "generator": { "name": "marine-pdm datagen", "version": "<package version>", "git_commit": "<sha>" },
  "config_sha256": "<hash of config.resolved.yaml>",
  "seed": 20261206,
  "plant": { "model": "mvem", "param_file": "generic-20v.json", "param_file_sha256": "<hash>" },
  "mismatch_level": "L2",
  "units_system": "SI",
  "channels": [{ "name": "T_exh_cyl_A01_K", "quantity": "temperature", "unit": "K", "sensor_spec": { } }],
  "faults": [{ "id": "F06", "description": "turbocharger fouling", "health_parameters": ["d_eta_c", "d_phi_c"] }],
  "time": { "t_s": "simulated seconds since episode start", "running_hours_h": "engine running hours" },
  "created_utc": "<ISO 8601>",
  "license_data": "<pending owner decision>",
  "citation": "<filled at release>"
}
```

### 10.3 Determinism

- Same config, seed and generator version produce byte-identical data files on the same Node major version. Pin Node in `package.json` `engines` and in an `.nvmrc`.
- Floating-point functions can differ slightly across JavaScript engines, so CI checks byte identity on the pinned Node version, and a tolerance check (relative 1e-9) across versions.
- `created_utc` and other non-deterministic metadata are excluded from `CHECKSUMS.sha256`.

### 10.4 Release

- Add `docs/DATASET_CARD.md` (template): motivation, data kind (physics-based simulated data), engine class, generation process, channels and units, faults and labels, mismatch levels, intended uses, out-of-scope uses (not to be presented as measured data), known limitations, licence, citation, contact.
- Suggested licences, **pending the repo owner's decision**: MIT for code, CC BY 4.0 for generated datasets. Do not add a `LICENSE` file until the owner decides.
- Zenodo readiness: add `CITATION.cff` and `.zenodo.json` at the repo root (authors and affiliations pending the owner), so a GitHub release can be archived and receive a DOI. Large datasets go to Zenodo, not into git.

### 10.5 Tests

| Test | Pass condition |
|---|---|
| CLI smoke | A tiny config (1 unit, 2 episodes of 60 s) runs in CI in under 30 s and writes all expected files |
| Determinism | Running the smoke config twice gives identical `CHECKSUMS.sha256` |
| Metadata completeness | `metadata.json` validates against `packages/datagen/schema/metadata.schema.json`, and `data_kind` equals "physics-based simulated data" |
| Units | Every data column name ends in a recognised SI unit suffix |
| Schema | Bad configs are rejected with a clear error |

---

## 11. Workstream 8, validation and de-branding

### 11.1 Qualitative trend checks against the public Aalto dataset

Dataset: Marine Engine Fault Dataset, BahooToroody, Bondarenko, Abaei, Niki and Zio, Zenodo 2026, DOI 10.5281/zenodo.19857425, CC BY 4.0 (DOI resolves on DataCite). Controlled experiments on a 3-cylinder marine diesel test bench at 40 %, 60 %, 75 % and 85 % load, with a reference file and five fault classes: air-cooler fouling, air-filter clogging, injector nozzle clogging, cooling-water pump cavitation and turbine degradation. Its data descriptor is a preprint under review.

Scope. **Direction and relative magnitude only.** The bench engine is a 3-cylinder engine and the twin is a 20-cylinder class, so the twin is **not calibrated to it** and no claim of calibration may be made. Do not commit the dataset into this repo; the validation script reads it from a local path given on the command line and the README says where to download it.

Method (`validation/aalto-trends/`).

1. For each fault file with pre-anomaly and anomaly segments, compute the median change (anomaly minus pre-anomaly) and the change in units of the pre-anomaly standard deviation for the mapped channels. Injector-nozzle files have no healthy segment; compare them with `Reference_Data.csv` at matched speed and load.
2. Run the twin with the analogous fault (F11 for air-cooler fouling, F10 for air-filter clogging, F01 in clogging mode for nozzle clogging, F13 for pump cavitation, F12 for turbine degradation) at the matching relative loads, at a severity chosen so that the twin's primary symptom is of similar normalised size.
3. Report per channel: sign agreement, rank-order agreement of the normalised changes across channels, and load-trend agreement. Write `validation/reports/aalto-trends.md`.

Channel mapping (Aalto name to twin output): Charge Air Press. to charge-air pressure; Charge Air IC Air Temp. Out to charge-air temperature after cooler; No.1 to No.3 Exh.Gas Temp. to cylinder exhaust temperatures; Exh.Gas Temp. Turbine In and Out to turbine inlet and outlet temperatures; Fuel Flow to fuel mass flow; Compressor Filter Loss to air-filter dP; LO Temp. Engine Out to LO temperature; Cooling Water Temp. Engine Out I to HT outlet temperature; Engine Speed to engine speed.

Reference signatures computed on 6 Dec 2026 from the public files (median change, anomaly minus pre-anomaly; sigma is the pre-anomaly standard deviation). These are a starting point for the acceptance table; the validation script must recompute them.

| Fault class (load) | Charge-air pressure | Charge-air temp after cooler | Cylinder exhaust temps | Turbine inlet temp | Filter dP | LO temp out |
|---|---|---|---|---|---|---|
| Air-cooler fouling (40 to 85 %) | small rise | **up 5 to 9 K (very large in sigma)** | up 8 to 17 K | up 11 to 17 K | mixed | small, mixed |
| Air-filter clogging (40 to 85 %) | down (about 2 to 3 sigma at most loads) | about unchanged | up 0 to 3 K (larger at higher load) | up 0 to 3 K | **up strongly (13 to 38 sigma)** | small, mixed |
| Turbine degradation (40 to 85 %) | down (about 1.4 to 3.7 sigma) | small, mixed | up 1 to 8 K, growing with load | up 3 to 10 K, growing with load | slightly down | small rise |
| CW pump cavitation (60, 85 %) | about unchanged | mixed | up 1 to 5 K | up 3 to 4 K | not recorded | up, clearly at 85 % (about 4 K) |

Acceptance for P4: the twin's sign agrees with the reference on every bold (dominant) symptom, and on at least 75 % of the remaining mapped channels where the reference change exceeds 1.5 sigma. Every disagreement is listed with a physical explanation or an issue.

Second public dataset (optional, when available): Xie, Mo and Jia, Scientific Data 2026, DOI 10.1038/s41597-026-07924-7 (simulated, test-bench and ship data for a 6-cylinder marine diesel generator engine). Same qualitative method.

### 11.2 Steady-state sanity checks from open literature

`validation/sanity/` checks the healthy plant against physics and open-literature plausibility, not against any manufacturer's figures: energy and mass balance closure (Section 4.5), heat-rejection split between exhaust, jacket, LO and charge air within plausible ranges for turbocharged four-stroke diesels, bowl-shaped SFOC, lambda ranges, boost pressure and exhaust temperature rising with load, compressor operation inside its map. Each range in the check file carries a `source` field with a verified DOI or the label "physics bound". The Aalto reference file's heat-balance columns can be used as an order-of-magnitude cross-check of the heat-rejection split (different engine size, so qualitative only).

### 11.3 De-branding (PENDING THE REPO OWNER'S DECISION)

Recommended generic name for the twin, in code, UI and papers: **"20-cylinder V-type high-speed marine propulsion diesel, about 9 MW class"**. New files must use generic names (`generic-20v`, not a manufacturer name). Default parameters for the new plant come only from open published sources or labelled generic estimates.

The following content is present in the current repo. Its removal or rewording is **pending the owner's decision** and must not be done by an agent without that decision. Until then, do not copy it into new files. Locations only are listed here; the codes, numbers and figures themselves are deliberately not reproduced.

| Content type | Where it occurs |
|---|---|
| Manufacturer and model naming | 82 files, including root `CLAUDE.md`, `MEMORY.md`, `PROJECT_BLUEPRINT.md`, `shared/src/mtu8000.constants.ts`, `shared/src/constants.ts`, `shared/src/interfaces.ts`, file names containing `mtu8000` in `packages/simulator/src/`, `packages/knowledge/src/`, `packages/features/src/`, `packages/decision/src/`, and many files in `packages/ui/src/` (services, help, about, simulator panels) |
| Manufacturer control-system alarm codes and alarm logic naming | 43 files, including `packages/knowledge/src/patterns-mtu8000-data.ts`, `packages/simulator/src/faults-mtu8000.ts`, `packages/simulator/src/sensor-failure.ts`, `packages/simulator/tests/alarm-preview.test.ts`, `packages/decision/src/mtu8000-alerts.ts`, `packages/decision/src/override-mtu8000.ts`, `packages/decision/src/risk.ts`, `packages/decision/src/decision-engine.ts`, `packages/ingestion/src/tag-map.ts`, `packages/ui/src/services/` (prompts, jarvis, engine-knowledge, sensor-evidence), `packages/ui/src/help/`, `packages/ui/src/about/`, `packages/ui/src/dashboard/` |
| Maintenance work-order (W-) numbers and related task text | `MEMORY.md`, `PROJECT_BLUEPRINT.md`, `shared/src/interfaces.ts`, `packages/knowledge/src/patterns-mtu8000-data.ts`, `packages/decision/CLAUDE.md`, `packages/decision/src/decision-engine.ts`, `packages/decision/tests/mtu8000-integration.test.ts`, `packages/ui/src/context/DegradationContext.tsx`, `packages/ui/src/help/sections/SectionsUI.tsx`, `packages/ui/src/about/sections/SectionsDecisionDeep.tsx` |
| Alarm-monitoring vendor naming and node ids | `MEMORY.md`, `packages/ingestion/CLAUDE.md`, `packages/ingestion/src/tag-map.ts`, `packages/knowledge/src/seed.ts`, `packages/decision/src/override.ts` |
| "Calibrated to real engine" and commissioning-data lines | `shared/src/constants.ts` (header comment block and the physics-coefficients comment), `PROJECT_BLUEPRINT.md` (deterministic-physics bullet), `MEMORY.md` |
| References to an unnamed "PDF" specification as a source of targets | `MEMORY.md`, `packages/simulator/src/mtu8000-physics.ts` (header), `packages/simulator/tests/physics.test.ts`, `packages/ui/src/simulator/SensorFailurePanel.tsx` |
| Other manufacturer-specific details flagged by the audit | Named cleaning agent, ECU and solenoid identifiers, turbocharger cut-in thresholds and firing order, in the simulator, knowledge and decision packages |

If the owner approves de-branding, do it as a separate pull request: rename files and symbols (`mtu8000-*` to `generic-20v-*`, `MTU8000` to `ENGINE` or similar), replace codes with generic alarm names (for example "HIGH CRANKCASE PRESSURE"), drop maintenance task numbers, remove calibration-provenance lines, and consider whether git history also needs cleaning (that is the owner's call; a history rewrite on a public repo needs explicit approval).

---

## 12. Milestones

Suggested dates assume one agent working steadily. The paper (draft due 15 Jan 2027) needs P0, the P1 core and enough of P2 to run the mismatch study; P3 and P4 improve realism and release quality.

| Phase | Scope | Exit criteria | Suggested by |
|---|---|---|---|
| **P0** Seeded headless generator and de-coupled expected model | `shared/src/rng.ts`, remove `Math.random` and `Date.now` from simulation, `PlantModel` interface with `LegacyPlant`, virtual-clock `runner.ts`, `packages/datagen` CLI writing CSV plus `metadata.json` from the legacy plant, `packages/expected` with the data-driven healthy model and the import guard, finite-difference suite moved to `tests/legacy/`, training recorder no longer uses plant equations for references | Section 8.3 RNG tests, Section 10.5 CLI smoke and determinism tests, Section 9.6 import-guard test pass; all existing suites green | 13 Dec 2026 |
| **P1** MVEM core | Section 4 in full, quasi-steady and dynamic modes, snapshot adapter, UI runs on MVEM behind a toggle | Section 4.5 tests pass; UI renders all gauges from MVEM without NaN | 22 Dec 2026 |
| **P2** Faults and degradation | Sections 5 and 6, health vector, fault map F01 to F13, gamma, Wiener and fouling processes, unit scatter, maintenance, mismatch levels L0 to L3, first mismatch report; MVEM becomes default; retire finite-difference suite and analytic RUL as in 9.6 | Sections 5.4, 6.6, 9.6 tests pass; `validation/reports/mismatch-v1.md` exists | 31 Dec 2026 |
| **P3** Operations and sensors | Sections 7 and 8 in full, sensor specs for all 52 tags | Sections 7.2 and 8.3 tests pass | 7 Jan 2027 |
| **P4** Validation and dataset release | Section 11.1 and 11.2 reports, dataset card, `CITATION.cff`, `.zenodo.json`, a reference dataset generated and checksummed (licence and Zenodo upload after the owner decides) | Aalto trend acceptance met or disagreements documented; sanity checks pass | 12 Jan 2027 |

---

## 13. Non-goals

- No crank-angle-resolved combustion or one-dimensional gas dynamics. Mean-value is the target fidelity.
- No calibration to any specific real engine, and no use of manufacturer data. The twin represents a generic engine class.
- No claim that twin output is lab, test-bench or measured data, and no claim that the twin is validated beyond the qualitative trend checks in Section 11.
- No remaining-useful-life claims. Time-to-threshold labels are auxiliary simulation labels.
- No changes to the OPC-UA ingestion path, the LLM assistant or UI styling beyond what the adapter needs.
- No de-branding, history rewriting or licence file without the repo owner's decision.
- No vibration, acoustic or crank-angle signals; the twin stays within the tags a legacy alarm-monitoring system typically carries.

---

## 14. References (all DOIs verified on 6 Dec 2026 via Crossref, the dataset via DataCite)

Modelling method.
1. Hendricks, E., Sorenson, S. C. (1990). Mean Value Modelling of Spark Ignition Engines. SAE Technical Paper Series. https://doi.org/10.4271/900616
2. Eriksson, L., Nielsen, L. (2014). Modeling and Control of Engines and Drivelines. Wiley. https://doi.org/10.1002/9781118536186
3. Moraal, P., Kolmanovsky, I. (1999). Turbocharger Modeling for Automotive Control Applications. SAE Technical Paper Series. https://doi.org/10.4271/1999-01-0908
4. Baldi, F., Theotokatos, G., Andersson, K. (2015). Development of a combined mean value–zero dimensional model and application for a large marine four-stroke Diesel engine simulation. Applied Energy 154, 402–415. https://doi.org/10.1016/j.apenergy.2015.05.024
5. Theotokatos, G., Guan, C., Chen, H., Lazakis, I. (2018). Development of an extended mean value engine model for predicting the marine two-stroke engine operation at varying settings. Energy 143, 533–545. https://doi.org/10.1016/j.energy.2017.10.138
6. Pagán Rubio, J. A., Vera-García, F., Hernandez Grau, J., Muñoz Cámara, J., Albaladejo Hernandez, D. (2018). Marine diesel engine failure simulator based on thermodynamic model. Applied Thermal Engineering 144, 982–995. https://doi.org/10.1016/j.applthermaleng.2018.08.096
7. Fu, Lu, Li, Xu, Gu, Ball (2023). Physics-Based Modelling for On-Line Condition Monitoring of a Marine Engine System. Journal of Marine Science and Engineering 11, 1241. https://doi.org/10.3390/jmse11061241

Degradation, diagnosis and evaluation.
8. van Noortwijk, J. M. (2009). A survey of the application of gamma processes in maintenance. Reliability Engineering and System Safety 94, 2–21. https://doi.org/10.1016/j.ress.2007.03.019
9. Zhang, Z., Si, X., Hu, C., Lei, Y. (2018). Degradation data analysis and remaining useful life estimation, a review on Wiener-process-based methods. European Journal of Operational Research 271, 775–796. https://doi.org/10.1016/j.ejor.2018.02.033
10. Isermann, R. (2005). Model-based fault-detection and diagnosis, status and applications. Annual Reviews in Control 29, 71–85. https://doi.org/10.1016/j.arcontrol.2004.12.002
11. Kapoor, S., Narayanan, A. (2023). Leakage and the reproducibility crisis in machine-learning-based science. Patterns 4, 100804. https://doi.org/10.1016/j.patter.2023.100804
12. Coraddu, A., Oneto, L., Baldi, F., Cipollini, F., Atlar, M., Savio, S. (2019). Data-driven ship digital twin for estimating the speed loss caused by the marine fouling. Ocean Engineering 186, 106063. https://doi.org/10.1016/j.oceaneng.2019.05.045

Public validation data.
13. BahooToroody, A., Bondarenko, O., Abaei, M. M., Niki, Y., Zio, E. (2026). Marine Engine Fault Dataset (Version 1.0). Zenodo. https://doi.org/10.5281/zenodo.19857425 (CC BY 4.0)
14. Xie, Mo, Jia (2026). Multi-source thermal and performance data for thermal fault diagnosis in marine diesel engines. Scientific Data. https://doi.org/10.1038/s41597-026-07924-7

Methods described in this spec without a citation (no verified reference attached yet): the effectiveness-NTU heat-exchanger relations, the Vogel-type viscosity law, Petroff-type bearing friction and the Sommerfeld number, the polynomial FMEP friction correlation, the asymptotic fouling curve, the Archard-type wear rate, and the compressible nozzle flow function. Add a citation only after verifying its DOI.

---

## 15. Checklist for every pull request under this spec

- [ ] Names the workstream and phase it belongs to.
- [ ] No new `Math.random`, `Date.now` or `setInterval` inside simulation code.
- [ ] No import from the plant into `packages/expected/` or `packages/knowledge/`.
- [ ] No OEM-derived numbers, codes or documents; every new default parameter has a `source` field.
- [ ] Outputs and docs say "physics-based simulated data".
- [ ] Existing tests pass, or the retired or rewritten tests are named with their replacements.
- [ ] New behaviour has the acceptance tests listed for its workstream.
- [ ] Root `CLAUDE.md`, package `CLAUDE.md`, `/help` and `/about` updated where the root `CLAUDE.md` requires it.
