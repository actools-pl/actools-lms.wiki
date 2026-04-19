# Long-Term Sustainability

**Open source projects die when maintainers burn out. Fight entropy with boring choices.**

## Boring Technology Choices

| Category | Choose (Boring) | Avoid (Shiny) |
|----------|----------------|----------------|
| Data structure | Drupal core entities | Custom MongoDB schemas |
| AI integration | Abstraction layer (LangChain) | Direct API calls |
| Business logic | ECA (Event-Condition-Action) | Hard-coded PHP |
| Web server | nginx + PHP-FPM | Node.js custom server |
| Database | MySQL / MariaDB | PostgreSQL (unless required) |

## Dependency Hygiene

- Use only **LTS** versions of Drupal and PHP.
- Prefer modules with stable releases and active maintainers.
- Vendor-lock minimal: ability to switch LLM provider in under 1 hour.

## Developer Onboarding

- One command: `docker-compose up`
- README that fits on one screen.
- Coding standards enforced by PHPCS / PHPStan.

## Maintenance Automation

- Monthly security updates via `composer` and `drush`.
- Automated backups of Drupal DB and LRS.
- Log rotation and purging of old xAPI statements.

## The “Bus Factor”

- Every core decision documented in this wiki.
- No “clever” code without comments.
- Prefer configuration over custom code (use Views, ECA, Rules).