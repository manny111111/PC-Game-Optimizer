# Contributing

Thank you for helping improve Silent x Qxck's Optimizer (PC Game Optimizer). Contributions to the Windows desktop app, game and application workspaces, documentation, tests and optional backends are welcome.

## Before you start

- Read the [Code of Conduct](CODE_OF_CONDUCT.md) and [README](README.md).
- Search existing issues and pull requests to avoid duplicate work.
- Open an issue before substantial changes to architecture, licensing, system modifications or the user interface.
- Report security vulnerabilities privately using [SECURITY.md](SECURITY.md).

## Development setup

Use Windows x64, Node.js 24 LTS, npm and Git. Fork the repository, clone your fork using the URL shown on GitHub, and open a terminal in the project root.

```bash
npm ci
npm run dev:electron
```

Create a branch for your change:

```bash
git switch -c feature/short-description
```

See [BUILD.md](BUILD.md) for detailed development and packaging instructions, and [LICENSING.md](LICENSING.md) for optional backend access modes. Standalone mode is the default and does not require publisher credentials.

## Code standards

- Follow the existing JavaScript, TypeScript, React and CSS conventions.
- Keep changes focused, readable and reasonably small.
- Add comments for non-obvious decisions rather than repeating the code.
- Validate inputs at the Electron IPC and backend boundaries. Do not expose unrestricted privileged operations to the renderer.
- Preserve supported backup and restoration behaviour. Document any Windows registry, game configuration or application changes, their risks and reversal steps.
- Avoid unverified performance claims and unsupported changes to game security systems.
- Use fictional test identities and paths. Never commit tokens, production databases, personal data, private signing keys or credentials.
- Do not include generated builds, dependencies or third-party assets without appropriate redistribution rights.

## Testing

Run the relevant checks before opening a pull request:

```bash
npm run lint
npm test
npm run build
```

For backend changes, run the applicable tests after installing the required dependencies:

```bash
npm run test:server
npm run test:cloudflare
```

For Windows integration changes, test on a Windows environment you administer. Prefer a disposable test machine or virtual machine, back up relevant settings, and verify both applying and restoring changes. Report any checks that could not be run; do not claim they passed.

## Pull requests

1. Commit focused changes with descriptive messages.
2. Push your branch to your fork.
3. Open a pull request against the repository's default branch.
4. Complete the pull request template and link relevant issues.
5. Include screenshots for visible UI changes and test results for functional changes.
6. Respond to review feedback and update documentation when needed.

Maintainers may request changes or decline contributions that are unsafe, out of scope or difficult to maintain.

## Licensing

By submitting a contribution intended for inclusion, you agree to make that contribution available under the project's [MIT License](LICENSE) and confirm you have the right to submit it. Preserve applicable copyright and permission notices; see [CREDITS.md](CREDITS.md). Third-party material remains subject to its own terms.
