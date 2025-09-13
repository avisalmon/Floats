# Contributing to FloatingPoint

We welcome contributions to the FloatingPoint library! This document provides guidelines for contributing.

## Development Setup

1. **Fork and Clone**
   ```bash
   git clone https://github.com/yourusername/FloatingPoint.git
   cd FloatingPoint
   ```

2. **Set up Development Environment**
   ```bash
   python -m venv env
   source env/bin/activate  # On Windows: .\env\Scripts\activate
   pip install -e .[dev]
   ```

3. **Run Tests**
   ```bash
   pytest
   pytest --cov=fplib  # With coverage
   ```

## Code Style

- **Formatting**: Use `black` for code formatting
- **Linting**: Use `flake8` for linting
- **Type Hints**: Use type annotations (checked with `mypy`)
- **Documentation**: Use docstrings for all public functions

```bash
# Format code
black fplib/

# Check linting
flake8 fplib/

# Type checking
mypy fplib/
```

## Testing

- Write tests for all new functionality
- Maintain high test coverage (>90%)
- Test edge cases and special values
- Include PyTorch comparison tests where applicable

## Pull Request Process

1. Create a feature branch from `main`
2. Make your changes with tests
3. Ensure all tests pass
4. Update documentation if needed
5. Submit a pull request with clear description

## Areas for Contribution

- **New Formats**: Implement additional floating-point formats
- **Optimization**: Performance improvements
- **Visualization**: Enhanced web interface features
- **Documentation**: Tutorials and examples
- **Hardware**: Verilog modules and verification

## Questions?

Open an issue for questions or discussions about contributions.