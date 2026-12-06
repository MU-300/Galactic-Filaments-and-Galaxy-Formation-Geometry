# Solar Position in the Projection Source and Phase-Shift Absorption via $`A_4`$ Hopf Rewind
# 射影元における太陽の位置と $`A_4`$ ホップ・リワインドによる位相ズレの吸収

**Author:** Moriaki Mizuno (MU-300) 
**License:** CC0 1.0 Universal (Public Domain) 
**Parent Monograph:** [*Principal Ideal Cosmology*](https://mu-300.github.io/Principal-Ideal-Cosmology-EN/) / [『単項イデアルによる数理モデル宇宙論』](https://mu-300.github.io/Principal-Ideal-Cosmology/) 
**Related Whitepapers:** [`Solar-System-Orthogonal-Projection-Architecture`](https://github.com/MU-300/Solar-System-Orthogonal-Projection-Architecture) / [`Discrete-Asteroid-Belt-Kirkwood-Gaps`](https://github.com/MU-300/Discrete-Asteroid-Belt-Kirkwood-Gaps) / [`Solar-System-A4-Zero-Residue-Root-Diagram`](https://github.com/MU-300/Solar-System-A4-Zero-Residue-Root-Diagram)

---

## Abstract / 要旨

**English:** 
This whitepaper formulates the algebraic positioning of the Solar System inside the galactic projection source and the discrete mechanism by which accumulated cyclic phase shifts are absorbed without metric parameters. Located at the polar-ring orthogonal ejection transition (the galactic outer nozzle), the solar domain occupies a balanced orthogonal regime ( $`P_1 \approx P_2`$, $` P_1 + P_2 = 1 `$) with weak Hopf-bundle constraint, distinct from extreme $` P_2 `$-tilted axial inversions such as the Uranian system. Within this balanced regime, incommensurate cyclic phase residues generated across discrete frame steps $` C_n `$ are absorbed through tetrahedral $` A_4 `$ rewind operations synchronized with the $` C_{720} = 24 \times 30 `$ hierarchy (24-cell base lock $` \times `$ $` E_8 `$ Coxeter number $` 30 `$), resetting net phase residue strictly to zero at each $` 240 `$-step $` E_8 `$ root checkpoint ($` n = 240, 480, 720`$).

**日本語：** 
本白書は、銀河の射影元（projection source）における太陽系の代数的配置と、離散フレームステップの進行に伴い蓄積する位相ズレ（位相差）を計量なしで吸収するメカニズムを定式化する。銀河外縁ノズル（ポーラーリング遷移・直交排出軸の境界）に位置する太陽領域は、天王星系のような極端な $`P_2 `$ 傾斜・軸反転とは異なり、ホップ束の拘束が緩やかな $` P_1 `$–$` P_2 `$ 均衡レジーム（$` P_1 \approx P_2, \; P_1 + P_2 = 1 `$ ）を占める。この均衡領域において、離散フレームレート $` C_n `$ 上で生じる非通約的な位相残差は、$` C_{720} = 24 \times 30 `$ 階層（正24胞体基本ロック $` \times `$ $` E_8 `$ コクセター数 $` 30 `$ ）に同期した正四面体 $` A_4 `$ リワインド操作によって吸収され、$` 240 `$ ステップごとの $` E_8 `$ ルートチェックポイント（$` n = 240, 480, 720`$ ）で正味位相残差が厳密にゼロへリセットされる。

---

## 1. Axiom of Metric-Free Projection Positioning / 計量なき射影配置の公理

* **Exclusion of Stellar Size & Distance Metrics:** Stellar radius, mass, and galactic kpc distances are excluded from the axioms. The structural regime of a stellar system is determined strictly by its orthogonal projection ratio $`(P_1, P_2) `$ in the projection source and its discrete phase-lock order in $` C_n`$.
* **Polar-Ring / Orthogonal Ejection Nozzle:** At the transition boundary where core $`P_1 `$ binding yields to orthogonal $` P_2 `$ ejection, the projection weights cross at equilibrium ($` P_1 = P_2 = 0.5`$), creating a low-torsion Hopf window.
* **天体サイズ・距離計量の排除：** 恒星の半径・質量や銀河中心からの距離（kpc）といった人間定義の計量は公理から排除される。恒星系の構造レジームは、射影元における直交射影比 $`(P_1, P_2) `$ と $` C_n`$ における離散位相ロック次数のみによって規定される。
* **ポーラーリング／直交排出ノズル：** コアの $`P_1 `$ 束縛が直交する $` P_2 `$ 排出へと切り替わる遷移境界では、射影重みが均衡点（$` P_1 = P_2 = 0.5`$ ）で交差し、ねじれ拘束の弱いホップ窓が形成される。

---

## 2. Why $`A_4 `$ Rewind Operates Instead of $` F_4 `$ or $` D_4 `$ / なぜ $` F_4 `$ や $` D_4 `$ ではなく $` A_4`$ リワインドなのか

| Algebraic Group | Order / Vertices | Structural Role in the Solar Frame | Phase-Absorption Capability |
| :--- | :---: | :--- | :--- |
| $`A_4 `$ (Tetrahedral / 5-cell) | $` 12 `$ chiral / $` 5 `$ vertices | Minimal odd-order prime lock ($` C_3 \times C_4`$ shear) | **Active Rewind Seed:** Absorbs asymmetric phase drift without over-locking |
| $`D_4 `$ (Triality / 24-cell core) | $` 24 `$ roots | 3-fold generation symmetry ($` 8_v, 8_s, 8_c`$) | Rigid triality lock; freezes degrees of freedom rather than absorbing drift |
| $`F_4 `$ (Full 24-cell) | $` 48 `$ roots | Global $` P_1 + P_2 = 1`$ container boundary | Static outer frame; defines the boundary rather than the internal rewind gear |

---

## 3. Synchronization of $`A_4 `$ Rewind over $` C_{720} = 24 \times 30 `$ / $` C_{720} = 24 \times 30 `$ 階層における $` A_4`$ リワインド同期

The fundamental solar cycle $`C_{720}`$ decomposes into two complementary algebraic factorizations:

1. **Base Lock $`\times `$ Coxeter Number ( $` 24 \times 30 = 720`$ ):** 
   Each 24-step Hurwitz unit cycle performs a local $`A_4 `$ phase rewind that damps raw cyclic drift $` \Delta\phi_{\mathrm{raw}} `$, while 30 such blocks complete one full $` E_8 `$ Coxeter period ($` h = 30`$).
2. **Triple $`E_8 `$ Root Cycle ( $` 240 \times 3 = 720`$ ):** 
   Every 240 steps ( $`10`$ blocks of $` 24 `$), the net phase residue locks onto the $` 240 `$ roots of $` E_8 `$ and resets strictly to zero ($` \Delta\phi = 0 `$), closing a three-cycle super-period at $` n = 720`$.

---

## 4. Discrete Simulation & Visual Proof (300-DPI) / 離散シミュレーションと可視化証明

![Solar Position in Projection Source and Phase-Shift Absorption](solar_projection_source_phase_absorption.png)

* **Top Panel:** Orthogonal projection weights $`(P_1, P_2) `$ across the galactic outer ejection nozzle transition $` s \in [0, 1] `$, pinpointing the Solar balanced regime at $` P_1 = P_2 = 0.5`$.
* **Bottom Panel:** Suppression of unabsorbed cyclic phase drift (grey) into bounded rewind-absorbed phase residue (blue) across $`C_{720} `$, resetting strictly to zero at the $` 240, 480, `$ and $` 720 `$ $` E_8`$ root checkpoints.
* **上段パネル：** 銀河外縁排出ノズル遷移 $`s \in [0, 1] `$ における直交射影重み $` (P_1, P_2) `$。太陽領域は $` P_1 = P_2 = 0.5`$ の均衡点に位置する。
* **下段パネル：** $`C_{720} `$ ステップ全体にわたる未吸収位相ドリフト（灰色）と、$` A_4 `$ リワインドによって吸収・抑制された正味位相残差（青色）。$` 240, 480, 720 `$ の $` E_8`$ ルートチェックポイントで位相残差が厳密にゼロへリセットされる。

---

## License / ライセンス
Dedicated to the public domain under **CC0 1.0 Universal (CC0 1.0)**.
