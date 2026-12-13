# traffic-light-mod6-counter
# Digital Electronics Capstone: Two-Road Traffic-Light Controller & Mod-6 Synchronous Counter

**Author:** Gurusaran  
**Course:** Digital Electronics — TiEEdu  
**Full Design Document:** [Traffic_Light_Controller_Mod6_Counter_Design_Doc.pdf](./Traffic_Light_Controller_Mod6_Counter_Design_Doc.pdf)

---

## Project Overview

This repository contains the end-to-end digital logic design for two sequential circuits:
1. **Two-Road Traffic-Light Controller (Moore FSM)** using 2 positive-edge-triggered D Flip-Flops.
2. **Mod-6 Synchronous Counter ($N = 6$)** using 3 synchronous D Flip-Flops, terminal-count ($TC$) logic, and self-correction proofs.

---

## Part 1: Two-Road Traffic-Light Controller (Moore FSM)

### State Assignment & Outputs
* **Input ($X$):** Traffic sensor / phase timer done (`1` = advance phase, `0` = hold green).
* **Outputs:** `GA, YA, RA` (Main Road A) and `GB, YB, RB` (Side Road B).

| State | Binary ($Q_1 Q_0$) | Road A ($G_A Y_A R_A$) | Road B ($G_B Y_B R_B$) | Description |
| :--- | :---: | :---: | :---: | :--- |
| **$S_0$** | `00` | `1 0 0` (Green) | `0 0 1` (Red) | Main Road A flows; Side Road B waits |
| **$S_1$** | `01` | `0 1 0` (Yellow) | `0 0 1` (Red) | Road A clears intersection (1 clock cycle) |
| **$S_2$** | `10` | `0 0 1` (Red) | `1 0 0` (Green) | Side Road B flows; Main Road A waits |
| **$S_3$** | `11` | `0 0 1` (Red) | `0 1 0` (Yellow) | Road B clears intersection (1 clock cycle) |

### Minimized Boolean Equations
* **Next-State Logic:**
  * $D_1 = Q_1 \oplus Q_0$
  * $D_0 = \overline{Q_0} \cdot X$
* **Moore Output Logic:**
  * $G_A = \overline{Q_1}\overline{Q_0}, \quad Y_A = \overline{Q_1}Q_0, \quad R_A = Q_1$
  * $G_B = Q_1\overline{Q_0}, \quad Y_B = Q_1Q_0, \quad R_B = \overline{Q_1}$

---

## Part 2: Mod-6 Synchronous Counter ($N = 6$)

### Counting Sequence & Minimized Logic
Counts `000` $\rightarrow$ `001` $\rightarrow$ `010` $\rightarrow$ `011` $\rightarrow$ `100` $\rightarrow$ `101` $\rightarrow$ `000` with unused states `110` and `111` treated as Don't-Cares (`X`):

* $D_2 = Q_2\overline{Q_0} + Q_1Q_0$
* $D_1 = \overline{Q_2}(Q_1 \oplus Q_0)$
* $D_0 = \overline{Q_0}$
* **Terminal Count:** $TC = Q_2\overline{Q_1}Q_0$ (asserted HIGH at state `101` = 5)

### Wrap-Around & Self-Correction Verification
* **Wrap-Around (`101` $\rightarrow$ `000`):** At state `101`, $D_2=0, D_1=0, D_0=0$, resetting synchronously to `000` on the next rising clock edge.
* **Lock-Out Recovery:**
  * From unused state `110` (6) $\rightarrow$ transitions to `101` (5) in 1 cycle.
  * From unused state `111` (7) $\rightarrow$ transitions to `100` (4) in 1 cycle.

---

## Part 3: Reflection — Why Moore Over Mealy?

A **Moore FSM** is safer and more reliable than a Mealy FSM for traffic signal control because outputs depend **strictly on the synchronized present state** rather than instantaneous external inputs. In a Mealy machine, asynchronous sensor noise or contact bounce on input $X$ propagates directly to the signal lamps mid-cycle, risking brief flickers or conflicting green signals. Registering state changes on the clock edge isolates the lamps from input glitches and ensures stable light phases.
