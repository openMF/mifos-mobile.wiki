# Contributing to Mifos Mobile

Welcome to the Mifos Mobile contributing guide. This comprehensive document outlines how to contribute effectively to improve the Self Service Android Application, from reporting issues to submitting code changes.

## Resources for New Contributors

The [Open Source Guides](https://opensource.guide/) website provides invaluable resources for both new and experienced contributors:

- [How to Contribute to Open Source](https://opensource.guide/how-to-contribute/): Learn the basics of open source contribution, including choosing projects, finding issues, and making meaningful contributions.
- [Building Welcoming Communities](https://opensource.guide/building-community/): Understand how to foster an inclusive and productive open source community.

## Code of Conduct

Our project maintains a strict Code of Conduct to ensure a welcoming and inclusive environment for all contributors. The complete document is available [here](https://github.com/openMF/mifos-mobile/wiki/Contribution-Guide). Key aspects include:
- Respectful communication
- Inclusive language
- Professional behavior
- Constructive feedback
- Collaborative problem-solving

> [!Important]  
> **Project Management Updates:**
> - Issue tracking has moved to [Jira](https://mifosforge.jira.com/jira/software/c/projects/MM/issues/?filter=allissues&jql=project%20%3D%20%22MM%22%20ORDER%20BY%20created%20DESC)
> - Join our [Slack community](https://join.slack.com/t/mifos/shared_invite/zt-2wvi9t82t-DuSBdqdQVOY9fsqsLjkKPA) in the `mifos-mobile` channel
> - Keep discussions focused and avoid cross-posting across channels

## Ways to Contribute

### 1. Application Testing and Feedback
- Follow our detailed [Getting Started](https://github.com/openMF/mifos-mobile/wiki) guide
- Test features thoroughly
- Report bugs with clear reproduction steps
- Suggest improvements based on user experience
- Provide feedback on documentation clarity

### 2. Issue Management
- Review and triage [open issues](https://github.com/openMF/mifos-mobile/issues)
- Provide additional context or reproduction steps
- Suggest solutions or workarounds
- Help categorize issues with appropriate labels
- Take on [Good first issues](https://github.com/openMF/mifos-mobile/labels/good%20first%20issue) to start contributing

### 3. Documentation Improvements
- Enhance [Wiki](https://github.com/openMF/mifos-mobile/wiki) content
- Fix typos and clarify instructions
- Add examples and use cases
- Update outdated information
- Create new guides for common tasks

## Communication Channels

### Slack Community
Our Slack workspace is the primary hub for real-time communication:
- [`#mifos-mobile`](https://join.slack.com/t/mifos/shared_invite/zt-2wvi9t82t-DuSBdqdQVOY9fsqsLjkKPA): Development discussions, technical questions, and project coordination
- [`#mobile`](https://join.slack.com/t/mifos/shared_invite/zt-2wvi9t82t-DuSBdqdQVOY9fsqsLjkKPA): General support and user questions

### Issue Tracking on Jira
Our [Jira Project Board](https://mifosforge.jira.com/jira/software/c/projects/MM/issues/?filter=allissues&jql=project%20%3D%20%22MM%22%20ORDER%20BY%20created%20DESC) is used for:
- Bug reports
- Feature requests
- Task tracking
- Sprint planning
- Release management

## Issue Triage Guidelines

Effective issue triage is crucial for project health. When triaging:

### 1. Issue Completeness
- Verify all required template fields are filled
- Request screenshots or videos for UI issues
- Ensure reproduction steps are clear and complete
- Check for system information when relevant

### 2. Issue Classification
Apply appropriate [labels](https://github.com/openMF/mifos-mobile/labels):
- Priority levels
- Bug vs. feature
- Component areas
- Difficulty levels
- Status indicators

### 3. Quality Control
- Validate reproduction steps
- Check for duplicate issues
- Verify against current releases
- Test proposed solutions
- Review associated pull requests

## Development Process

### Platform Integration
Our development workflow integrates multiple tools:
- **GitHub**: Code repository, pull requests, and code review
- **Slack**: Real-time communication and support
- **Jira**: Project management and issue tracking
- **GitHub Actions**: Continuous integration and testing

### Quality Assurance
All changes undergo comprehensive testing:
- Unit tests
- Integration tests
- UI tests
- Performance benchmarks
- Code style checks
- Static analysis

### Branch Strategy
- `development`: Primary development branch
- Feature branches: Created for each new feature or bug fix
- Deploy previews: Available for testing before merge

## Issue Management

### Creating Issues

When creating a [new issue](https://mifosforge.jira.com/jira/software/c/projects/MM/issues/?filter=allissues&jql=project%20%3D%20%22MM%22%20ORDER%20BY%20created%20DESC), include:

1. Clear title describing the problem
2. Detailed description of current behavior
3. Expected behavior
4. Step-by-step reproduction instructions
5. Relevant screenshots or videos
6. System information when applicable
7. Possible solutions if known

> [!Note]  
> General questions should be directed to our [Slack channel](https://join.slack.com/t/mifos/shared_invite/zt-2wvi9t82t-DuSBdqdQVOY9fsqsLjkKPA) instead of the issue tracker.

### Bug Reports

Submit bugs through [Jira](https://mifosforge.jira.com/jira/software/c/projects/MOBILE/boards/57) following these guidelines:

1. One issue per bug
2. Clear reproduction steps:
    - Preconditions
    - Exact steps to reproduce
    - Expected vs. actual results
    - Impact and severity
3. Include relevant logs or crash reports
4. Specify affected versions
5. Add screenshots or videos for UI issues

### Feature Requests and Proposals

#### New Features
Submit through [Jira](https://mifosforge.jira.com/jira/software/c/projects/MM/issues/) with:
- Clear use case
- Expected benefits
- Potential implementation approach
- Impact on existing features

#### Major Changes
Create a detailed proposal including:
- Problem statement
- Proposed solution
- Technical approach
- Migration strategy
- Timeline estimate

### Issue Assignment

Find suitable issues to work on:

1. Beginner-Friendly Issues:
    - [Good first issues](https://github.com/openMF/mifos-mobile/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22): Perfect for newcomers
    - [`help wanted`](https://github.com/openMF/mifos-mobile/labels/help%20wanted): Need additional contributors
    - [`jira`](https://mifosforge.jira.com/jira/software/c/projects/MOBILE/boards/57): Project board issues

2. Assignment Process:
    - Comment your intention to work
    - Wait for maintainer assignment
    - Begin work within 7 days
    - Provide regular updates

![jira-create-issue](https://github.com/user-attachments/assets/f2440bc1-a7d2-4815-92d3-549a72983df6)

> [!Note]  
> Learn more about [Jira basics](https://www.atlassian.com/software/jira/guides/getting-started/basics#step-4-create-an-issue) and [issue creation](https://mifosforge.jira.com/jira/software/c/projects/MM/issues/).

## Development Setup

### Prerequisites
1. Android Studio: Latest stable version
2. Git: For version control
3. JDK 17 or higher: Required for build process
4. Basic Android development knowledge

Detailed setup instructions in our [Development Setup](https://github.com/openMF/mifos-mobile/wiki/Set-up-an-environment) guide.

### Project Setup Steps

1. Fork Repository:
    - Visit the project repository
    - Click "Fork" button
    - Configure remote settings

2. Clone Fork:
    - Open Android Studio
    - Select "Get from Version Control"
    - Enter fork URL
    - Choose local directory

3. Configure Development:
    - Set up development branch
    - Configure build settings
    - Install dependencies
    - Verify build process

### Code Style Guidelines

1. General Principles:
    - Follow existing patterns
    - Maintain consistency
    - Write clear comments
    - Use meaningful names

2. Automated Tools:
    - Prettier: Code formatting
    - ESLint: Syntax checking
    - Editor Config: IDE settings

3. Documentation:
    - Clear and concise
    - Include examples
    - Update relevant wiki pages
    - No line length restrictions

## Pull Request Guidelines

### Best Practices

1. Pull Request Size:
    - Limit to ~300 lines of diff
    - Single purpose changes
    - Break large changes into smaller PRs

2. Content Requirements:
    - Descriptive title
    - Clear description
    - Complete test plan
    - Documentation updates
    - Link to related issues

3. Target Branch:
    - Submit against `development`
    - Keep branch up to date
    - Resolve conflicts promptly

### Commit Message Format

Structure: `<type>(<scope>): <subject>`

Types:
```
feat    : New features
fix     : Bug fixes
docs    : Documentation
refactor: Code improvements
test    : Testing changes
chore   : Maintenance
misc    : Other changes
```

Example:
```
feat(core): implement custom webpack configuration
^--^^----^  ^------------^
|   |       |
|   |       +-> Summary in present tense
|   +-> Affected package
+-> Change type
```

### Testing Requirements

Execute all tests before submission:

```bash
# Build logic check
./gradlew check -p build-logic

# Code formatting
./gradlew spotlessApply --no-configuration-cache

# Dependency verification
./gradlew dependencyGuardBaseline

# Static analysis
./gradlew detekt

# Testing and linting
./gradlew testDebug :lint:test :androidApp:lintRelease :lint:lint

# Build verification
./gradlew build

# Update release badges
./gradlew updateReleaseBadging
```

For convenience, use:
- Unix/Mac: `ci-prepush.sh`
- Windows: `ci-prepush.bat`

These scripts run all required checks in sequence.