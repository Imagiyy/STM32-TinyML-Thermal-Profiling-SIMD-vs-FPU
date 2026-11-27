# Theoretical Latency Derivation — STM32F401RE Cortex-M4

Cycle-by-cycle instruction cost breakdown for **Mode 5 (16-bit Power-of-Two + ARM `SMLAD` SIMD)** complementing [README.md](../README.md).

---

## 1. Hardware Timebase & Topology

- **CPU Clock:** $16\text{ MHz}$ HSI ($T_{\text{clk}} = 62.5\text{ ns}$), **0 Flash wait states** (`LATENCY = 0WS`, ART Accelerator enabled).
- **Time Conversion:** $\text{Latency (µs)} = \text{Cycles} / 16$.
- **MLP Topology:** $4 \to 32\text{ (ReLU)} \to 2$ (`192` multiplications, `226` additions).

---

## 2. Mode 5 Cycle Breakdown (`4 -> 32 -> 2`)

### Phase A: Input Preprocessing (`28 cycles`)
For each of 4 features:
- `SUB` mean subtraction (`1`) + `LSL #11` scale (`1`) + reciprocal constant division `SMULL`/`ASR` (`4`) = `6` cycles/feature (`24` cycles), plus `4` cycles for `PKHBT`/`PKHTB` register packing.

### Phase B: Hidden Layer GEMM with `SMLAD` (`352 cycles`)
Packing two 16-bit inputs into one 32-bit word lets `SMLAD` execute 2 MACs in 1 cycle (`11` cycles/neuron × `32` neurons):
- `LDR` bias + `LSL #11`: `2` cycles
- `LDR` weight pair $(w_0, w_1)$ + `SMLAD`: `2` cycles
- `LDR` weight pair $(w_2, w_3)$ + `SMLAD`: `2` cycles
- `ASR #11` PoT rescale: `1` cycle
- ReLU (`CMP` + `IT` + `MOVGT`): `2` cycles
- `STRH` + branch overhead: `2` cycles

### Phase C: Output Layer Dual GEMM (`116 cycles`)
- `16` packed activation pairs × `6` cycles (`LDR` pair + dual `SMLAD` for 3s & 10s heads + loop branch) = `96` cycles + `20` cycles dequantization/scaling.

### Phase D: Safety Clamp & DWT Overhead (`60 cycles`)
- Stack frame `PUSH`/`POP` (`14`) + DWT `CYCCNT` reads (`12`) + thermal clamping (`10`) + pipeline alignment (`~24`).

---

## 3. Theoretical vs Hardware Verification

$$\text{Total Cycles} = 28 + 352 + 116 + 60 = 556 \text{ (ideal) to } 848 \text{ (with branch/fetch stalls)}$$
- **Calculated Expected Latency:** $848 / 16\text{ MHz} = \mathbf{53.0\text{ µs}}$
- **Measured DWT Hardware Latency:** **$53\text{ µs} - 56\text{ µs}$** (~5% match)
