# Ablation Study: Detailed Report

## Overview

This report presents results of systematic component ablation experiments on the RGC→LGN→V1 spiking network. Each component was disabled independently (or in combination) to assess its contribution to orientation selectivity (OSI) and sequence learning.

### Protocol

- **Seeds**: [1, 2, 3, 4, 5]
- **Network**: M=32 ensembles, N=8 patch size
- **Phase A**: 300 segments, golden-ratio orientation sweep
- **Phase B**: 600 sequence presentations (ABCD = [0.0, 45.0, 90.0, 135.0]°)
- **STDP mode**: Additive (A+=0.002, A-=0.0024)
- **E→E drive target**: 0.15
- **Contrast**: 2.0

## Baseline (BL)

- **phase_a_osi_mean**: 0.7531 ± 0.0151 (n=5)
- **phase_a_n_tuned**: 31.0000 ± 0.6325 (n=5)
- **phase_a_mean_rate_hz**: 1.8896 ± 0.0330 (n=5)
- **phase_b_fwd_rev_weight_ratio**: 1.3625 ± 0.2717 (n=5)
- **phase_b_spike_ratio**: 1.3632 ± 0.1593 (n=5)
- **phase_b_omission_signal**: 34.2595 ± 0.7844 (n=5)
- **phase_b_osi_post**: 0.7315 ± 0.0120 (n=5)

---

## Per-Component Results

### A1: PV inhibition OFF

**Category**: A
**Biology**: PV (fast-spiking) interneurons are disabled. PV→E inhibitory conductance set to zero and PV iSTDP plasticity disabled.
**Hypothesis**: PV provides fast feedforward gain control (sharpens OS via divisive normalization). Without PV, OSI drops and rates increase.

**Per-seed results:**

| Seed | OSI | Wt Ratio | Spike Ratio | Omission | OSI post |
|:-----|:----|:---------|:------------|:---------|:---------|
| 1 | 0.739 | 0.905 | 1.506 | 34.1603 | 0.725 |
| 2 | 0.750 | 1.477 | 1.383 | 34.4663 | 0.727 |
| 3 | 0.711 | 1.370 | 1.853 | 33.5582 | 0.675 |
| 4 | 0.763 | 1.412 | 1.124 | 33.2897 | 0.766 |
| 5 | 0.740 | 1.085 | 1.225 | 34.6769 | 0.700 |

**Statistical comparison vs. baseline:**

- **phase_a_osi_mean**: BL=0.7531 vs ablation=0.7409 (Δ=0.0122, t=0.91, p=0.3627, d=0.68) → **Namesake**
- **phase_b_fwd_rev_weight_ratio**: BL=1.3625 vs ablation=1.2498 (Δ=0.1127, t=0.73, p=0.4661, d=0.41) → **Namesake**
- **phase_b_spike_ratio**: BL=1.3632 vs ablation=1.4182 (Δ=-0.0549, t=-0.93, p=0.3539, d=-0.23) → **Namesake**
- **phase_b_omission_signal**: BL=34.2595 vs ablation=34.0303 (Δ=0.2292, t=0.80, p=0.4247, d=0.31) → **Namesake**
- **phase_b_osi_post**: BL=0.7315 vs ablation=0.7184 (Δ=0.0131, t=0.69, p=0.4929, d=0.51) → **Namesake**

**Overall verdict: Namesake**

---

### A2: SOM inhibition OFF

**Category**: A
**Biology**: SOM (low-threshold spiking) interneurons' output is silenced. SOM→E lateral inhibitory conductance set to zero.
**Hypothesis**: SOM provides surround suppression and diversifies orientation preference across ensembles. Without SOM, preferences clump.

**Per-seed results:**

| Seed | OSI | Wt Ratio | Spike Ratio | Omission | OSI post |
|:-----|:----|:---------|:------------|:---------|:---------|
| 1 | 0.740 | 1.024 | 1.655 | 34.6340 | 0.723 |
| 2 | 0.743 | 1.562 | 1.203 | 34.1244 | 0.733 |
| 3 | 0.742 | 1.543 | 1.410 | 33.5475 | 0.724 |
| 4 | 0.714 | 1.428 | 1.019 | 34.0800 | 0.681 |
| 5 | 0.705 | 1.759 | 1.169 | 35.5123 | 0.690 |

**Statistical comparison vs. baseline:**

- **phase_a_osi_mean**: BL=0.7531 vs ablation=0.7288 (Δ=0.0243, t=2.99, p=0.0028, d=1.40) → **Namesake**
- **phase_b_fwd_rev_weight_ratio**: BL=1.3625 vs ablation=1.4631 (Δ=-0.1006, t=-0.71, p=0.4768, d=-0.35) → **Namesake**
- **phase_b_spike_ratio**: BL=1.3632 vs ablation=1.2912 (Δ=0.0720, t=0.70, p=0.4823, d=0.34) → **Namesake**
- **phase_b_omission_signal**: BL=34.2595 vs ablation=34.3796 (Δ=-0.1201, t=-1.22, p=0.2226, d=-0.15) → **Namesake**
- **phase_b_osi_post**: BL=0.7315 vs ablation=0.7103 (Δ=0.0212, t=3.36, p=0.0008, d=1.13) → **Namesake**

**Overall verdict: Namesake**

---

### A3: Push-Pull OFF

**Category**: A
**Biology**: Push-pull interneuron pathway disabled. PP→E conductance zeroed and LGN→PP plasticity disabled.
**Hypothesis**: Push-pull provides phase-opponent inhibition, enhancing orientation tuning. Without PP, OSI drops and ON/OFF correlation rises.

**Per-seed results:**

| Seed | OSI | Wt Ratio | Spike Ratio | Omission | OSI post |
|:-----|:----|:---------|:------------|:---------|:---------|
| 1 | 0.737 | 1.163 | 1.343 | 34.7794 | 0.725 |
| 2 | 0.774 | 1.258 | 1.426 | 33.7441 | 0.747 |
| 3 | 0.765 | 1.876 | 1.634 | 33.4479 | 0.745 |
| 4 | 0.737 | 1.129 | 1.214 | 33.7810 | 0.718 |
| 5 | 0.752 | 1.387 | 1.199 | 35.5451 | 0.723 |

**Statistical comparison vs. baseline:**

- **phase_a_osi_mean**: BL=0.7531 vs ablation=0.7531 (Δ=0.0000, t=0.00, p=1.0000, d=0.00) → **Namesake**
- **phase_b_fwd_rev_weight_ratio**: BL=1.3625 vs ablation=1.3625 (Δ=0.0000, t=0.00, p=1.0000, d=0.00) → **Namesake**
- **phase_b_spike_ratio**: BL=1.3632 vs ablation=1.3632 (Δ=0.0000, t=0.00, p=1.0000, d=0.00) → **Namesake**
- **phase_b_omission_signal**: BL=34.2595 vs ablation=34.2595 (Δ=0.0000, t=0.00, p=1.0000, d=0.00) → **Namesake**
- **phase_b_osi_post**: BL=0.7315 vs ablation=0.7315 (Δ=0.0000, t=0.00, p=1.0000, d=0.00) → **Namesake**

**Overall verdict: Namesake**

---

### A4: STP OFF

**Category**: A
**Biology**: Short-term synaptic depression at LGN→E and LGN→PV synapses disabled (tc_stp_enabled=False, tc_stp_pv_enabled=False).
**Hypothesis**: Thalamocortical short-term depression provides fast local gain control. Without STP, rates may destabilize.

**Per-seed results:**

| Seed | OSI | Wt Ratio | Spike Ratio | Omission | OSI post |
|:-----|:----|:---------|:------------|:---------|:---------|
| 1 | 0.643 | 1.087 | 1.659 | 36.2138 | 0.631 |
| 2 | 0.663 | 1.344 | 1.144 | 35.6981 | 0.629 |
| 3 | 0.665 | 1.345 | 1.327 | 35.0282 | 0.650 |
| 4 | 0.663 | 1.218 | 1.059 | 34.9676 | 0.630 |
| 5 | 0.644 | 1.431 | 1.135 | 36.7212 | 0.604 |

**Statistical comparison vs. baseline:**

- **phase_a_osi_mean**: BL=0.7531 vs ablation=0.6556 (Δ=0.0974, t=14.52, p=0.0000, d=6.81) → **Matters**
- **phase_b_fwd_rev_weight_ratio**: BL=1.3625 vs ablation=1.2851 (Δ=0.0775, t=0.66, p=0.5080, d=0.33) → **Namesake**
- **phase_b_spike_ratio**: BL=1.3632 vs ablation=1.2649 (Δ=0.0983, t=0.87, p=0.3829, d=0.46) → **Namesake**
- **phase_b_omission_signal**: BL=34.2595 vs ablation=35.7258 (Δ=-1.4663, t=-10.19, p=0.0000, d=-1.79) → **Harmful**
- **phase_b_osi_post**: BL=0.7315 vs ablation=0.6287 (Δ=0.1028, t=15.66, p=0.0000, d=6.85) → **Matters**

**Overall verdict: Matters**

---

### A5: Heterosynaptic OFF

**Category**: A
**Biology**: Heterosynaptic (resource-like) depression disabled (A_het=0). Postsynaptic spikes no longer weaken inactive synapses.
**Hypothesis**: Heterosynaptic depression is the primary weight competition mechanism. Without it, weights saturate and OSI collapses.

**Per-seed results:**

| Seed | OSI | Wt Ratio | Spike Ratio | Omission | OSI post |
|:-----|:----|:---------|:------------|:---------|:---------|
| 1 | 0.581 | 1.300 | 1.454 | 37.7216 | 0.550 |
| 2 | 0.595 | 1.009 | 1.018 | 35.8997 | 0.527 |
| 3 | 0.644 | 1.439 | 1.442 | 35.8815 | 0.609 |
| 4 | 0.613 | 1.274 | 1.202 | 35.7901 | 0.587 |
| 5 | 0.516 | 1.060 | 1.153 | 37.8386 | 0.503 |

**Statistical comparison vs. baseline:**

- **phase_a_osi_mean**: BL=0.7531 vs ablation=0.5899 (Δ=0.1632, t=7.73, p=0.0000, d=4.57) → **Matters**
- **phase_b_fwd_rev_weight_ratio**: BL=1.3625 vs ablation=1.2165 (Δ=0.1460, t=1.21, p=0.2271, d=0.59) → **Namesake**
- **phase_b_spike_ratio**: BL=1.3632 vs ablation=1.2537 (Δ=0.1095, t=1.23, p=0.2185, d=0.59) → **Namesake**
- **phase_b_omission_signal**: BL=34.2595 vs ablation=36.6263 (Δ=-2.3668, t=-14.77, p=0.0000, d=-2.44) → **Harmful**
- **phase_b_osi_post**: BL=0.7315 vs ablation=0.5552 (Δ=0.1763, t=9.12, p=0.0000, d=5.53) → **Matters**

**Overall verdict: Matters**

---

### A6: ON/OFF split OFF

**Category**: A
**Biology**: ON/OFF developmental split constraint disabled (A_split=0, split_constraint_rate=0). ON and OFF channels unconstrained.
**Hypothesis**: ON/OFF split promotes development of phase-opponent subfields. Without it, RF structure may degrade under grating stimuli.

**Per-seed results:**

| Seed | OSI | Wt Ratio | Spike Ratio | Omission | OSI post |
|:-----|:----|:---------|:------------|:---------|:---------|
| 1 | 0.028 | 2.471 | 1.037 | 60.8671 | 0.227 |
| 2 | 0.026 | 0.624 | 1.082 | 59.5591 | 0.203 |
| 3 | 0.040 | 0.845 | 1.119 | 58.1376 | 0.222 |
| 4 | 0.024 | 1.817 | 0.884 | 59.5658 | 0.261 |
| 5 | 0.037 | 0.486 | 1.095 | 61.4636 | 0.217 |

**Statistical comparison vs. baseline:**

- **phase_a_osi_mean**: BL=0.7531 vs ablation=0.0307 (Δ=0.7224, t=101.39, p=0.0000, d=55.82) → **Matters**
- **phase_b_fwd_rev_weight_ratio**: BL=1.3625 vs ablation=1.2483 (Δ=0.1142, t=0.24, p=0.8076, d=0.18) → **Namesake**
- **phase_b_spike_ratio**: BL=1.3632 vs ablation=1.0433 (Δ=0.3199, t=4.89, p=0.0000, d=2.25) → **Matters**
- **phase_b_omission_signal**: BL=34.2595 vs ablation=59.9186 (Δ=-25.6591, t=-103.43, p=0.0000, d=-23.20) → **Harmful**
- **phase_b_osi_post**: BL=0.7315 vs ablation=0.2260 (Δ=0.5055, t=34.93, p=0.0000, d=28.20) → **Matters**

**Overall verdict: Matters**

---

### A7: Triplet→Pair STDP

**Category**: A
**Biology**: Triplet STDP enhancement disabled (A3_plus=0, A3_minus=0). Reverts to standard pair-based STDP (Bi & Poo 1998).
**Hypothesis**: Triplet terms aid convergence speed and robustness. With only pair STDP, learning may be slower but still functional.

**Per-seed results:**

| Seed | OSI | Wt Ratio | Spike Ratio | Omission | OSI post |
|:-----|:----|:---------|:------------|:---------|:---------|
| 1 | 0.722 | 1.173 | 1.642 | 34.4892 | 0.720 |
| 2 | 0.769 | 1.410 | 1.569 | 34.0066 | 0.737 |
| 3 | 0.742 | 1.382 | 1.589 | 33.5217 | 0.720 |
| 4 | 0.732 | 1.132 | 0.987 | 33.2057 | 0.707 |
| 5 | 0.726 | 1.238 | 1.418 | 35.4304 | 0.703 |

**Statistical comparison vs. baseline:**

- **phase_a_osi_mean**: BL=0.7531 vs ablation=0.7382 (Δ=0.0149, t=3.43, p=0.0006, d=0.83) → **Namesake**
- **phase_b_fwd_rev_weight_ratio**: BL=1.3625 vs ablation=1.2668 (Δ=0.0957, t=0.87, p=0.3857, d=0.41) → **Namesake**
- **phase_b_spike_ratio**: BL=1.3632 vs ablation=1.4409 (Δ=-0.0777, t=-0.82, p=0.4147, d=-0.34) → **Namesake**
- **phase_b_omission_signal**: BL=34.2595 vs ablation=34.1307 (Δ=0.1288, t=0.89, p=0.3740, d=0.15) → **Namesake**
- **phase_b_osi_post**: BL=0.7315 vs ablation=0.7174 (Δ=0.0140, t=3.96, p=0.0001, d=1.05) → **Namesake**

**Overall verdict: Namesake**

---

### A8: Retinotopy OFF

**Category**: A
**Biology**: Retinotopic locality envelopes set to sigma=100 pixels (effectively uniform/global). No spatial structure constraint.
**Hypothesis**: Retinotopic locality is essential for spatial structure. Without it, OSI drops to ~0 (all inputs equally weighted).

**Per-seed results:**

| Seed | OSI | Wt Ratio | Spike Ratio | Omission | OSI post |
|:-----|:----|:---------|:------------|:---------|:---------|
| 1 | 0.247 | 0.795 | 1.085 | 43.2859 | 0.247 |
| 2 | 0.227 | 1.614 | 0.990 | 42.7676 | 0.209 |
| 3 | 0.241 | 0.887 | 1.004 | 40.5156 | 0.215 |
| 4 | 0.253 | 1.306 | 1.000 | 41.2315 | 0.242 |
| 5 | 0.228 | 1.345 | 0.968 | 43.7963 | 0.223 |

**Statistical comparison vs. baseline:**

- **phase_a_osi_mean**: BL=0.7531 vs ablation=0.2389 (Δ=0.5142, t=43.18, p=0.0000, d=35.55) → **Matters**
- **phase_b_fwd_rev_weight_ratio**: BL=1.3625 vs ablation=1.1894 (Δ=0.1731, t=0.73, p=0.4649, d=0.54) → **Namesake**
- **phase_b_spike_ratio**: BL=1.3632 vs ablation=1.0093 (Δ=0.3539, t=4.44, p=0.0000, d=2.73) → **Matters**
- **phase_b_omission_signal**: BL=34.2595 vs ablation=42.3194 (Δ=-8.0599, t=-22.70, p=0.0000, d=-6.93) → **Harmful**
- **phase_b_osi_post**: BL=0.7315 vs ablation=0.2271 (Δ=0.5044, t=39.01, p=0.0000, d=33.20) → **Matters**

**Overall verdict: Matters**

---

### B9: E→E OFF (Phase B)

**Category**: B
**Biology**: All E→E lateral weights zeroed before Phase B. E→E STDP disabled. Tests necessity of recurrent substrate.
**Hypothesis**: No E→E substrate at all. Without recurrent connections, there is no mechanism for sequence learning.

**Per-seed results:**

| Seed | OSI | Wt Ratio | Spike Ratio | Omission | OSI post |
|:-----|:----|:---------|:------------|:---------|:---------|
| 1 | 0.737 | 0.000 | 1.154 | 33.5995 | 0.742 |
| 2 | 0.774 | 0.000 | 1.355 | 32.4870 | 0.778 |
| 3 | 0.765 | 0.000 | 1.467 | 32.0164 | 0.762 |
| 4 | 0.737 | 0.000 | 1.106 | 32.4914 | 0.739 |
| 5 | 0.752 | 0.000 | 1.172 | 34.0548 | 0.747 |

**Statistical comparison vs. baseline:**

- **phase_a_osi_mean**: BL=0.7531 vs ablation=0.7531 (Δ=0.0000, t=0.00, p=1.0000, d=0.00) → **Namesake**
- **phase_b_fwd_rev_weight_ratio**: BL=1.3625 vs ablation=0.0000 (Δ=1.3625, t=10.03, p=0.0000, d=6.34) → **Matters**
- **phase_b_spike_ratio**: BL=1.3632 vs ablation=1.2508 (Δ=0.1124, t=3.77, p=0.0002, d=0.68) → **Matters**
- **phase_b_omission_signal**: BL=34.2595 vs ablation=32.9298 (Δ=1.3297, t=23.24, p=0.0000, d=1.53) → **Matters**
- **phase_b_osi_post**: BL=0.7315 vs ablation=0.7536 (Δ=-0.0221, t=-8.53, p=0.0000, d=-1.47) → **Namesake**

**Overall verdict: Matters**

---

### B10: E→E STDP OFF (Phase B)

**Category**: B
**Biology**: E→E weights remain at calibrated values but STDP is disabled during Phase B. Tests necessity of recurrent plasticity.
**Hypothesis**: Calibrated E→E weights are present but fixed. Without plasticity, no forward/reverse asymmetry should develop.

**Per-seed results:**

| Seed | OSI | Wt Ratio | Spike Ratio | Omission | OSI post |
|:-----|:----|:---------|:------------|:---------|:---------|
| 1 | 0.737 | 1.000 | 1.821 | 43.0476 | 0.762 |
| 2 | 0.774 | 1.000 | 1.292 | 33.3674 | 0.858 |
| 3 | 0.765 | 1.000 | 3.400 | 46.2172 | 0.709 |
| 4 | 0.737 | 1.000 | 1.554 | 37.4496 | 0.699 |
| 5 | 0.752 | 1.000 | 1.554 | 44.7533 | 0.660 |

**Statistical comparison vs. baseline:**

- **phase_a_osi_mean**: BL=0.7531 vs ablation=0.7531 (Δ=0.0000, t=0.00, p=1.0000, d=0.00) → **Namesake**
- **phase_b_fwd_rev_weight_ratio**: BL=1.3625 vs ablation=1.0000 (Δ=0.3625, t=2.67, p=0.0076, d=1.69) → **Matters**
- **phase_b_spike_ratio**: BL=1.3632 vs ablation=1.9241 (Δ=-0.5609, t=-1.76, p=0.0785, d=-0.92) → **Namesake**
- **phase_b_omission_signal**: BL=34.2595 vs ablation=40.9670 (Δ=-6.7075, t=-2.93, p=0.0034, d=-1.74) → **Harmful**
- **phase_b_osi_post**: BL=0.7315 vs ablation=0.7378 (Δ=-0.0063, t=-0.20, p=0.8387, d=-0.11) → **Namesake**

**Overall verdict: Matters**

---

### B11: SOM OFF (Phase B only)

**Category**: B
**Biology**: SOM→E weights zeroed before Phase B (SOM was active during Phase A for normal OSI development).
**Hypothesis**: SOM maintains sequence specificity by suppressing non-target ensembles. Without SOM, potentiation is less selective.

**Per-seed results:**

| Seed | OSI | Wt Ratio | Spike Ratio | Omission | OSI post |
|:-----|:----|:---------|:------------|:---------|:---------|
| 1 | 0.737 | 1.184 | 1.375 | 34.9385 | 0.719 |
| 2 | 0.774 | 1.268 | 1.413 | 33.7995 | 0.748 |
| 3 | 0.765 | 1.811 | 1.667 | 33.6637 | 0.743 |
| 4 | 0.737 | 1.119 | 1.203 | 33.8271 | 0.716 |
| 5 | 0.752 | 1.363 | 1.226 | 35.7634 | 0.720 |

**Statistical comparison vs. baseline:**

- **phase_a_osi_mean**: BL=0.7531 vs ablation=0.7531 (Δ=0.0000, t=0.00, p=1.0000, d=0.00) → **Namesake**
- **phase_b_fwd_rev_weight_ratio**: BL=1.3625 vs ablation=1.3490 (Δ=0.0135, t=0.91, p=0.3631, d=0.05) → **Namesake**
- **phase_b_spike_ratio**: BL=1.3632 vs ablation=1.3768 (Δ=-0.0136, t=-1.30, p=0.1934, d=-0.07) → **Namesake**
- **phase_b_omission_signal**: BL=34.2595 vs ablation=34.3984 (Δ=-0.1389, t=-3.70, p=0.0002, d=-0.15) → **Harmful**
- **phase_b_osi_post**: BL=0.7315 vs ablation=0.7292 (Δ=0.0023, t=2.01, p=0.0449, d=0.16) → **Namesake**

**Overall verdict: Harmful**

---

### B12: PV OFF (Phase B only)

**Category**: B
**Biology**: PV→E weights zeroed before Phase B (PV was active during Phase A for normal OSI development).
**Hypothesis**: PV controls firing rates for proper STDP timing windows. Without PV during learning, STDP becomes noisier.

**Per-seed results:**

| Seed | OSI | Wt Ratio | Spike Ratio | Omission | OSI post |
|:-----|:----|:---------|:------------|:---------|:---------|
| 1 | 0.737 | 1.163 | 1.343 | 34.7794 | 0.725 |
| 2 | 0.774 | 1.258 | 1.426 | 33.7441 | 0.747 |
| 3 | 0.765 | 1.876 | 1.634 | 33.4479 | 0.745 |
| 4 | 0.737 | 1.129 | 1.214 | 33.7810 | 0.718 |
| 5 | 0.752 | 1.387 | 1.199 | 35.5451 | 0.723 |

**Statistical comparison vs. baseline:**

- **phase_a_osi_mean**: BL=0.7531 vs ablation=0.7531 (Δ=0.0000, t=0.00, p=1.0000, d=0.00) → **Namesake**
- **phase_b_fwd_rev_weight_ratio**: BL=1.3625 vs ablation=1.3625 (Δ=-0.0000, t=-1.00, p=0.3173, d=-0.00) → **Namesake**
- **phase_b_spike_ratio**: BL=1.3632 vs ablation=1.3632 (Δ=0.0000, t=0.00, p=1.0000, d=0.00) → **Namesake**
- **phase_b_omission_signal**: BL=34.2595 vs ablation=34.2595 (Δ=0.0000, t=0.98, p=0.3253, d=0.00) → **Namesake**
- **phase_b_osi_post**: BL=0.7315 vs ablation=0.7315 (Δ=0.0000, t=0.00, p=1.0000, d=0.00) → **Namesake**

**Overall verdict: Namesake**

---

### C13: PV + SOM both OFF

**Category**: C
**Biology**: Both PV and SOM inhibitory pathways disabled. Only push-pull inhibition remains.
**Hypothesis**: All cortical inhibition removed. Expect catastrophic failure: runaway excitation, no orientation selectivity.

**Per-seed results:**

| Seed | OSI | Wt Ratio | Spike Ratio | Omission | OSI post |
|:-----|:----|:---------|:------------|:---------|:---------|
| 1 | 0.719 | 1.172 | 2.234 | 34.6817 | 0.716 |
| 2 | 0.745 | 1.416 | 1.212 | 34.6253 | 0.711 |
| 3 | 0.729 | 1.648 | 1.848 | 34.2306 | 0.716 |
| 4 | 0.753 | 1.446 | 1.085 | 33.0910 | 0.727 |
| 5 | 0.721 | 1.321 | 1.394 | 34.8873 | 0.695 |

**Statistical comparison vs. baseline:**

- **phase_a_osi_mean**: BL=0.7531 vs ablation=0.7335 (Δ=0.0196, t=2.07, p=0.0388, d=1.22) → **Namesake**
- **phase_b_fwd_rev_weight_ratio**: BL=1.3625 vs ablation=1.4004 (Δ=-0.0379, t=-0.40, p=0.6855, d=-0.15) → **Namesake**
- **phase_b_spike_ratio**: BL=1.3632 vs ablation=1.5547 (Δ=-0.1915, t=-0.98, p=0.3251, d=-0.53) → **Namesake**
- **phase_b_omission_signal**: BL=34.2595 vs ablation=34.3032 (Δ=-0.0437, t=-0.13, p=0.8975, d=-0.05) → **Namesake**
- **phase_b_osi_post**: BL=0.7315 vs ablation=0.7133 (Δ=0.0182, t=2.22, p=0.0267, d=1.45) → **Namesake**

**Overall verdict: Namesake**

---

### C14: PP + PV both OFF

**Category**: C
**Biology**: Push-pull and PV pathways both disabled. Only SOM lateral inhibition remains for rate control.
**Hypothesis**: All fast feedforward inhibition removed. Only slow SOM lateral inhibition remains. Rates likely unstable.

**Per-seed results:**

| Seed | OSI | Wt Ratio | Spike Ratio | Omission | OSI post |
|:-----|:----|:---------|:------------|:---------|:---------|
| 1 | 0.739 | 0.905 | 1.506 | 34.1603 | 0.725 |
| 2 | 0.750 | 1.477 | 1.383 | 34.4663 | 0.727 |
| 3 | 0.711 | 1.370 | 1.853 | 33.5582 | 0.675 |
| 4 | 0.763 | 1.412 | 1.124 | 33.2897 | 0.766 |
| 5 | 0.740 | 1.085 | 1.225 | 34.6769 | 0.700 |

**Statistical comparison vs. baseline:**

- **phase_a_osi_mean**: BL=0.7531 vs ablation=0.7409 (Δ=0.0122, t=0.91, p=0.3627, d=0.68) → **Namesake**
- **phase_b_fwd_rev_weight_ratio**: BL=1.3625 vs ablation=1.2498 (Δ=0.1127, t=0.73, p=0.4661, d=0.41) → **Namesake**
- **phase_b_spike_ratio**: BL=1.3632 vs ablation=1.4182 (Δ=-0.0549, t=-0.93, p=0.3539, d=-0.23) → **Namesake**
- **phase_b_omission_signal**: BL=34.2595 vs ablation=34.0303 (Δ=0.2292, t=0.80, p=0.4247, d=0.31) → **Namesake**
- **phase_b_osi_post**: BL=0.7315 vs ablation=0.7184 (Δ=0.0131, t=0.69, p=0.4929, d=0.51) → **Namesake**

**Overall verdict: Namesake**

---

## Summary of Verdicts

| Component | Verdict | Key Evidence |
|:----------|:--------|:-------------|
| A1: PV inhibition OFF | **Namesake** | phase_b_spike_ratio: p=0.3539 |
| A2: SOM inhibition OFF | **Namesake** | phase_a_osi_mean: p=0.0028 |
| A3: Push-Pull OFF | **Namesake** | — |
| A4: STP OFF | **Matters** | phase_a_osi_mean: p=0.0000 |
| A5: Heterosynaptic OFF | **Matters** | phase_a_osi_mean: p=0.0000 |
| A6: ON/OFF split OFF | **Matters** | phase_a_osi_mean: p=0.0000 |
| A7: Triplet→Pair STDP | **Namesake** | phase_a_osi_mean: p=0.0006 |
| A8: Retinotopy OFF | **Matters** | phase_a_osi_mean: p=0.0000 |
| B9: E→E OFF (Phase B) | **Matters** | phase_b_fwd_rev_weight_ratio: p=0.0000 |
| B10: E→E STDP OFF (Phase B) | **Matters** | phase_b_omission_signal: p=0.0034 |
| B11: SOM OFF (Phase B only) | **Harmful** | phase_b_omission_signal: p=0.0002 |
| B12: PV OFF (Phase B only) | **Namesake** | phase_b_fwd_rev_weight_ratio: p=0.3173 |
| C13: PV + SOM both OFF | **Namesake** | phase_a_osi_mean: p=0.0388 |
| C14: PP + PV both OFF | **Namesake** | phase_b_spike_ratio: p=0.3539 |
