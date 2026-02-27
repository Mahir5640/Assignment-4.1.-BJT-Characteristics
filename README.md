# BJT Characteristics Simulation (2N2222)

## 1. Circuit Schematic
The simulation uses a 2N2222 NPN transistor in a common-emitter configuration. The base is driven by a current source ($I_1$), and the collector is connected to a 10V DC supply ($V_1$).

![Schematic](./Screenshots/schematic.png)

## 2. Transfer Characteristics ($I_C$ vs $I_B$)
Using the SPICE directive `.dc I1 0 1m 1u`, we swept the base current from 0 to 1mA.

### Current Gain ($\beta$) Analysis
The current gain was calculated using the trace expression `Ic(Q1)/I(I1)`.

| $I_B$ (Base Current) | $I_C$ (Collector Current) | Calculated $\beta$ |
| :--- | :--- | :--- |
| 0.1 mA | ~18.2 mA | ~182 |
| 0.5 mA | ~86.5 mA | ~173 |
| 1.0 mA | ~162.0 mA | ~162 |

**Observation on Linearity:**
The relationship $I_C \approx \beta I_B$ is **not perfectly linear**. As seen in the $\beta$ trace, the gain changes depending on the magnitude of the current. It typically peaks at moderate currents and drops at higher currents due to high-level injection effects in the transistor base.

## 3. Output Characteristics ($I_C$ vs $V_{CE}$)
Using the command `.dc V1 0 10 0.1 I1 0 200u 50u`, we generated the family of curves for different base currents.

![Output Curves](./Screenshots/output_characteristics.png)

### Discussion: Active vs. Saturation
* **Active Region:** Where $V_{CE} > 0.3V$. Here, $I_C$ is relatively flat, meaning the transistor acts as a constant current source controlled by $I_B$.
* **Saturation Region:** Where $V_{CE} < 0.3V$. The collector-base junction becomes forward-biased, and $I_C$ drops rapidly regardless of $I_B$.

## 4. Part B Questions
**What is the role of $V_1 = 10V$?**
$V_1$ maintains the collector-base junction in a reverse-biased state. This is required for the transistor to stay in the **Forward Active** region and provide linear amplification.

**What happens if $V_{CE}$ is very small?**
The transistor enters **Saturation**. In this state, the collector current is no longer defined by $\beta I_B$, but is instead limited by the external voltage and load. The transistor acts more like a closed switch with a small voltage drop.