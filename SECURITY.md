# Security Policy

## Reporting a Vulnerability

If you discover a security vulnerability in this project, please report it responsibly:

1. **Do NOT open a public GitHub issue** for security vulnerabilities.

2. **Use GitHub Security Advisories**: Go to the [Security tab](https://github.com/Daghis/teamcity-mcp/security/advisories) and click "Report a
vulnerability".

3. **Email**: Alternatively, you can email security concerns to the maintainers directly.

## Response Timeline

This project is no longer maintained. Reports are still welcome through the channels above, but responses and fixes are not guaranteed, and there may be no further releases.

## Supported Versions

No versions receive regular security updates. If you need a supported tool, see JetBrains' [TeamCity CLI](https://github.com/JetBrains/teamcity-cli) and the [TeamCity MCP](https://www.jetbrains.com/help/teamcity/ai-agent-integration.html) built into TeamCity 2026.1+.

## Security Measures

This repository has the following security measures enabled:

- **Secret scanning**: Automatically detects accidentally committed secrets
- **Push protection**: Blocks pushes containing secrets
- **Dependabot**: Monitors dependencies for known vulnerabilities

## Best Practices for Users

- Never commit your `TEAMCITY_TOKEN` or other credentials to version control
- Use environment variables or secure secret management for sensitive configuration
- Regularly rotate your TeamCity access tokens
- Use tokens with minimal required permissions
