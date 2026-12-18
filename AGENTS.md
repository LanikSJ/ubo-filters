# Agent Rules & Project Standards for ubo-filters

## Repository Overview

ubo-filters contains uBlock Origin filter lists for blocking ads and tracking.

## Code Standards and Practices

### Filter Standards

- Follow AdBlock filter syntax and best practices.
- Use clear, descriptive filter rules with proper comments.
- Implement proper filter validation and testing.
- Document filter purposes and sources.

### Documentation Standards

- Include clear installation and usage instructions for uBlock Origin.
- Document filter list purposes and coverage areas.
- Provide update procedures and maintenance guidelines.
- Use markdown formatting consistently.

### Markdown Compliance Requirements (MANDATORY)

- **ALL markdown files (.md) MUST pass markdownlint validation with zero errors or warnings**
- Run `markdownlint <filename>` on every markdown file before considering it complete
- Follow the project's `.markdownlint.json` configuration strictly
- Address ALL markdownlint issues immediately - no exceptions or workarounds
- Common requirements include:
  - Maximum line length of 300 characters (MD013)
  - Consistent heading styles and hierarchy
  - Proper list formatting and indentation
  - Blank lines around headings and code blocks
  - Consistent link and reference formatting
  - No trailing whitespace
  - Files must end with newlines
  - Proper table formatting when applicable
- Use `markdownlint --fix <filename>` for auto-fixable issues when available
- Validate markdown files in CI/CD pipelines where applicable

### Local markdownlint Configuration (MANDATORY)

- Always use the project-local `.markdownlint.json` configuration found at the repository root.
- Never use the global markdownlint configuration or default settings.
- Run `markdownlint --config .markdownlint.json <filename>` to explicitly use the local config.
- Ensure the `.markdownlint.json` file is committed to the repository and its settings are followed.
- If contributing, verify your local config matches the repository's `.markdownlint.json` before submitting markdown changes.

### Shell Script Compliance Requirements (MANDATORY)

- **ALL shell scripts (.sh) MUST pass `shellcheck` validation with zero errors or warnings**
- Run `shellcheck <filename>` on every shell script before considering it complete
- Follow the project's shell conventions: `#!/usr/bin/env bash`, `set -euo pipefail`,
  and consistent logging helpers
- Common requirements include:
  - Quote all variable expansions to prevent word splitting and globbing
  - Use `[[ ]]` for conditional expressions in bash
  - Avoid `eval` and other unsafe constructs
  - Prefer `local` for function-scoped variables
  - Handle errors explicitly (check exit codes, use `set -euo pipefail`)
  - Use `mktemp` for temporary files and clean them up
  - Use `rm -f` and `mv -f` for safe file operations
- Use `shellcheck --fix <filename>` for auto-fixable issues when available
- Validate shell scripts in CI/CD pipelines where applicable

## Development Guidelines

### Commit Message Convention

- Use the conventional commit format: `type(scope): description`
- Common types: `feat`, `fix`, `docs`, `refactor`, `test`, `chore`, `ci`
- Commit descriptions should be a bullet list of changes made
- Bullet lines in commit messages may be unlimited width
- Keep each commit bullet on a single line; the 80-character
  line limit applies to markdown files, not commit messages
- Example:

  ```text
  docs(AGENTS.md): update agent rules for cloudflare-worker project

  - this file had the wrong data from a totally different repository
  ```

#### Commit Types

- **feat**: A new feature
- **fix**: A bug fix
- **docs**: Documentation only changes
- **style**: Formatting (white-space, etc)
- **refactor**: Code change that neither fixes a bug nor adds a feature
- **perf**: Performance improvement
- **test**: Adding or correcting tests
- **chore**: Changes to build process or auxiliary tools

#### Scope Guidelines

- **action**: main action logic
- **docs**: documentation
- **filters**: filter lists
- **tests**: test-related
- **ci**: CI/CD configuration
- **deps**: dependency updates

### Whitespace and Code Formatting Standards

- **ALL files MUST be free of trailing whitespace**
- Run `grep -n '[[:space:]]$' <filename>` to check for trailing whitespace
- Remove trailing whitespace with: `sed -i '' 's/[[:space:]]*$//' <filename>`
- Ensure consistent indentation (prefer spaces over tabs for shell scripts)
- Use Unix line endings (LF) - no DOS line endings (CRLF)
- Validate shell scripts with `shellcheck` where applicable
- For shell scripts (.sh files):
  - Use 2-space indentation consistently
  - Avoid mixed tabs and spaces
  - Ensure proper shebang lines
  - Use `set -euo pipefail` for error handling
- Clean up whitespace before committing changes

### When Making Changes

- Preserve existing functionality unless explicitly asked to change it
- Update documentation when adding new filter categories or modifying rules
- Test filters across different browsers and ad blockers
- **Always run markdownlint and fix all issues in markdown files before considering changes complete**
- **Always run `shellcheck` and fix all issues in shell scripts before considering changes complete**

### Filter List Standards

- Maintain compatibility with uBlock Origin and similar blockers
- Implement proper rule ordering and priorities
- Use AGLint for comprehensive filter validation
- Test filters against real websites and tracking mechanisms

## GitHub & Automation Standards

These rules apply specifically to files in `.github/*` (workflows, templates, and documentation).

### Quality Gates (MANDATORY)

Before completing any change in `.github/`:

1. ✅ Run `markdownlint` validation (if .md file).
2. ✅ Ensure project standards are followed.
3. ✅ Verify contribution guidelines are up-to-date.
4. ✅ Check that automation maintains project standards.

### Templates and Workflows

- Ensure issue and pull request templates provide clear, actionable guidelines.
- Include project-specific troubleshooting sections in templates.
- Reference existing project documentation and standards.

### Documentation standards in .github/

- `.github/CONTRIBUTING.md` must include:
  - Development environment setup instructions.
  - Testing requirements and procedures.
  - Documentation standards for new features.
  - Project-specific contribution guidelines.

### Automation and CI/CD

- Project workflows must include automated testing stages.
- Code quality checks must be integrated into CI/CD.
- Release automation must be properly configured.

### Error Prevention

- NEVER generate markdown that violates line length or formatting rules.
- ALWAYS cross-reference with existing project practices before making changes.
- ENSURE all links and references are valid and current.
- VALIDATE that new requirements don't conflict with established workflows.
