# Universe — Physics & Cellular Automata on Jupyter

Interactive Jupyter notebooks exploring **Newtonian Mechanics**, **General Relativity**, **Scale Relativity** (Laurent Nottale), **black holes & holography**, **log-periodic scaling laws**, and **Cellular Automata** (Quantum Cellular Automata, Lenia, Conway's Game of Life, and dynamic fractal-graph automata).

Every notebook is self-contained, rendered with embedded figures and animations directly viewable on GitHub, and designed to be read sequentially or explored independently.

---

## 1. `ScaleRelativity/` — Gravity, Fractal Spacetime, Crises & Black Holes

A progressive 8-notebook series (plus companion exercises) starting from a single concrete benchmark — **a $1\text{ kg}$ mass dropped from rest at height $y_0 = 1\text{ m}$ above Earth** — and expanding into scale geometry, log-periodic crises, and holographic / fractal black holes.

| # | Notebook | Focus & Key Results |
|---|---|---|
| **01** | [01_newton_free_fall.ipynb](ScaleRelativity/01_newton_free_fall.ipynb) | **Newtonian Mechanics:** Free fall via gravitational force $F = -mg$, analytical and numerical trajectories ($t_{\text{fall}} \approx 0.4516\text{ s}$), energy conservation. |
| **02** | [02_einstein_free_fall.ipynb](ScaleRelativity/02_einstein_free_fall.ipynb) | **General Relativity:** The same $1\text{ m}$ free fall derived from curved spacetime, the Schwarzschild metric, gravitational time dilation ($\Delta\alpha \approx 1.09 \times 10^{-16}$), and geodesic motion. |
| **03** | [03_scale_relativity_free_fall.ipynb](ScaleRelativity/03_scale_relativity_free_fall.ipynb) | **Scale Relativity:** Free fall from non-differentiable fractal geodesics ($D_F = 2$), complex velocity $\mathcal{V}$, Schrödinger-type dynamics, 3D Void vs. Earth geodesic symmetry, complex-phase path summation, and an interactive scale-regime explorer ($\mathcal{D}$). |
| **04** | [04_parameter_D_and_scale_evolution.ipynb](ScaleRelativity/04_parameter_D_and_scale_evolution.ipynb) | **The Parameter $\mathcal{D}$:** Origin of $\mathcal{D} = \hbar/(2m)$ in quantum mechanics vs. macroscopic gravitational $\mathcal{D}_g = GM/(2w_0)$, scale transitions, and comparison across physical regimes. |
| **05** | [05_motion_relativity_vs_scale_relativity.ipynb](ScaleRelativity/05_motion_relativity_vs_scale_relativity.ipynb) | **Motion Relativity vs. Scale Relativity:** Structural parallel between Einstein's Special/General Relativity (adding time $t$ and speed limit $c$) and Nottale's Scale Relativity (adding resolution $\ln\varepsilon$ and invariant scale limits $\ell_P$ and $\mathbb{L}$). |
| **06** | [06_general_scale_relativity.ipynb](ScaleRelativity/06_general_scale_relativity.ipynb) | **General Scale Relativity:** Curved scale-space, zoom acceleration, coupling between spacetime and scale geometry, and comparison with Kurt Gödel's rotating spacetime critique. |
| **07** | [07_crisis.ipynb](ScaleRelativity/07_crisis.ipynb) | **Log-Periodic Crises Across Scales:** Discrete scale invariance $T_n = T_c + (T_0 - T_c)\,g^{-n}$ tested with Monte-Carlo Student-$t$ calibration across biological evolution, human ontogeny, Moore's Law / Dennard scaling, and socio-economic history toward the ~2080 horizon. |
| **08** | [08_Space_time_black_hole.ipynb](ScaleRelativity/08_Space_time_black_hole.ipynb) | **Black Holes, Holography & Fractal Horizons:** Compares Classical GR, Bekenstein–Hawking / 't Hooft holography, Rovelli–Vidotto Planck stars, El Naschie transfinite tiling, Barrow fractal horizons, and Nottale's Special Scale Relativity across Planck mini black holes, galactic-center giants (Sgr A\*, M87\*, TON 618, Phoenix A), and the cosmic Dark Energy horizon ($\mathbb{L} = \Lambda^{-1/2}$), including log & linear internal density profiles and Planck pressure. |
| **Ex 01** | [Exercice_01_fractal_generator.ipynb](ScaleRelativity/Exercice_01_fractal_generator.ipynb) | **Exercise 01 — Fractal Curve Generators via Complex Structural Constants:** Implements Nottale's complex-plane IFS generator $\Delta Z_j = r_j e^{i\theta_j}$ and Moran dimension $D_F$ for von Koch, Minkowski, Peano–Nottale ($D_F = 2$), asymmetric, and Cesàro curves, verifying scale divergence $\mathcal{L}(\varepsilon) \propto (1/\varepsilon)^{D_F - 1}$. |

---

## 2. `CellAutomata/` — Path, Smooth & Dynamic-Graph Cellular Automata

Two complementary sub-collections connecting classic cellular automata to local wave propagation, optical/gravitational refraction, and evolving graph geometry.

### `CellAutomata/pathautomaton/` — Physics & Fractal-Path Automata

| # | Notebook | Focus & Key Results |
|---|---|---|
| **01** | [01_complexphaseautomata.ipynb](CellAutomata/pathautomaton/01_complexphaseautomata.ipynb) | **Dirac-Checkerboard & 2D Brick-Wall QCA:** Strictly local unitary Quantum Cellular Automaton where a localized wavepacket falls along $y(t) = y_0 - \frac{1}{2}g_0 t^2$ with no $F = ma$ equation — driven solely by nearest-neighbor shifts, a local phase gradient, and unitary coin mixing. |
| **02** | [02_clockrateautomata.ipynb](CellAutomata/pathautomaton/02_clockrateautomata.ipynb) | **Clock-Rate Gradient & Lenia Smooth CA:** Side-by-side comparison of a non-conservative Lenia *Orbium* soliton (loaded from [orbium.npy](CellAutomata/pathautomaton/orbium.npy)) and a conservative 2D wave CA bending downward across a spatial clock-rate / wave-speed gradient per Snell's law. |
| **03** | [03_dynfractalautomata.ipynb](CellAutomata/pathautomaton/03_dynfractalautomata.ipynb) | **Dynamic Fractal-Graph Automaton:** Evolving-topology network automata (using `netomaton`), length-weighted graph warping from $y_0 = 1.00\text{ m}$ to the ground, phase-wave propagation on warped graphs, and a Wolfram Physics hypergraph rewrite model. |

### `CellAutomata/Simple_lifegame/` — Conway's Game of Life & Lenia Foundations

| Notebook | Focus |
|---|---|
| [simple_lifegame.ipynb](CellAutomata/Simple_lifegame/simple_lifegame.ipynb) | **Conway's Game of Life (`B3/S23`):** Vectorized 2D convolution (`scipy.signal.convolve2d`), 3D spacetime stack `(x, y, t)`, and animated evolution. |
| [conv_lenia.ipynb](CellAutomata/Simple_lifegame/conv_lenia.ipynb) | **Convolution & Lenia:** Introductory continuous cellular automaton tutorial adapted from Bert Wang-Chak Chan's [Lenia](https://github.com/Chakazul/Lenia), illustrating ring kernels and smooth growth mappings. |

---

## Visual Highlights

| 2D Brick-Wall QCA Free Fall (`pathautomaton/01`) | Conway's Game of Life (`Simple_lifegame`) |
| :---: | :---: |
| ![2D Brick-Wall QCA Free Fall](CellAutomata/pathautomaton/2d_brickwall_fall.gif) | ![Conway's Game of Life](CellAutomata/Simple_lifegame/simple_lifegame.gif) |

---

## Running Locally

All notebooks run on Python 3 with standard scientific libraries:

```bash
conda create -n universe python=3.12 numpy scipy matplotlib pillow networkx msgpack-python jupyter
conda activate universe
jupyter lab
```

> **Note for [03_dynfractalautomata.ipynb](CellAutomata/pathautomaton/03_dynfractalautomata.ipynb):** The Wolfram Physics hypergraph section uses the open-source [`netomaton`](https://github.com/lantunes/netomaton) library (`pip install netomaton` or a local clone in `CellAutomata/netomaton/`).

---

## Key International References

- **Einstein, A.** (1915). *Die Feldgleichungen der Gravitation*. Sitzungsberichte der Königlich Preußischen Akademie der Wissenschaften, 844–847.
- **Nottale, L.** (2011). *Scale Relativity and Fractal Space-Time: A New Approach to Unifying Relativity and Quantum Mechanics*. Imperial College Press. (`doi:10.1142/p752`)
- **Chaline, J., Nottale, L., & Grou, P.** (1999). L'arbre de la vie a-t-il une structure fractale ? *C. R. Acad. Sci. Paris – Series IIA*, 328(10), 717–726. (`doi:10.1016/S1251-8050(99)80182-7`)
- **Cash, R., Chaline, J., Nottale, L., & Grou, P.** (2002). Développement humain et loi d'échelle. *C. R. Biologies*, 325(5), 585–590. (`doi:10.1016/S1631-0691(02)01469-5`)
- **Sornette, D.** (1998). Discrete-scale invariance and complex dimensions. *Physics Reports*, 297(5), 239–270. (`doi:10.1016/S0370-1573(97)00076-8`)
- **'t Hooft, G.** (1993). Dimensional reduction in quantum gravity. *arXiv:gr-qc/9310026*.
- **El Naschie, M. S.** (2006). Fractal black holes and information. *Chaos, Solitons & Fractals*, 29(1), 23–35. (`doi:10.1016/j.chaos.2005.11.079`)
- **Rovelli, C., & Vidotto, F.** (2014). Planck stars. *Int. J. Mod. Phys. D*, 23(12), 1442026. (`arXiv:1401.6562`)
- **Barrow, J. D.** (2020). The area of a rough black hole. *Physics Letters B*, 808, 135643. (`doi:10.1016/j.physletb.2020.135643`)
- **Feynman, R. P., & Hibbs, A. R.** (1965). *Quantum Mechanics and Path Integrals*. McGraw-Hill.
- **Chan, B. W.-C.** (2019). Lenia: Biology of Artificial Life. *Complex Systems*, 28(3), 251–286. (`doi:10.25088/ComplexSystems.28.3.251`)
