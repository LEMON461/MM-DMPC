# MM-DMPC: Market Maker-Based Distributed Model Predictive Control for Residential Energy Storage

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![MATLAB](https://img.shields.io/badge/MATLAB-R2018b+-blue.svg)](https://www.mathworks.com/products/matlab.html)

## Overview

This repository contains the MATLAB implementation of the **Market Maker-based Distributed Model Predictive Control (MM-DMPC)** algorithm for coordinating residential energy storage systems in smart grids.

**Paper**: Wang, K., & Zhang, H. (2024). "Market Maker-Based Distributed Model Predictive Control for Residential Energy Storage: A Communication-Robust Approach." *Applied Energy* (Submitted).

### Key Features

- ✅ **Linear Complexity**: O(N) computational scaling for large communities
- ✅ **Near-Optimal Performance**: Achieves 97% of centralized optimal coordination
- ✅ **Communication-Robust**: Maintains effectiveness under packet loss and delays
- ✅ **Fast Convergence**: 52% faster than baseline distributed methods
- ✅ **Real-World Validated**: Tested with 6-month Singapore household data

### Performance Highlights

- **10-11%** peak-to-peak load reduction
- **12-15%** electricity cost savings
- **8-12 iterations** to convergence
- Robust under **20% packet loss** and **20-step communication intervals**

---

## Quick Start

### Requirements

- MATLAB R2018b or later
- Optimization Toolbox (required for `fmincon`)
- ~2GB RAM minimum
- ~1GB disk space for results

### Installation

```bash
# Clone the repository
git clone https://github.com/your-username/MM-DMPC.git
cd MM-DMPC

# Open MATLAB and navigate to the src/ folder
cd src
```

### Run Quick Test (~10 minutes)

```matlab
% Test basic functionality - generates Figure 3 and Figure 7
main_script
```

### Run Complete Simulation (~40-60 minutes)

```matlab
% Generate all 7 paper figures
main_script_complete
```

---

## Algorithm Overview

MM-DMPC coordinates distributed residential energy storage through a virtual market maker mechanism:

1. **Market Maker** broadcasts dynamic price signals based on aggregate imbalance
2. **Households** solve local MPC optimization responding to price signals
3. **Adaptive Gradient** updates prices with momentum acceleration
4. **Event-Triggered Communication** reduces message traffic by 60%

```
┌─────────────────────────────────────────────────┐
│          Virtual Market Maker                   │
│  (Price Signal Coordination)                    │
└────┬────────────────────────────────────────┬───┘
     │ Price λ(k)              Price λ(k)     │
     ▼                                         ▼
┌─────────────┐                         ┌─────────────┐
│ Household 1 │  ◄──────────────────►   │ Household N │
│   MPC       │   Event-triggered       │   MPC       │
│ Optimizer   │   Communication         │ Optimizer   │
└─────────────┘                         └─────────────┘
     │                                         │
     └────────── Battery Control ──────────────┘
```

---

## Repository Structure

```
MM-DMPC/
│
├── src/                          # Source code
│   ├── main_script.m            # Quick test (10 min)
│   ├── main_script_complete.m   # Full simulation (60 min)
│   ├── RES_Battery.m            # Battery model
│   │
│   ├── 1_algorithms/            # Core algorithms (3 files)
│   │   ├── centralized_mpc_solver.m
│   │   ├── mm_distributed_mpc_solver.m
│   │   └── mpc_solvers.m
│   │
│   ├── 2_functions/             # Utility functions (29 files)
│   │   ├── run_all_controllers.m
│   │   ├── run_prediction_robustness_test.m
│   │   ├── generate_demand_profiles.m
│   │   └── ...
│   │
│   ├── 3_data/                  # Parameter configuration
│   │   └── init_parameters.m
│   │
│   └── 5_plotting/              # Plotting functions (13 files)
│       ├── plot_household_summary.m        # Figure 3
│       ├── plot_robustness_comparison.m    # Figure 4-5
│       ├── create_performance_radar_chart.m # Figure 6
│       └── plot_price_ratio_summary.m      # Figure 7
│
├── examples/                     # Example outputs
│   └── figures/                 # Sample result figures
│
├── docs/                        # Documentation
│   ├── USAGE.md                # Detailed usage guide
│   └── FAQ.md                  # Frequently asked questions
│
└── README.md                   # This file
```

---

## Results

The algorithm generates 7 figures corresponding to the paper:

| Figure | Description | Key Result |
|--------|-------------|------------|
| **Figure 3** | Scalability performance | Linear O(N) scaling confirmed |
| **Figure 4** | Robustness (10 households) | Stable under 50% forecast error |
| **Figure 5** | Robustness (15 households) | Graceful degradation |
| **Figure 6** | Performance radar chart | Multi-dimensional comparison |
| **Figure 7** | Economic analysis | 15-18% cost savings |

### Example Output

After running `main_script_complete`, results are saved in `results/` folder:

- `household_summary.png` - Figure 3
- `robustness_comparison_10.png` - Figure 4
- `robustness_comparison_15.png` - Figure 5
- `performance_radar_chart.png` - Figure 6
- `price_ratio_summary.png` - Figure 7

---

## Algorithms Implemented

The code includes 4 control algorithms for comparison:

1. **Simple Controller**: Rule-based control (baseline)
2. **Centralized MPC**: Global optimization (performance upper bound)
3. **Decentralized MPC**: Independent optimization (privacy-preserving)
4. **MM Distributed MPC**: Market maker coordination (proposed)

### Algorithm Comparison

| Algorithm | Complexity | Performance | Privacy | Scalability |
|-----------|-----------|-------------|---------|-------------|
| Simple | O(N) | Poor | ✓ | ✓ |
| Centralized | O(N³) | Optimal | ✗ | ✗ |
| Decentralized | O(N) | Fair | ✓ | ✓ |
| **MM-DMPC** | **O(N)** | **97% optimal** | **✓** | **✓** |

---

## Key Parameters

Default configuration in `3_data/init_parameters.m`:

```matlab
% Battery System
Battery capacity:     2.0 kWh
Power limits:         ±1.0 kW
Efficiency:           95% (charge/discharge)
SOC range:            10%-90%

% MPC Control
Prediction horizon:   24 steps (12 hours)
Time step:            0.5 hours
Solver:               fmincon (SQP method)

% MM-DMPC Specific
Price update step:    α = 0.02
Max iterations:       5
Momentum coefficient: β = 0.7
```

---

## Usage Examples

### Example 1: Quick Functionality Test

```matlab
% Run basic test
main_script

% Expected output: Figure 3 and Figure 7 in results/
% Runtime: ~10 minutes
```

### Example 2: Generate All Paper Figures

```matlab
% Run complete simulation
main_script_complete

% Expected output: All 7 figures in results/
% Runtime: ~40-60 minutes
```

### Example 3: Modify Parameters

```matlab
% Edit parameters
edit 3_data/init_parameters.m

% Change battery capacity to 5 kWh
params.battery.capacity = 5.0;  % kWh

% Run simulation
main_script_complete
```

---

## Documentation

- **[Usage Guide](docs/USAGE.md)** - Detailed usage instructions
- **[FAQ](docs/FAQ.md)** - Frequently asked questions
- **Paper** - Full algorithm description and validation

---

## Citation

If you use this code in your research, please cite:

```bibtex
@article{wang2024mmdmpc,
  title={Market Maker-Based Distributed Model Predictive Control for Residential Energy Storage: A Communication-Robust Approach},
  author={Wang, Kaiyuan and Zhang, Hengxu},
  journal={Applied Energy},
  year={2024},
  note={Submitted}
}
```

---

## Version History

- **v1.0.0** (2024-03) - Initial release
  - Fast version implementation
  - 4 control algorithms
  - 7 paper figures
  - Complete documentation

---

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

### MIT License Summary

- ✓ Commercial use
- ✓ Modification
- ✓ Distribution
- ✓ Private use

---

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

### How to Contribute

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## Contact

**Kaiyuan Wang**
- Email: [your email]
- Affiliation: Nanyang Technological University, Singapore

**Hengxu Zhang** (Corresponding Author)
- Email: zhanghx@sdu.edu.cn
- Affiliation: Shandong University, China

---

## Acknowledgments

This research is supported by:
- [Your funding source]
- [Other acknowledgments]

---

## Troubleshooting

### Common Issues

**Q: "Undefined function 'fmincon'"**
- Solution: Install MATLAB Optimization Toolbox

**Q: "Out of memory"**
- Solution: Reduce number of households or use Fast version

**Q: "Results folder not created"**
- Solution: Check write permissions in MATLAB path

For more troubleshooting, see [FAQ](docs/FAQ.md)

---

## Related Projects

- [Project 1] - Description
- [Project 2] - Description

---

## Star History

If you find this project useful, please consider giving it a ⭐!

---

**Last Updated**: March 2024
