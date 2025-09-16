# 42Hub

[![Rust](https://img.shields.io/badge/rust-1.85%2B-orange)](https://www.rust-lang.org/)
[![Licence: LGPL v3](https://img.shields.io/badge/Licence-LGPL%20v3-blue.svg)](https://www.gnu.org/licenses/lgpl-3.0)
[![Licence: AGPL v3](https://img.shields.io/badge/Licence-AGPL%20v3-blue.svg)](https://www.gnu.org/licenses/agpl-3.0)
[![Build Status](https://img.shields.io/github/actions/workflow/status/cliftontoaster-reid/42hub/ci.yml)](https://github.com/cliftontoaster-reid/42hub/actions)
[![codecov](https://codecov.io/gh/cliftontoaster-reid/42hub/branch/main/graph/badge.svg)](https://codecov.io/gh/cliftontoaster-reid/42hub)

42Hub is a collection of tools designed to help students of the renowned "École 42" coding school by automating repetitive and time-consuming tasks. Built with Rust for performance and reliability.

## 🚀 Features

### Current Features

- **School 42 API Wrapper** (`crates/school42`): A Rust library for interacting with the 42 API

### Planned Features

- **42 Calendar**: A service that automatically fetches and adds important dates to your personal calendar:
  - Subscribed events
  - Project deadlines
  - Exam dates
  - Peer evaluations
  - Campus events

## 📦 Installation

### Prerequisites

- [Rust](https://rustup.rs/) 1.85 or later
- A 42 API application (get credentials from [42's intra](https://profile.intra.42.fr/oauth/applications))

### Building from Source

1. Clone the repository:

   ```bash
   git clone https://github.com/cliftontoaster-reid/42hub.git
   cd 42hub
   ```

2. Build the project:

   ```bash
   cargo build --release
   ```

3. Run tests:

   ```bash
   cargo test --all-features
   ```

## 🛠️ Usage

### As a Library

Add the school42 crate to your `Cargo.toml`:

```toml
[dependencies]
school42 = { git = "https://github.com/cliftontoaster-reid/42hub" }
```

Example usage:

```txt
Please wait while we set up the example...
```

## 🏗️ Project Structure

```txt
42hub/
├── crates/
│   └── school42/          # 42 API wrapper library
│       ├── Cargo.toml
│       └── src/
│           └── lib.rs
├── Cargo.toml             # Workspace configuration
├── CODE_OF_CONDUCT.md     # Community guidelines
├── LICENCE-AGPL-3.0.md    # AGPL-3.0 license
└── LICENCE-LGPL-3.0.md    # LGPL-3.0 license
```

## 🤝 Contributing

We welcome contributions! Here's how you can help:

### Development Setup

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/your-feature-name`
3. Make your changes
4. Run tests: `cargo test`
5. Format code: `cargo fmt`
6. Lint code: `cargo clippy`
7. Commit your changes: `git commit -am 'Add some feature'`
8. Push to the branch: `git push origin feature/your-feature-name`
9. Submit a pull request

### Guidelines

- Follow our [Code of Conduct](CODE_OF_CONDUCT.md)
- Write tests for new features
- Update documentation as needed
- Use `cargo fmt` and `cargo clippy` before submitting

## 📄 Licence

This project uses a dual licensing model:

### LGPL-3.0-or-later

- **[School 42's API wrapper](crates/school42)**: A Rust library to interact with the 42 API
- Allows linking with proprietary software

### AGPL-3.0-or-later

- **Application components** (when implemented): Calendar service, CLI tools, etc.
- Requires derivative works to be licensed under AGPL-3.0-or-later

See [LICENCE-LGPL-3.0.md](LICENCE-LGPL-3.0.md) and [LICENCE-AGPL-3.0.md](LICENCE-AGPL-3.0.md) for full licence texts.

## 📞 Contact

- **Author**: Clifton Toaster Reid
- **Email**: [clifton.toaster.reid@proton.me](mailto:clifton.toaster.reid@proton.me)
- **Repository**: [https://github.com/cliftontoaster-reid/42hub](https://github.com/cliftontoaster-reid/42hub)

## 🙏 Acknowledgments

- [École 42](https://42.fr/) for providing an amazing learning environment
- The Rust community for excellent tooling and documentation
- All contributors who help make this project better

---

**Note**: This project is in early development. Features described as "planned" are not yet implemented. Check the [issues](https://github.com/cliftontoaster-reid/42hub/issues) for current development status.

**Legal Disclaimer**: This project is not affiliated with or endorsed by École 42. Use of the 42 API is subject to their terms and conditions.
