# Contributing

Thanks for your interest in improving GlotStat.

## Setup

```bash
pnpm install
composer install
```

## Commands

```bash
pnpm run build     # Build JS/CSS assets with Vite
composer lint      # PHP lint + PHPCS
composer format    # Auto-fix PHP with PHPCBF
pnpm run format    # Format with Prettier
composer pot       # Regenerate the POT file
```

## Code Style

- **PHP**: WordPress Coding Standards. Tabs, Yoda conditions, strict comparisons. Prefix hooks with `glotstat_`.
- **JS**: Vanilla JS, Prettier with `@wordpress/prettier-config`.
- **CSS**: BEM-like class names prefixed with `glotstat-`.
- **General**: Tabs for all files except JSON/YAML/Markdown (2 spaces). UTF-8, LF, no trailing whitespace.

## Before Submitting

All three must pass clean:

```bash
composer lint
pnpm run format
pnpm run build
```

## Pull Requests

- Keep changes focused; one concern per PR.
- Describe what changed and why.
- Reference the related issue when one exists.

## License

By contributing, you agree your work is released under the [GPLv2 or later](LICENSE).
