# Neural Network Model of Hyperthermia Cancer Treatment with a Nodal-Informed Dimensionality Reduction Strategy

## Overview

This repository contains computational experiments involving neural networks for solving the Pennes bioheat equation with a new approach for dimensionality reduction of neural network output focusing on physical regions of interest. The notebooks explore the application of neural network-based approaches to the modeling of heat transfer in biological tissues.

## Mathematical Model

The experiments are based on the Pennes bioheat equation, which describes heat transfer in biological tissues by accounting for conduction, blood perfusion, metabolic heat generation, and external heat sources.

The one-dimensional Pennes' bioheat model for the context of microwave hyperthermia cancer treatment is given by the following equation:

$$
\begin{cases}
&-\dfrac{\partial^{2}u(x)}{\partial x^{2}} + \lambda\,u(x) = q_{0}\,e^{-x/L}, \ 0 \leq x \leq x_d, \\
&u(0) = T_s, \ u(x_{d}) = T_{d},
\end{cases}
$$

Here, $x$ is the depth (with $x = 0$ at the skin surface), $u = u' - T_{0}$ is the tissue temperature relative to the arterial blood temperature $T_{0}$, where $u'$ is the tissue temperature, $T_{e}$ is the temperature outside the skin, and $u_{p}(x)$ is the initial temperature profile. The parameters are $\mu = \rho\,C_{p}/k$, where $\rho$, $C_{p}$ and $k$ are the density, specific heat and thermal conductivity of the tissue, and $\lambda = V_{s}/k$, where $V_{s}$ is the product of blood flow rate, mass density and specific heat. The source term is $q_{0} = P_{0}/(kL)$, where $P_{0}$ is the microwave power absorbed per unit surface area and the parameter $L$ characterizes the penetration depth of microwave energy into the tissue and determines the spatial decay rate of the heat source. Finally, $\alpha = h_{c}/k$ describes the surface cooling in the boundary condition, where $h_{c}$ is the heat transfer coefficient for radiative and convective cooling. Also, $x_{d}$ is a specific depth from the skin surface. The simple Dirichlet boundary conditions $T_s$ and $T_d$ can be used because the analytical solution is given as follows:

$$
u(x) = \dfrac{q_0}{\lambda - 1/L^{2}}\{ e^{-x/L} - \dfrac{1/L + \alpha}{\sqrt{\lambda} + \alpha}\,e^{-\sqrt{\lambda}\,x} \} + \dfrac{\alpha\,(T_e - T_0)}{\alpha + \sqrt{\lambda}}\,e^{-\sqrt{\lambda}\,x}.
$$

The two-dimensional Pennes' bioheat model for the context of local hyperthermia cancer treatment using magnetic nanoparticles is given by the following equation:

$$
\begin{cases}
        \nabla\cdot(k\nabla u(\vec{x})) + \omega_{b}\rho_{b}c_{b}(T_{a} - u(\vec{x})) + Q_{m}(\vec{x}) + Q_{r}(\vec{x}) = 0, \ \ \vec{x} \in \Omega, \\
        u(\vec{x}) = T_{D}, \ \ \ \ \ \ \vec{x} \in \partial\Omega_{D}, \\
        \nabla u(\vec{x})\cdot\boldsymbol{\vec{n}} = 0, \ \ \vec{x} \in \partial\Omega_{N}.
\end{cases}
$$

Here, $\Omega$ is the spatial domain (the tissue), with Dirichlet and Neumann conditions applied on the boundary portions $\partial\Omega_{D}$ and $\partial\Omega_{N}$, respectively. The variable $u$ is the tissue temperature and $T_{a}$ is the arterial blood temperature. The parameters $\rho$, $c$ and $k$ are the density, specific heat and thermal conductivity of the tissue, and $\rho_{b}$, $c_{b}$ and $\omega_{b}$ are the blood density, blood specific heat and blood perfusion rate, respectively. The term $Q_{m}$ is the metabolic heat generation. The SAR heat source, considering $n$ injection points of magnetic nanoparticles, is $Q_{r}(\vec{x}, t) = \sum_{i = 1}^{n} A\,e^{-r_{i}(\vec{x})^{2}/r^{2}_{0, i}}$, where $A$ is the peak volumetric heat generation rate, $r_{i}$ is the Euclidean distance from the $i$-th injection site, and $r_{0, i}$ is the effective heating radius around it.

where the model parameters and variables are defined according to the formulation adopted in each experiment.

## Experiments

The computational experiments are organized into Jupyter notebooks. Each notebook explores a specific configuration, methodology, or aspect of the neural network-based solution of the bioheat equation.

| Notebook | Description |
|---|---|
| `femnn_hybrid_bioheat_1d.ipynb` | Application of the FEM-NN hybrid baseline model in full tissue domain using the one-dimensional Pennes' bioheat equation for subsequent comparison with the proposed nodal-informed dimensionality reduction. |
| `nodal_informed_bioheat_1d.ipynb` | Application of the proposed nodal-informed dimensionality reduction focusing on tumoral region of interest. |
| `femnn_hybrid_bioheat_2D.ipynb` | Application of the baseline FEM-NN hybrid approach in a high dimension Pennes' bioheat model of hyperthermia cancer treatment for comparison with the nodal-informed dimensionality reduction. |
| `nodal_informed_bioheat_2D.ipynb` | Application of the proposed nodal-informed dimensionality reduction focusing on tumoral region of interest. |

## Repository Structure

```text
.
├── figures
├── notebooks
│   ├── microwave_hyperthermia
│   │   ├── femnn_hybrid_bioheat_1d.ipynb
│   │   └── nodal_informed_bioheat_1d.ipynb
│   └── nanoparticles_hyperthemia
│       ├── femnn_hybrid_bioheat_2D.ipynb
│       └── nodal_informed_bioheat_2D.ipynb
├── README.md
├── requirements.txt
└── run_fenicsx.sh
```

## Installation

The experiments are implemented in Python and use Jupyter notebooks in a google colaboratory environment with a Tesla T4 GPU and a Xeon processor. Note that it is necessary to install the FEniCSx library on google colab for use in jupyter notebooks.

Alternatively, the notebooks can be executed in an environment that provides the required Python packages as described below.

## Usage

Although all experiments were perfomed in a google colaboratory environment, it is worth noting that the experiments were also performed locally with a GPU NVIDIA RTX 5060 and a processor Ryzen 7 5700G. 

1. Clone the repository:

   ```bash
   git clone https://github.com/yapeansa/pennes_bioheat_hyperthermia_NN.git
   ```

2. Navigate to the repository directory:

   ```bash
   cd pennes_bioheat_hyperthermia_NN
   ```

3. Install the dependencies:

   ```bash
   pip install -r requirements.txt
   sudo chmod +x run_fenicsx.sh
   ./run_fenicsx.sh
   ```

4. Open and run the notebooks using Jupyter Notebook, JupyterLab, or another compatible environment.

<!-- ## Results

The results obtained from the experiments, including numerical simulations, visualizations, and quantitative analyses, are presented within the corresponding notebooks.

Additional figures and summaries may be included in this section as the experiments evolve. -->

## References

[1] Hyuna Sung, Adalberto M Filho, Mathieu Laversanne, Jacques Ferlay, Rebecca L Siegel,
Isabelle Soerjomataram, Ahmedin Jemal, and Freddie Bray. Global cancer statistics 2024:
Globocan estimates of incidence and mortality worldwide for 34 cancers in 186 countries. CA:
A Cancer Journal for Clinicians, 76(4):e70090, 2026.

[2] Katrina F Chu and Damian Edward Dupuy. Thermal ablation of tumours: biological
mechanisms and advances in therapy. Nature Reviews Cancer, 14:199–208, 2014.

[3] Christopher Brace. Thermal tumor ablation in clinical use. IEEE Pulse, 2:28–38, 09 2011.

[4] R F Reis, F S Loureiro, and M Lobosco. A parallel 2d numerical simulation of tumor cells
necrosis by local hyperthermia. Journal of Physics: Conference Series, 490(1):012138, mar
2014.

[5] Gustavo Resende Fatigate, Rafael Felipe Coelho Neves, Marcelo Lobosco, and Ruy Freitas
Reis. Tissue damage control algorithm for hyperthermia based cancer treatments. In Derek
Groen, Clélia de Mulatier, Maciej Paszynski, Valeria V. Krzhizhanovskaya, Jack J. Dongarra,
and Peter M. A. Sloot, editors, Computational Science – ICCS 2022, pages 514–525, Cham,
1.    Springer International Publishing.

[6] Gustavo Resende Fatigate, Marcelo Lobosco, and Ruy Freitas Reis. A 3d approach using a
control algorithm to minimize the effects on the healthy tissue in the hyperthermia for cancer
treatment. Entropy, 25, 2023.

[7] An In-Vivo Experimental Study of Temperature Elevations in Animal Tissue During Magnetic
Nanoparticle Hyperthermia, volume ASME 2008 Summer Bioengineering Conference, Parts A
and B of Summer Bioengineering Conference, 06 2008.

[8] Harry H. Pennes. Analysis of tissue and arterial blood temperatures in the resting human
forearm. Journal of Applied Physiology, 1(2):93–122, 1948. PMID: 18887578.

[9] Maziar Raissi, Paris Perdikaris, and George Em Karniadakis. Physics informed deep learning
(part i): Data-driven solutions of nonlinear partial differential equations, 2017.

[10] Rishith Ellath Meethal, Birgit Obst, Mohamed Khalil, Aditya Ghantasala, Anoop Kodakkal,
Kai-Uwe Bletzinger, and Roland Wüchner. Finite element method-enhanced neural network
for forward and inverse problems, 2022.

[11] K. R. Foster, H. N. Kritikos, and H. P. Schwan. Effect of surface cooling and blood flow on the
microwave heating of tissue. IEEE Transactions on Biomedical Engineering,
BME-25(3):313–316, 1978.

[12] Hongyun Wang, Wesley Burgei, and Hong Zhou. Analytical solution of one-dimensional
pennes’ bioheat equation. Open Physics, 18:1084–1092, 12 2020.

[13] Igor A. Baratta, Joseph P. Dean, Jørgen S. Dokken, Michal Habera, Jack S. Hale, Chris N.
Richardson, Marie E. Rognes, Matthew W. Scroggs, Nathan Sime, and Garth N. Wells.
DOLFINx: the next generation FEniCS problem solving environment. preprint, 2023.

[14] Matthew W. Scroggs, Igor A. Baratta, Chris N. Richardson, and Garth N. Wells. Basix: a
runtime finite element basis evaluation library. Journal of Open Source Software, 7(73):3982,
2022.

[15] Martin S. Alnaes, Anders Logg, Kristian B. Ølgaard, Marie E. Rognes, and Garth N. Wells.
Unified form language: A domain-specific language for weak formulations of partial differential
equations. ACM Transactions on Mathematical Software, 40, 2014.

[16] Aditi S. Krishnapriyan, Amir Gholami, Shandian Zhe, Robert M. Kirby, and Michael W.
Mahoney. Characterizing possible failure modes in physics-informed neural networks, 2021.

[17] Haralambos N. Kritikos and Herman P. Schwan. Hot spots generated in conducting spheres by
electromagnetic waves and biological implications. IEEE Transactions on Biomedical
Engineering, BME-19(1):53–58, 1972.
