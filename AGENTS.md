# Bunki

Bunki is a TypeScript static site generator. Use the Bun version pinned in
`package.json` and install with `bun install --frozen-lockfile`.

## Development and checks

- Read the relevant implementation and tests before changing behavior. Update
  the user guide when a command, option or output changes.
- For docs, verify links and examples. For code, start with `bun test <path>`
  and run `bun run check` before shipping. It checks formatting, types and tests
  before building artifacts. Use `bun run test:coverage` for coverage.
- Run `bun run build:artifacts` only after source checks pass.
- [Cloudflare deployment](docs/cloudflare.md) describes how a consuming site
  deploys generated files with `cf`. Keep site credentials and deployment
  configuration in that site’s project.
- Follow the protected branch workflow. Open a pull request and wait for the
  required build check before merging to `main`.

## Where to look

- `src/cli.ts` registers commands; `src/cli/commands/` implements them.
- `src/config.ts` owns configuration; `src/parser.ts` and `src/utils/markdown/` handle content parsing.
- `src/generators/` produces site output; `templates/` contains Nunjucks templates and styles.
- `test/` and `fixtures/` cover behavior; `README.md` covers quick start, `docs/reference.md` explains behavior, and `CONTRIBUTING.md` covers development.

## Behaviors to preserve

- Sanitize rendered user content and keep relative Markdown links working in generated sites.
- Use timezone-aware ISO dates and hyphenated tag slugs.
- Keep CSS output usable when optional PostCSS processing is unavailable or fails; use content-based cache busting.
- Keep media uploads separate from local site generation.
