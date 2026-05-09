Security & Static Analysis

PHPStan (Larastan)
- Run locally: vendor/bin/phpstan analyse --memory-limit=1G
- To generate a baseline: vendor/bin/phpstan analyse --generate-baseline

Pre-commit hooks
- Enable project hooks: git config core.hooksPath .githooks
- The pre-commit hook checks for common secret patterns before allowing commits.

CI
- The `security-scan` workflow runs `composer audit`, `npm audit`, gitleaks, and PHPStan on PRs/pushes.

Notes
- After adding Larastan, run `composer install --dev` locally and fix issues progressively using a baseline if necessary.