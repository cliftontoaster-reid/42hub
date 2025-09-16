# Project Governance for 42Hub

This document describes the governance model for the 42Hub project, which is a collection of tools designed to help students of École 42 by automating repetitive and time-consuming tasks.
This project is built with Rust for performance and reliability, focusing on calendar automation, API integrations, and productivity tools for the 42 community.

## 1. Roles and Responsibilities

To begin this document, we will define the multiple roles that exist in the 42Hub project as well as their responsibilities.

### 1.1. Technical Steering Committee (TSC)

The TSC is responsible for the overall technical direction of the 42Hub project.

 The TSC is composed exclusively of highly trusted individuals who are appointed and may be removed solely by the project founder. The project founder retains exclusive authority to select (and, if necessary, replace) TSC members, ensuring that only trustworthy and qualified people serve in this role.

Their responsibilities include:

- Establishing and approving the overall technical roadmap and long-term vision for 42Hub.
- Reviewing and approving major feature additions, architectural changes, and API design decisions.
- Overseeing release management, versioning, and compatibility guarantees for the tool suite.
- Ensuring adherence to Rust coding standards, security practices, and project quality benchmarks.
- Resolving technical disputes and disagreements within the community.
- Identifying, mentoring, and promoting capable contributors into maintainer roles.
- Convening regular TSC meetings, documenting decisions, and communicating outcomes to the community.

### 1.2. Maintainers

Maintainers are promoted from contributors and selected by the TSC upon request. Candidates should have made several meaningful contributions to the project and demonstrated commitment to quality and collaboration.

Their responsibilities include:

- Reviewing and merging pull requests from contributors.
- Ensuring code quality, documentation, and test coverage for merged contributions.
- Providing technical guidance and support to contributors.
- Participating in discussions about tool design, features, and improvements for the 42 student community.
- Assisting in release management and versioning.
- Representing the project in external discussions and events.
- Helping onboard new contributors and fostering an inclusive community.

### 1.3. Contributors

Contributors are individuals who actively participate in the 42Hub project by submitting code, documentation, bug reports, or other improvements.

To become a contributor, interested participants can:

- Submit issues to report bugs or propose enhancements.
- Open pull requests with code changes, documentation updates, or test additions.
- Engage in discussions on design proposals and issue threads.

Their responsibilities include:

- Writing and maintaining high-quality code following project guidelines.
- Creating and updating documentation for tools, features, and usage examples.
- Adding or improving test coverage to ensure project stability and reliability.
- Reviewing existing issues to provide feedback or reproduce bugs.
- Collaborating constructively with maintainers and other contributors from the 42 community.

Contributors should adhere to the project's code of conduct and demonstrate respect, clarity, and commitment in all interactions.

In any case, we appreciate all contributions, whether they are code, documentation, or other forms of support. Only through our collective efforts can we build a robust and reliable suite of tools that meets the needs of the École 42 student community.

## 2. Decision-Making Process

The 42Hub project follows a consensus-based decision-making process that emphasizes collaboration, transparency, and community input. The following framework outlines how decisions are made at different levels of the project:

### 2.1. Proposals and Ideas

All proposals and ideas are welcome and should be submitted through the following channels:

- **Issues and Pull Requests**: Community members can submit proposals, feature requests, or improvements through GitHub issues and pull requests.
- **Community Consensus**: Issues where many community members agree may be added to the list of features to consider for implementation.
- **Ongoing Discussion**: While small ideas may be added to the backlog at any time, the implementation approach, timeline, and priority will be subject to further discussion within the relevant issue thread.

The community is encouraged to engage constructively in these discussions to help shape the direction of the project.

### 2.2. Maintainer Requests

Maintainers have the authority to escalate important technical decisions through the following process:

- **Direct TSC Communication**: If a maintainer believes something should be implemented in a specific way, or if a feature should be added or modified, they can contact the TSC at any time.
- **Two-Way Discussion**: The maintainer and TSC will engage in a collaborative discussion to determine the appropriate timing and approach for implementation.
- **"TooGoodTooEarly" Classification**: Features that are valuable but premature for the current development phase will be classified as "TooGoodTooEarly" and added to a deferred features list for future consideration when the timing is more appropriate.

### 2.3. TSC Voting

For major decisions that impact the project's direction, architecture, or community:

- **Mandatory TSC Vote**: Any major decision must go through a formal vote by the Technical Steering Committee.
- **Majority Approval**: Most TSC members must approve the change for it to be accepted.
- **Documented Decisions**: All TSC votes and their outcomes will be documented and communicated to the community.

Examples of decisions requiring TSC voting include:

- Major API changes or breaking changes to the school42 crate
- Significant architectural modifications to the tool suite
- Changes to governance structure
- Release strategy modifications
- Addition or removal of maintainers

### 2.4. Project Owner Override

As a final safeguard for critical project needs:

- **Last Resort Authority**: If a change is deemed too important for the project's survival or success, the project owner may override the normal decision-making process.
- **Exceptional Circumstances**: This authority should only be exercised in exceptional circumstances where standard processes would be insufficient or too slow.
- **Transparency**: Any use of this override authority will be clearly communicated to the community with justification for the decision.

This multi-tiered approach ensures that decisions are made collaboratively while maintaining the ability to act decisively when necessary.

## 3. Code of Conduct

The 42Hub community is committed to providing a harassment-free experience for everyone, regardless of age, body size, visible or invisible disability, ethnicity, sex characteristics, gender identity and expression, level of experience, education, socio-economic status, nationality, personal appearance, race, caste, colour, religion, or sexual identity and orientation.

### 3.1. Our Standards

We promote behaviour that contributes to a positive environment, including:

- Demonstrating empathy and kindness toward other people
- Being respectful of differing opinions, viewpoints, and experiences
- Giving and gracefully accepting constructive feedback
- Accepting responsibility and apologizing for mistakes
- Focusing on what is best for the overall community

Unacceptable behaviour includes harassment, trolling, insulting comments, personal attacks, publishing private information without permission, and other conduct inappropriate in a professional setting.

### 3.2. Enforcement Structure

The Code of Conduct enforcement follows our governance hierarchy:

- **Technical Steering Committee (TSC)**: Ultimate responsibility for clarifying and enforcing standards
- **Maintainers**: Day-to-day enforcement authority and escalation to TSC for serious violations
- **Contributors**: Expected to uphold standards and report violations through appropriate channels

### 3.3. Reporting and Consequences

Violations can be reported through GitHub issues (for public matters), direct contact with TSC members (for sensitive issues), or established project communication channels. The community follows a graduated response system:

1. **Correction**: Private warning for inappropriate language or unprofessional behaviour
2. **Warning**: Formal warning with specified behavioural restrictions
3. **Temporary Ban**: Temporary exclusion from community interaction
4. **Permanent Ban**: Permanent exclusion for serious or repeated violations

All reports are investigated promptly and fairly, with privacy and security of reporters respected.

For the complete Code of Conduct, see [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md).

## 4. Contribution Guidelines

The 42Hub project welcomes contributions from the community and has established comprehensive guidelines to ensure high-quality, collaborative development. Detailed information is available in our [CONTRIBUTING.md](CONTRIBUTING.md) document.

### 4.1. Types of Contributions

The project welcomes various forms of participation:

- **Bug Reports**: Help identify and resolve issues with clear reproduction steps and context
- **Feature Requests**: Propose new capabilities with detailed use cases and implementation considerations
- **Documentation**: Improve clarity, add examples, fix errors, and expand coverage
- **Code Contributions**: Rust libraries (like school42 crate), calendar automation tools, CLI utilities, and development frameworks
- **Testing**: Unit tests, integration tests, compatibility verification, and performance testing

### 4.2. Development Process

Contributors follow a structured workflow:

1. **Setup**: Fork the repository, set up development environment with Rust toolchain (1.85+) and Git
2. **Planning**: Engage with maintainers for significant changes, discuss approach and timing
3. **Development**: Create feature branches, follow coding standards, write tests, and update documentation
4. **Testing**: Verify compatibility, run existing tests, add new test coverage
5. **Submission**: Submit pull requests with clear descriptions and respond to review feedback

### 4.3. Quality Standards

All contributions must meet established quality benchmarks:

- **Code Quality**: Follow Rust best practices and idioms, use clear naming, and include comprehensive documentation
- **Testing Requirements**: Include unit tests, integration tests, API compatibility tests, and performance verification
- **Documentation**: Maintain up-to-date documentation with examples and clear usage instructions
- **Compatibility**: Ensure backward compatibility for public APIs and follow semantic versioning practices

### 4.4. Review and Approval Process

The contribution review process aligns with our governance structure:

- **Automated Checks**: CI/CD pipeline validates tests, linting, and basic quality checks
- **Maintainer Review**: At least one maintainer must approve all changes
- **TSC Review**: Major API changes and new tools require Technical Steering Committee approval
- **Community Input**: Open review process allows community feedback and discussion

### 4.5. Contributor Recognition and Growth

The project values all contributions and provides clear pathways for increased involvement:

- **Recognition**: Contributors are acknowledged in release notes and project documentation
- **Mentorship**: Maintainers provide guidance and support for new contributors
- **Growth Path**: Active contributors can be promoted to maintainer roles based on consistent quality contributions, community engagement, and demonstrated commitment

This governance-aligned contribution process ensures that 42Hub maintains high quality while fostering an inclusive and collaborative development community for École 42 students and supporters.

## 5. Communication Channels

We use the following channels for community interaction:

- **GitHub Issues**: Report bugs, request features, or discuss proposals via the repository’s issue tracker.
- **Discord (coming soon)**: A community server for real-time chat, support, and casual discussions. An invitation link will be maintained in the project README.
- **Professional Email**: For formal inquiries, governance questions, or sensitive matters, contact the project team at <clifton.toaster.reid@proton.me>.

## 6. Conflict Resolution

The 42Hub project is committed to handling disagreements constructively and transparently. Conflicts should be addressed promptly and respectfully, following these steps:

### 6.1. Informal Discussion

- Parties involved should attempt to resolve the issue directly, using clear, respectful language.
- Encourage open dialogue in the thread or chat where the disagreement arose.
- Aim for mutual understanding and seek a solution that aligns with project goals.

### 6.2. Maintainer Mediation

- If informal discussion stalls, either party may request a maintainer to mediate.
- The assigned maintainer will:
  - Collect relevant context and viewpoints.
  - Facilitate a structured conversation, ensuring both sides are heard.
  - Propose one or more resolutions within 7 days.

### 6.3. TSC Arbitration

- Unresolved or high-impact disputes escalate to the Technical Steering Committee.
- The TSC will:
  - Review documentation, comments, and any mediation notes.
  - Convene a private session to deliberate and vote on a binding resolution.
  - Communicate the outcome and rationale to involved parties within 14 days.

### 6.4. Project Owner Override

- In exceptional cases where a swift or final decision is critical, the project owner may intervene.
- This override:
  - Should be accompanied by a public explanation, preserving confidentiality as needed.
  - Is used sparingly to protect project health and community trust.

All participants are expected to abide by the final decision at each stage. Confidentiality and professionalism must be maintained throughout the process. If you have questions about reporting or need support, contact the project team at <clifton.toaster.reid@proton.me>.

## 7. Amendments

The governance document is a living policy and may be amended as follows:

### 7.1. Amendment Proposal

- Any community member can propose a change by opening a pull request against this file.
- Proposals must include a clear description of the change and rationale.

### 7.2. Community Review

- Each proposal remains open for at least 14 days of public discussion.
- Feedback from contributors and maintainers should be addressed before seeking approval.

### 7.3. TSC Approval

- After discussion, the Technical Steering Committee will vote on the final proposal.
- A simple majority of active TSC members is required to approve an amendment.
- Voting results and decision rationale will be recorded in the pull request.

### 7.4. Emergency Amendments

- For urgent fixes (e.g., security or legal requirements), the TSC may fast-track approval via unanimous consent.
- Emergency changes must be documented and communicated within 7 days of merging.

### 7.5. Publication & Versioning

- Approved amendments are merged into the document and assigned a new revision date.
- A changelog entry is added at the top of this file to track each update.

All amendments are subject to the override authority of the project owner in exceptional circumstances.

## 8. Legal and Licensing

### 8.1. Primary License

The 42Hub project uses a dual licensing model. The school42 API wrapper library is distributed under the GNU Lesser General Public License (LGPL) version 3.0, while application components use the GNU Affero General Public License (AGPL) version 3.0. This licensing approach ensures that the tools remain free and open source while allowing flexibility for different use cases. The complete license terms are available in the [LICENCE-LGPL-3.0.md](LICENCE-LGPL-3.0.md) and [LICENCE-AGPL-3.0.md](LICENCE-AGPL-3.0.md) files.

### 8.2. License Obligations

Under both LGPL v3.0 and AGPL v3.0, users are granted the following rights:

- **Use**: The right to use the 42Hub tools and libraries for any purpose
- **Study**: The right to examine and understand how the tools work
- **Modify**: The right to adapt and improve the tools to suit specific needs
- **Distribute**: The right to share copies of the original or modified tools

Users must comply with the following obligations based on the component:

**For LGPL v3.0 components (school42 library)**:

- **Dynamic Linking**: Can be linked with proprietary software without requiring the proprietary code to be open source
- **Modifications**: Any modifications to the LGPL library itself must be released under LGPL v3.0
- **Attribution**: Proper attribution to the original 42Hub project and contributors must be maintained

**For AGPL v3.0 components (application tools)**:

- **Source Code Availability**: Any distribution must include access to the complete corresponding source code
- **License Preservation**: All derivative works must be licensed under the same AGPL v3.0 terms
- **Network Use Disclosure**: If the tools are used to provide a network service, the source code must be made available to users of that service

### 8.3. Private Use Exception

The 42Hub project offers a limited private use exception under specific circumstances for the AGPL v3.0 components. This exception allows for temporary private modifications subject to the following mandatory conditions:

#### 8.3.1. Eligibility Requirements

Private use exceptions are evaluated on a case-by-case basis and require:

- **Technical Compatibility**: Private modifications must maintain full compatibility with the 42Hub API interfaces and tool specifications
- **Tool Integrity**: Implementations must not violate the core principles, security model, or intended functionality of the 42Hub tools
- **Documentation**: Complete technical documentation of all modifications must be provided

#### 8.3.2. Approval Process

- **TSC Review**: All private modifications must be submitted to the Technical Steering Committee for comprehensive technical and legal review
- **Written Approval**: Private use requires explicit written approval from the TSC, documenting the scope and duration of the exception
- **Compliance Monitoring**: The TSC reserves the right to audit compliance with approved private use terms

#### 8.3.3. Mandatory Disclosure Timeline

- **Disclosure Period**: Private modifications must be disclosed and released under AGPL v3.0 within twenty-four (24) months of initial TSC approval
- **Source Code Release**: Complete source code, documentation, and implementation details must be made publicly available
- **Community Integration**: Released modifications should be offered for integration into the main 42Hub project

#### 8.3.4. Commercial Use Restrictions

- **Non-Commercial Limitation**: Private use exceptions are strictly limited to non-commercial applications
- **Commercial Licensing**: Any commercial use requires a separate written licensing agreement with the project owners
- **Revenue Generation**: Private modifications may not be used in any revenue-generating capacity without explicit commercial licensing

### 8.4. Contributor Licensing

By submitting contributions to the 42Hub project, contributors agree to:

- **License Grant**: Grant the project a perpetual, worldwide, non-exclusive, royalty-free license to use, modify, and distribute their contributions
- **License Compliance**: Ensure that all contributions are compatible with and may be distributed under the appropriate license (LGPL v3.0 for libraries, AGPL v3.0 for applications)
- **Original Work**: Confirm that contributions are original work or properly licensed for inclusion
- **Patent Rights**: Grant necessary patent rights for the use of contributed intellectual property within the project

### 8.5. Legal Compliance and Enforcement

- **Violation Response**: License violations will be addressed through established legal procedures, including cease and desist notices and potential litigation
- **Community Protection**: The project reserves the right to take necessary action to protect the open source nature of the tools and libraries
- **Legal Jurisdiction**: All licensing matters are subject to applicable international copyright and open source licensing laws

### 8.6. Disclaimer and Limitation of Liability

The 42Hub tools and libraries are provided "as is" without warranty of any kind. Contributors and project maintainers disclaim all warranties, express or implied, including but not limited to warranties of merchantability, fitness for a particular purpose, and non-infringement. In no event shall contributors be liable for any damages arising from the use of these tools.

## 9. Conclusion

The 42Hub project represents a commitment to open, collaborative, and sustainable tool development that serves the École 42 student community and the broader open source community. This governance framework establishes the foundation for transparent decision-making, inclusive participation, and technical excellence that will guide the project's evolution.

### 9.1. Our Vision

42Hub is designed to be more than just a collection of tools—it is a comprehensive ecosystem that empowers École 42 students to focus on learning by automating tedious tasks. Through this governance model, we ensure that:

- **Technical Quality**: Rigorous review processes and quality standards maintain the tools' reliability and performance
- **Community Ownership**: Open participation and transparent governance give the 42 community a meaningful voice in the project's direction
- **Sustainable Development**: Clear roles, responsibilities, and decision-making processes enable long-term project sustainability
- **Innovation Balance**: We balance rapid innovation with stability, ensuring the tools evolve thoughtfully while meeting the changing needs of 42 students

### 9.2. Commitment to Open Source Principles

The dual LGPL/AGPL v3.0 licensing and governance structure reflect our unwavering commitment to open source principles. We believe that educational tools and productivity enhancers should remain free, accessible, and community-controlled. The limited private use exception serves specific technical needs while preserving the tools' open nature and ensuring that improvements ultimately benefit the entire 42 community.

### 9.3. Community Partnership

The success of 42Hub depends on active collaboration between all stakeholders—from occasional contributors to the Technical Steering Committee. We recognize that diverse perspectives, experiences, and use cases from the global 42 community strengthen the tools and make them more valuable for everyone. This governance document establishes the framework for that collaboration, but the spirit of partnership and mutual respect drives our daily interactions.

### 9.4. Continuous Evolution

As technology advances and the École 42 ecosystem grows, this governance model will adapt to meet new challenges while preserving our core values. We encourage community feedback on governance processes and remain committed to transparency in how decisions are made and implemented. Regular review and refinement of these processes ensure they continue to serve the project and 42 community effectively.

### 9.5. Looking Forward

The 42Hub project embarks on its journey with clear governance, strong technical foundations, and an engaged community. Together, we will build a suite of tools that not only meets today's requirements but anticipates tomorrow's challenges for École 42 students. Through collaborative effort, rigorous standards, and shared commitment to excellence, 42Hub will serve as a reliable foundation for student productivity and automation.

We invite all interested parties to participate in this endeavor—whether through code contributions, documentation improvements, testing, feedback, or community support. Every contribution, no matter how small, helps build stronger, more capable tools that benefit the entire École 42 community and beyond.

---

> *This document is a living document and may be updated as the 42Hub project evolves. Community feedback is welcome to ensure it remains relevant and effective.*
>
> Happy coding, 42 students! 🚀
