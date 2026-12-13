# Contributing

Thanks for your interest in MarketPulse! Bug reports, feature ideas, documentation improvements, and code contributions are all welcome.

## Ways to Contribute

### Report a bug / suggest a feature

Use the [issue templates](https://github.com/bright-kestrel-30/carryus/issues/new/choose) and include:

- A clear description: what happened vs. what you expected
- Steps to reproduce, starting from [carryus.ccwu.cc](https://carryus.ccwu.cc)
- Environment: device, operating system, browser and version
- Screenshots or recordings (hide sensitive personal information)

For feature ideas, describe the use case and expected outcome. For app-related ideas, check the [Roadmap](docs/roadmap.md) first.

### Submit code

1. Fork this repository.
2. Create a branch from `main`: `git checkout -b feat/your-feature` or `fix/your-fix`.
3. Make your changes and verify them locally (see below). CI will also run on your pull request.
4. Push the branch and open a pull request describing the change and how you verified it.

## Local Development

### Run the live build

```bash
git clone https://github.com/bright-kestrel-30/carryus.git
cd carryus
python3 -m http.server 8000
# Open http://localhost:8000
```

### Change the source

The full source is in `MarketPulse-最新源文件.zip` in the repository root:

```text
MarketPulse-最新源文件/
├── shell.html        # App shell
├── design/           # Design and styling assets
├── src/modules/      # Seven tool modules (Market Dashboard, National Team
│                     #  Tracking, K-Line Training, Jin10 Plus, Smart Analysis,
│                     #  Stock Diagnosis, Double Dragon)
└── ...               # Python build scripts
```

- The frontend is vanilla HTML / CSS / JavaScript with no framework dependencies.
- After editing a module, rebuild the single-file `index.html` with the Python build script in the archive.
- Before submitting, check the layout at desktop and mobile sizes and in both dark and light themes.

## Important Rules

- **Do not delete `index.html`** — it is the live GitHub Pages entry point; deleting it takes the site offline.
- **Do not delete or change `CNAME`** — it binds the custom domain carryus.ccwu.cc.
- Never commit secrets, tokens, or `.env` files (`.gitignore` covers the common cases).
- Do not commit extracted source working copies or build artifacts.
- Copy about market data and analysis must keep the "not investment advice" disclaimer.

## Commit Messages

Use a short imperative summary with a type prefix:

```text
feat: add export to stock diagnosis
fix: fix market dashboard overflow on mobile
docs: update the user guide
design: adjust dark theme colors
chore: update .gitignore
ci: validate required repository files
```

## Documentation

Documentation lives in `docs/`:

- `docs/usage.md` — user guide
- `docs/architecture.md` — architecture and build notes
- `docs/screenshots.md` — screenshot guide (follow its naming conventions)
- `docs/roadmap.md` — roadmap

Update the relevant docs with your feature change and record it under "Unreleased" in `CHANGELOG.md`.

## Code of Conduct

Be friendly, respectful, and focused on the product and technology. No spam, advertising, or off-topic content.

## License

By contributing, you agree that your contributions will be licensed under the project's [MIT License](LICENSE).
