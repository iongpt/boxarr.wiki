# Contributing to Boxarr

Thank you for your interest in contributing to Boxarr! We welcome contributions from the community and are grateful for any help you can provide.

## 🎯 Ways to Contribute

### Code Contributions
- **Bug fixes** - Help us squash bugs
- **New features** - Implement requested features
- **Performance improvements** - Make Boxarr faster
- **Code refactoring** - Improve code quality
- **Test coverage** - Add missing tests

### Non-Code Contributions
- **Documentation** - Improve guides and API docs
- **Bug reports** - Report issues you encounter
- **Feature requests** - Suggest new capabilities
- **Translations** - Help internationalize Boxarr
- **Community support** - Help others in discussions

## 📋 Before You Start

### Check Existing Work
1. Review [open issues](https://github.com/iongpt/boxarr/issues)
2. Check [pull requests](https://github.com/iongpt/boxarr/pulls)
3. Read [discussions](https://github.com/iongpt/boxarr/discussions)
4. Search closed issues for context

### Discuss Major Changes
For significant changes:
1. Open an issue first
2. Describe your proposal
3. Wait for maintainer feedback
4. Proceed once approved

## 🚀 Development Setup

### Prerequisites
- Python 3.10 or higher
- Git
- Docker (optional, for testing)

### Local Development

1. **Fork and Clone**
   ```bash
   git clone git@github.com:YOUR_USERNAME/boxarr.git
   cd boxarr
   ```

2. **Create Virtual Environment**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install Dependencies**
   ```bash
   pip install -r requirements.txt
   pip install -r requirements-dev.txt
   ```

4. **Install Pre-commit Hooks**
   ```bash
   pre-commit install
   ```

5. **Run Development Server**
   ```bash
   python -m src.main --dev
   ```

## 💻 Making Changes

### Code Contributions

1. **Create Feature Branch**
   ```bash
   git checkout -b feature/your-feature-name
   # or
   git checkout -b fix/issue-number
   ```

2. **Write Your Code**
   - Follow existing code style
   - Add docstrings to functions
   - Keep functions focused and small
   - Use type hints where appropriate

3. **Write Tests**
   ```bash
   # Add tests in tests/ directory
   pytest tests/test_your_feature.py
   ```

4. **Run All Checks**
   ```bash
   # Format code
   black src/ tests/
   
   # Sort imports
   isort src/ tests/
   
   # Lint code
   flake8 src/ tests/
   
   # Type checking
   mypy src/
   
   # Run all tests
   pytest
   ```

5. **Update Documentation**
   - Update README if needed
   - Add docstrings
   - Update wiki pages if applicable
   - Add examples for new features

6. **Commit Your Changes**
   ```bash
   git add .
   git commit -m "type: descriptive message"
   ```

   Commit types:
   - `feat:` New feature
   - `fix:` Bug fix
   - `docs:` Documentation changes
   - `style:` Code style changes
   - `refactor:` Code refactoring
   - `test:` Test additions/changes
   - `chore:` Maintenance tasks

7. **Push and Create PR**
   ```bash
   git push origin feature/your-feature-name
   ```
   Then create a pull request on GitHub.

## ✅ Pull Request Guidelines

### PR Title Format
```
type: Brief description (fixes #123)
```

### PR Description Template
```markdown
## Description
Brief description of changes

## Type of Change
- [ ] Bug fix
- [ ] New feature
- [ ] Breaking change
- [ ] Documentation update

## Testing
- [ ] Tests pass locally
- [ ] New tests added
- [ ] Manual testing completed

## Checklist
- [ ] Code follows style guidelines
- [ ] Self-review completed
- [ ] Documentation updated
- [ ] No new warnings
```

### Review Criteria
Your PR will be reviewed for:

- **Functionality correctness** - Does it work as intended?
- **Code style compliance** - Follows project conventions
- **Test coverage** - Adequate test coverage
- **Performance impact** - No unnecessary overhead
- **Security implications** - No vulnerabilities introduced
- **Documentation completeness** - Clear and updated docs
- **Breaking changes** - Properly communicated
- **Dependencies** - Justified and minimal

## 🧪 Testing Guidelines

### Running Tests
```bash
# Run all tests
pytest

# Run with coverage
pytest --cov=src --cov-report=html

# Run specific test file
pytest tests/test_api.py

# Run with verbose output
pytest -v
```

### Writing Tests
- Test file names: `test_*.py`
- Test function names: `test_*`
- Use fixtures for common setups
- Mock external dependencies
- Test edge cases
- Aim for 80%+ coverage

### Test Structure
```python
def test_feature_description():
    # Arrange
    setup_test_data()
    
    # Act
    result = function_under_test()
    
    # Assert
    assert result == expected_value
```

## 📝 Documentation Standards

### Code Documentation
- All functions need docstrings
- Use Google-style docstrings
- Include type hints
- Add usage examples for complex functions

Example:
```python
def calculate_score(value: int, multiplier: float = 1.0) -> float:
    """Calculate score based on value and multiplier.
    
    Args:
        value: Base value for calculation
        multiplier: Score multiplier (default: 1.0)
        
    Returns:
        Calculated score as float
        
    Example:
        >>> calculate_score(10, 1.5)
        15.0
    """
    return value * multiplier
```

### Wiki Documentation
- Use clear, concise language
- Include code examples
- Add screenshots where helpful
- Keep navigation intuitive
- Update table of contents

## 🎨 Code Style Guidelines

### Python Style
- Follow PEP 8
- Use Black for formatting
- Line length: 88 characters
- Use meaningful variable names
- Prefer clarity over cleverness

### JavaScript/Frontend
- Use consistent indentation (2 spaces)
- Semicolons required
- Use const/let, avoid var
- Meaningful function and variable names
- Vanilla JS only — no frameworks

### General Principles
- **DRY** - Don't Repeat Yourself
- **KISS** - Keep It Simple, Stupid
- **YAGNI** - You Aren't Gonna Need It
- **SOLID** - Object-oriented design principles
- **Clean Code** - Readable and maintainable

## 🤝 Community Standards

### Code of Conduct
- **Be respectful and constructive** - Treat everyone with respect
- **Follow the code of conduct** - Read and follow our CoC
- **Help others learn** - Share knowledge generously
- **Share knowledge** - Document your learnings
- **Report issues clearly** - Provide reproduction steps
- **Be patient** - Remember we're all volunteers
- **Accept feedback gracefully** - PRs may need changes
- **Give credit** - Acknowledge others' contributions

### Communication Guidelines
- Use clear, professional language
- Be specific about problems
- Provide context and examples
- Search before asking
- Stay on topic
- Be patient with responses

## 🐛 Reporting Issues

### Good Bug Report
```markdown
**Description**
Clear description of the bug

**To Reproduce**
1. Go to '...'
2. Click on '...'
3. Scroll down to '...'
4. See error

**Expected Behavior**
What should happen

**Screenshots**
If applicable

**Environment**
- OS: [e.g., Ubuntu 22.04]
- Docker version: [if applicable]
- Boxarr version: [e.g., 1.2.3]
- Browser: [if applicable]

**Logs**
```
Relevant log output
```
```

### Good Feature Request
```markdown
**Problem**
What problem does this solve?

**Solution**
How would you like it to work?

**Alternatives**
Other solutions you've considered

**Additional Context**
Any other relevant information
```

## 🚢 Release Process

### Version Numbering
We use semantic versioning (MAJOR.MINOR.PATCH):
- **MAJOR** - Breaking changes
- **MINOR** - New features, backward compatible
- **PATCH** - Bug fixes, backward compatible

### Release Checklist
1. Update version in `__version__.py`
2. Update CHANGELOG.md
3. Create release branch
4. Run full test suite
5. Build Docker images
6. Create GitHub release
7. Update documentation

## 📚 Learning Resources

### Project Structure
```
boxarr/
├── src/           # Source code
│   ├── api/       # API endpoints (FastAPI routes)
│   ├── core/      # Core functionality (scraper, matcher, scheduler)
│   ├── utils/     # Utilities (config, logger)
│   └── web/       # Frontend assets
│       ├── templates/  # Jinja2 HTML templates
│       └── static/     # CSS/JS files
├── tests/         # Test files
└── config/        # Runtime configuration
```

### Key Technologies
- **Backend**: FastAPI, Python 3.10+
- **Frontend**: Vanilla JS, Jinja2 templates
- **Data Storage**: JSON files
- **API Client**: httpx
- **Testing**: pytest
- **Containerization**: Docker

### Helpful Commands
```bash
# Update dependencies
pip install -U -r requirements.txt

# Generate requirements
pip freeze > requirements.txt

# Clean Python cache
find . -type d -name __pycache__ -exec rm -r {} +

# Build Docker image
docker build -t boxarr:dev .

# Run Docker container
docker run -p 8888:8888 boxarr:dev
```

## 🏆 Recognition

### Contributors
All contributors are recognized in:
- GitHub contributors page
- Release notes
- Special thanks section

### First-Time Contributors
We especially welcome first-time contributors! Look for issues labeled:
- `good first issue`
- `help wanted`
- `documentation`

## 🆘 Getting Help

### Where to Ask
- **Development questions**: [GitHub Discussions](https://github.com/iongpt/boxarr/discussions)
- **Bug reports**: [GitHub Issues](https://github.com/iongpt/boxarr/issues)
- **Security issues**: Email security@boxarr.dev (coming soon)

### Response Times
- Issues: 1-3 days
- PRs: 2-5 days
- Security: < 24 hours

## 📜 License

By contributing, you agree that your contributions will be licensed under the GPL v3 License.

---

Thank you for contributing to Boxarr! Your efforts help make this project better for everyone. 🎬

[← FAQ](FAQ) | [Home](Home)