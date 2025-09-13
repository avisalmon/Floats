# FloatingPoint: Advanced Floating-Point Arithmetic Library

[![Python](https://img.shields.io/badge/python-3.8+-blue.svg)](https://www.python.org/downloads/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![GitHub](https://img.shields.io/github/stars/yourusername/FloatingPoint?style=social)](https://github.com/yourusername/FloatingPoint)

A comprehensive Python library for floating-point arithmetic operations, format analysis, and hardware simulation. Supports IEEE-754 (FP32, FP16, FP64), BF16, FP8, and custom formats with PyTorch integration and interactive web tools.

## 🚀 Quick Start

### Installation

```bash
# Install from GitHub (recommended for latest features)
pip install git+https://github.com/yourusername/FloatingPoint.git

# Install from PyPI (when published)
pip install floatingpoint
```

### Basic Usage

```python
import fplib

# Create floating-point values
a = fplib.FP32(3.14159)
b = fplib.BF16(2.71828)

# Inspect binary representation
print(a.binary)  # "0 01111111 10010010000111111011011"
print(a.components)  # {'sign': 0, 'exponent': 127, 'mantissa': 4194304}

# Arithmetic operations with different rounding modes
engine = fplib.ArithmeticEngine(rounding=fplib.RoundingMode.TOWARD_ZERO)
result = engine.add(a, b.to_fp32())

# Compare with PyTorch
comparison = fplib.compare_with_pytorch('add', 3.14159, 2.71828)
print(f"Difference: {comparison['absolute_error']}")
```

## 📦 Package Features

- **🎯 Multiple Formats**: IEEE-754 (FP32, FP16, FP64), BF16, FP8 (E4M3, E5M2)
- **⚙️ Configurable Arithmetic**: Custom rounding modes, FTZ support
- **🔗 PyTorch Integration**: Validation and comparison tools
- **🌐 Interactive Web Interface**: Visualizers and educational tools
- **🔧 Hardware Simulation**: FPU behavior modeling
- **📚 Educational Content**: Step-by-step operation visualization

## 🌐 Web Interface

Launch the interactive web interface:

```bash
# After installation
fplib-web

# Or run directly
python -m fplib.web
```

Visit `http://localhost:8000` for:

- Bit layout visualizers
- Format comparison tools
- Precision analysis
- Hardware cost calculators

## 📖 Documentation

- **[API Reference](docs/api.md)**: Complete function documentation
- **[Format Guide](docs/formats.md)**: Floating-point format explanations
- **[Tutorials](docs/tutorials/)**: Step-by-step guides
- **[Examples](examples/)**: Usage examples and demos

## 🛠️ Development

```bash
# Clone repository
git clone https://github.com/yourusername/FloatingPoint.git
cd FloatingPoint

# Install in development mode
pip install -e .

# Install development dependencies
pip install -e .[dev]

# Run tests
pytest

# Run web interface in development
python -m fplib.web --debug
```

## 📁 Project Structure

```text
FloatingPoint/
├── fplib/                  # Main package
│   ├── __init__.py        # Core floating-point library
│   ├── pytorch_bridge.py  # PyTorch integration
│   ├── web/              # Web interface
│   └── cli/              # Command-line tools
├── examples/             # Usage examples
├── docs/                 # Documentation
├── tests/               # Test suite
├── verilog/             # Hardware modules (bonus)
├── setup.py             # Package configuration
├── pyproject.toml       # Modern Python packaging
└── README.md           # This file
```

## 🎓 Use Cases

- **🔬 Research**: Precision analysis and format comparison
- **🎓 Education**: Learning computer arithmetic and hardware design
- **⚡ Hardware Design**: FPU optimization and verification
- **🤖 Machine Learning**: Mixed-precision training strategies
- **📊 Numerical Analysis**: Understanding floating-point behavior

## 🤝 Contributing

Contributions welcome! See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

## � License

MIT License - see [LICENSE](LICENSE) file for details.

## 🌟 Citation

If you use this library in research, please cite:

```bibtex
@software{floatingpoint2025,
  title={FloatingPoint: Advanced Floating-Point Arithmetic Library},
  author={Your Name},
  year={2025},
  url={https://github.com/yourusername/FloatingPoint}
}
```

---

*Making floating-point arithmetic accessible, visual, and practical.*