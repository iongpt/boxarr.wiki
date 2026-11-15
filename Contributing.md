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
- Node.js (optional; the JavaScript tests are skipped without it)

### Local Development

1. **Fork and Clone**
   ```bash
   git clone git@github.com:YOUR_USERNAME/boxarr.git
   cd boxarr
   ```

2. **Create Virtual Environment**
   ```bash
   python -m venv venv
   source venv/bin/activate
   ```

3. **Install Dependencies**
   ```bash
   pip install -r requirements.txt
   pip install isort "bandit[toml]"
   ```
   `requirements.txt` includes pytest, Black, Flake8 and MyPy. CI installs isort and Bandit separately, as above.

4. **Run Development Server**
   ```bash
   BOXARR_DATA_DIRECTORY=./config python -m src.main
   ```
   Open http://localhost:8888 to finish setup. Add `--log-level DEBUG` for more output. Set `BOXARR_DATA_DIRECTORY` as shown so the settings (`local.yaml`), logs and weekly data stay in `./config`. Without it, the bundled `config/default.yaml` sets the data directory to `/config`.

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
   # Add tests in tests/unit/ or tests/integration/
   pytest tests/unit/test_your_feature.py
   ```

4. **Run All Checks**

   These are the checks CI fails on:
   ```bash
   # Format code
   black src/ tests/
   
   # Sort imports
   isort src/ tests/
   
   # Lint code
   flake8 src/ tests/ --select=E9,F63,F7,F82
   
   # Type checking
   mypy src/ --ignore-missing-imports --no-strict-optional
   
   # Security scan
   bandit -r src/ --severity-level medium --skip B104,B608
   
   # Run all tests
   pytest
   ```
   Plain `flake8 src/ tests/` and `mypy src/` report findings that CI does not block on.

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
type: Brief description
```
Use the same commit types as above. Link issues in the description (`Fixes #123`), not in the title.

### PR Description Template
GitHub fills the description from `.github/pull_request_template.md`. Fill in its sections: Summary, Type of Change, Related Issues, Changes Made, Testing, Configuration Impact, Documentation Updates, Deployment Notes and Checklist.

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
pytest tests/unit/test_matcher.py

# Run with verbose output
pytest -v
```

### Writing Tests
- Test file names: `test_*.py`
- Test function names: `test_*`
- Use fixtures for common setups
- Mock external dependencies
- Test edge cases
- Cover the behaviour you change (CI reports coverage but sets no minimum)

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
- Link new pages from the Quick Links on [Home](Home)

## 🎨 Code Style Guidelines

### Python Style
- Follow PEP 8
- Use Black for formatting
- Line length: 88 characters
- Use meaningful variable names
- Prefer clarity over cleverness

### JavaScript/Frontend
- Indent with 4 spaces
- End statements with semicolons
- Use const/let, avoid var. Exception: `iso-week.js` and `update-result.js` stay ES5 (`var`) because the unit tests also run them under Node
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

A new issue offers the Bug Report and Feature Request templates from `.github/ISSUE_TEMPLATE/`. Fill in their sections; the examples below show what a useful report contains.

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
- Boxarr version: [e.g., 2.2.0, shown next to the logo]
- Radarr version: [e.g., 5.x]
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
1. Add a `## [X.Y.Z] - YYYY-MM-DD` section to `CHANGELOG.md` (Keep a Changelog format), moving any `[Unreleased]` entries into it, then commit it (`git add CHANGELOG.md && git commit -m "docs: update CHANGELOG for vX.Y.Z"`). `scripts/release` stops if the working tree has uncommitted changes
2. Run the full test suite (a tag push does not run CI)
3. Bump the version in `pyproject.toml` and in both fallbacks in `src/version.py`. `scripts/release vX.Y.Z` makes these edits, commits them, pushes the branch and pushes an annotated `vX.Y.Z` tag
4. The `v*` tag starts the CD workflow. It builds `linux/amd64` and `linux/arm64` images, pushes them to `ghcr.io/iongpt/boxarr`, and creates the GitHub release from that version's `CHANGELOG.md` section
5. Update documentation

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
├── tests/         # Test files (unit/, integration/, fixtures/)
├── scripts/       # Release and helper scripts
└── config/        # Bundled default.yaml; data directory when BOXARR_DATA_DIRECTORY=./config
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

# Clean Python cache
find . -type d -name __pycache__ -exec rm -r {} +

# Build Docker image
docker build -t boxarr:dev .

# Run Docker container
docker run -p 8888:8888 boxarr:dev
```

The requirement files are kept by hand, so do not regenerate them with `pip freeze`. The Docker image installs only `requirements-prod.txt`: add a new runtime dependency there, to `requirements.txt` and to `pyproject.toml`.

## 🏆 Recognition

### Contributors
All contributors are recognized in:
- GitHub contributors page
- Release notes

### First-Time Contributors
We especially welcome first-time contributors! Look for issues labeled:
- `good first issue`
- `help wanted`
- `documentation`

## 🆘 Getting Help

### Where to Ask
- **Development questions**: [GitHub Discussions](https://github.com/iongpt/boxarr/discussions)
- **Bug reports**: [GitHub Issues](https://github.com/iongpt/boxarr/issues)

### Response Times
There are no set response times. Issues and PRs are answered as maintainer time allows.

## 📜 License

By contributing, you agree that your contributions will be licensed under the GPL v3 License.

---

Thank you for contributing to Boxarr! Your efforts help make this project better for everyone. 🎬

[← FAQ](FAQ) | [Home](Home)