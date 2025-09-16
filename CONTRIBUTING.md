# Contributing to 42Hub

Thank you for your interest in contributing to 42Hub, the collection of tools designed to help students of École 42! This guide will help you understand how to contribute effectively to the project.

## Table of Contents

- [Getting Started](#getting-started)
- [Ways to Contribute](#ways-to-contribute)
- [Development Setup](#development-setup)
- [Contribution Workflow](#contribution-workflow)
- [Code Guidelines](#code-guidelines)
- [API Design Guidelines](#api-design-guidelines)
- [Documentation Guidelines](#documentation-guidelines)
- [Testing Requirements](#testing-requirements)
- [Pull Request Process](#pull-request-process)
- [Community and Communication](#community-and-communication)
- [Getting Help](#getting-help)

## Getting Started

Before contributing, please:

1. Read our [Code of Conduct](CODE_OF_CONDUCT.MD)
2. Review the [Governance](GOVERNANCE.md) document to understand project structure
3. Check existing [issues](https://github.com/cliftontoaster-reid/42hub/issues) and [pull requests](https://github.com/cliftontoaster-reid/42hub/pulls) to avoid duplication
4. Join our community discussions to introduce yourself and ask questions

## Ways to Contribute

We welcome various types of contributions:

### 🐛 Bug Reports

Help us improve 42Hub by reporting bugs:

- Search existing issues first to avoid duplicates
- Use the bug report template (if available)
- Include clear steps to reproduce the issue
- Provide relevant system information and tool versions
- Include sample code or configuration when possible

### 💡 Feature Requests

Suggest new features or improvements:

- Open an issue with a detailed description
- Explain the use case and benefits
- Consider backward compatibility implications
- Be open to community discussion and feedback

### 📝 Documentation

Improve our documentation:

- Fix typos, grammar, or unclear explanations
- Add examples and use cases
- Update outdated information
- Translate documentation (if applicable)

### 🔧 Code Contributions

Contribute to the tool implementation:

- Rust libraries and crates
- Calendar automation features
- API integration improvements
- CLI tools and utilities
- Testing frameworks
- Build and development tools

### 🧪 Testing

Help ensure tool reliability:

- Write unit tests for new features
- Add integration tests for API interactions
- Improve test coverage
- Report test failures in different environments

## Development Setup

### Prerequisites

- [Rust](https://rustup.rs/) 1.85 or later
- Git for version control
- Your preferred development environment

### Setting up the Repository

1. **Fork the repository** on GitHub
2. **Clone your fork**:

   ```bash
   git clone https://github.com/your-username/42hub.git
   cd 42hub
   ```

3. **Add upstream remote**:

   ```bash
   git remote add upstream https://github.com/cliftontoaster-reid/42hub.git
   ```

4. **Install dependencies** (if any):

   ```bash
   cargo build
   ```

### Keeping Your Fork Updated

```bash
git fetch upstream
git checkout main
git merge upstream/main
git push origin main
```

## Contribution Workflow

### 1. Plan Your Contribution

- **Small changes**: Feel free to submit directly
- **Medium changes**: Open an issue first to discuss
- **Large changes**: Engage with maintainers and TSC early

### 2. Create a Feature Branch

```bash
git checkout -b feature/your-feature-name
# or
git checkout -b fix/bug-description
```

### 3. Make Your Changes

- Follow our [code guidelines](#code-guidelines)
- Write or update tests as needed
- Update documentation if necessary
- Commit changes with clear messages

### 4. Test Your Changes

- Run existing tests to ensure nothing is broken
- Add tests for your changes
- Verify compatibility with existing functionality
- Test edge cases and error conditions

### 5. Submit a Pull Request

- Push your branch to your fork
- Open a pull request against the main repository
- Fill out the pull request template
- Address review feedback promptly

## Code Guidelines

### General Principles

- **Clarity over cleverness**: Write code that's easy to understand
- **Consistency**: Follow existing patterns and Rust conventions
- **Documentation**: Comment complex logic and API decisions
- **Backward compatibility**: Avoid breaking changes when possible

### Rust Code Guidelines

```rust
// Good: Clear naming and documentation
/// Represents a user profile from the 42 API
pub struct UserProfile {
    /// Unique identifier for the user
    pub user_id: i64,
    
    /// Display name (max 100 characters)
    pub display_name: String,
    
    /// Optional profile settings
    pub settings: Option<ProfileSettings>,
}
```

- Use clear, descriptive struct and function names
- Document public APIs with rustdoc comments
- Follow Rust naming conventions (snake_case for functions/variables, PascalCase for types)
- Use appropriate visibility modifiers

### Commit Message Format

```text
type(scope): brief description

Detailed explanation of the change, including:
- What was changed and why
- Any breaking changes
- Related issue numbers

Closes #123
```

Types: `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`

## API Design Guidelines

### Design Principles

1. **Simplicity**: Keep the APIs as simple as possible
2. **Extensibility**: Design for future evolution
3. **Efficiency**: Optimize for common use cases
4. **Clarity**: Make intentions clear through naming and structure

### Versioning Strategy

- Follow semantic versioning for crate releases
- Use careful API design for backward compatibility
- Document migration paths for breaking changes
- Consider deprecation periods for removed features

### API Design

```rust
// Good: Well-structured API
/// Configuration for calendar automation
pub struct CalendarConfig {
    /// User credentials for 42 API
    pub credentials: ApiCredentials,
    
    /// Calendar service configuration
    pub calendar: CalendarService,
    
    /// Sync parameters
    pub sync_params: SyncParameters,
    
    /// Optional advanced settings
    pub advanced: Option<AdvancedSettings>,
}
```

## Documentation Guidelines

### What to Document

- **API documentation**: Purpose, parameters, and usage examples
- **API changes**: Migration guides and compatibility notes
- **Design decisions**: Rationale behind implementation choices
- **Examples**: Real-world usage scenarios for École 42 students

### Documentation Style

- Use clear, concise language
- Include code examples
- Provide context and use cases
- Keep documentation up-to-date with code changes

## Testing Requirements

### Test Categories

1. **Unit Tests**: Test individual functions and modules
2. **Integration Tests**: Test API interactions and workflows
3. **Compatibility Tests**: Ensure API backward compatibility
4. **Performance Tests**: Verify efficiency and resource usage

### Test Guidelines

- Write tests for new features and bug fixes
- Include edge cases and error conditions
- Use descriptive test names
- Ensure tests are deterministic and reliable
- Follow established testing patterns in the project

## Pull Request Process

### Before Submitting

- [ ] Tests pass locally (`cargo test`)
- [ ] Code follows style guidelines (`cargo fmt` and `cargo clippy`)
- [ ] Documentation is updated
- [ ] Commit messages are clear
- [ ] Branch is up-to-date with main

### Review Process

1. **Automated Checks**: CI/CD pipeline runs `cargo test`, `cargo clippy`, and `cargo fmt`
2. **Maintainer Review**: At least one maintainer approves changes
3. **TSC Review**: Required for major API changes and new tools
4. **Community Feedback**: Open for community input during review

### Addressing Feedback

- Respond to comments promptly and professionally
- Make requested changes in additional commits
- Discuss disagreements constructively
- Update the PR description if scope changes

## Community and Communication

### Communication Channels

- **GitHub Issues**: Bug reports, feature requests, and discussions
- **Pull Requests**: Code reviews and technical discussions
- **Project Meetings**: Regular community calls (schedule TBD)

### Community Guidelines

- Be respectful and professional in all interactions
- Follow our [Code of Conduct](CODE_OF_CONDUCT.md)
- Help newcomers get started
- Share knowledge and best practices

### Becoming a Maintainer

Maintainers are promoted from active contributors based on:

- Consistent, high-quality contributions
- Understanding of the tools and project goals
- Positive community interactions
- Demonstrated commitment to the project

To be considered:

1. Make several meaningful contributions
2. Engage constructively in discussions
3. Help other contributors
4. Express interest to the TSC

## Getting Help

### Where to Get Help

- **GitHub Issues**: For bugs and feature discussions
- **Documentation**: Check existing docs and examples
- **Community**: Engage with other contributors
- **Maintainers**: Reach out for technical guidance

### Asking Good Questions

- Search existing issues and documentation first
- Provide clear context and examples
- Include relevant error messages and logs
- Be specific about what you're trying to achieve

## Recognition

We value all contributions to 42Hub! Contributors are recognized through:

- Acknowledgment in release notes
- Contributor listings in project documentation
- Opportunities for increased project involvement

## Project Roadmap

Stay informed about project direction:

- Check the project's issue tracker for planned features
- Participate in community discussions about priorities
- Review TSC meeting notes and decisions

---

## Licence

By contributing to 42Hub, you agree that your contributions will be licensed under the same licence as the project (LGPL v3.0 for libraries, AGPL v3.0 for applications).

---

**Thank you for contributing to 42Hub!**

Happy coding, 42 students! 🚀

---

*This document is a living guide and may be updated as the project evolves. Please check back regularly for updates, and don't hesitate to suggest improvements.*
