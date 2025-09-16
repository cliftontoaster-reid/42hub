name: 🐛 Bug Report
description: File a bug report to help us improve 42Calendar
title: "[Bug]: "
labels: ["bug", "triage"]
assignees:

- cliftontoaster-reid
  body:
- type: markdown
  attributes:
  value: |
  Thanks for taking the time to fill out this bug report! Please provide as much detail as possible to help us reproduce and fix the issue.
- type: checkboxes
  id: existing-issue
  attributes:
  label: Is there an existing issue for this?
  description: Please search to see if an issue already exists for the bug you encountered.
  options:
  - label: I have searched the existing issues
    required: true
- type: input
  id: contact
  attributes:
  label: Contact Details
  description: How can we get in touch with you if we need more info?
  placeholder: ex. email@example.com
  validations:
  required: false
- type: textarea
  id: what-happened
  attributes:
  label: What happened?
  description: A clear and concise description of what the bug is.
  placeholder: Tell us what you see!
  validations:
  required: true
- type: textarea
  id: expected-behavior
  attributes:
  label: Expected behavior
  description: A clear and concise description of what you expected to happen.
  placeholder: What should have happened instead?
  validations:
  required: true
- type: textarea
  id: reproduction-steps
  attributes:
  label: Steps to reproduce
  description: Steps to reproduce the behavior.
  placeholder: | 1. Run `cargo build` 2. Execute the calendar with '...' 3. Click on '...' 4. See error
  validations:
  required: true
- type: dropdown
  id: operating-system
  attributes:
  label: Operating System
  description: What operating system are you running?
  options: - Linux (Ubuntu/Debian) - Linux (Arch/Manjaro) - Linux (Fedora/CentOS) - Linux (Other) - macOS - Windows - Other
  default: 0
  validations:
  required: true
- type: input
  id: rust-version
  attributes:
  label: Rust Version
  description: What version of Rust are you using?
  placeholder: "ex. 1.70.0 (run `rustc --version`)"
  validations:
  required: true
- type: input
  id: cargo-version
  attributes:
  label: Cargo Version
  description: What version of Cargo are you using?
  placeholder: "ex. 1.70.0 (run `cargo --version`)"
  validations:
  required: true
- type: textarea
  id: logs
  attributes:
  label: Relevant log output
  description: Please copy and paste any relevant log output, error messages, or stack traces. This will be automatically formatted into code.
  render: shell
  validations:
  required: false
- type: textarea
  id: additional-context
  attributes:
  label: Additional context
  description: |
  Add any other context about the problem here. You can attach images or log files by clicking this area to highlight it and then dragging files in.
  validations:
  required: false
- type: checkboxes
  id: terms
  attributes:
  label: Code of Conduct
  description: By submitting this issue, you agree to follow our [Code of Conduct](../CODE_OF_CONDUCT.MD)
  options: - label: I agree to follow this project's Code of Conduct
  required: true
