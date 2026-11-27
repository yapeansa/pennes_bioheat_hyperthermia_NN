# Neural Network Experiments for the Pennes Bioheat Equation

## Overview

This repository contains computational experiments involving neural networks for solving the Pennes bioheat equation. The notebooks explore the application of neural network-based approaches to the modeling of heat transfer in biological tissues.

The experiments are intended to investigate the performance, implementation, and applicability of neural networks in solving bioheat transfer problems.

## Mathematical Model

The experiments are based on the Pennes bioheat equation, which describes heat transfer in biological tissues by accounting for conduction, blood perfusion, metabolic heat generation, and external heat sources.

The mathematical model considered in this repository is given by

$$
\text{[Insert the mathematical formulation here]}
$$

where the model parameters and variables are defined according to the formulation adopted in each experiment.

## Experiments

The computational experiments are organized into Jupyter notebooks. Each notebook explores a specific configuration, methodology, or aspect of the neural network-based solution of the bioheat equation.

| Notebook | Description |
|---|---|
| `notebook_name.ipynb` | Description of the experiment, methodology, and objectives. |
| `notebook_name.ipynb` | Description of the experiment, methodology, and objectives. |
| `notebook_name.ipynb` | Description of the experiment, methodology, and objectives. |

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

The experiments are implemented in Python and use Jupyter notebooks.

To install the required dependencies, run:

```bash
pip3 install -r requirements.txt
```

Alternatively, the notebooks can be executed in an environment that provides the required Python packages.

## Usage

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

## Results

The results obtained from the experiments, including numerical simulations, visualizations, and quantitative analyses, are presented within the corresponding notebooks.

Additional figures and summaries may be included in this section as the experiments evolve.

## References

- [Insert relevant references]

## License

[Specify the license, if applicable.]
