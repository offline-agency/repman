# Testing

The Composer scripts of the project:

- `composer phpunit:unit`, `composer phpunit:integration` and `composer phpunit:functional` run the single PHPUnit suites (integration and functional tests need PostgreSQL, see `DATABASE_URL`)
- `composer phpunit` runs all of them
- `bin/test-database run` starts a throwaway PostgreSQL in Docker and runs the integration suite; `REPMAN_TEST_PG_VERSION=19 bin/test-database run` picks the PostgreSQL major version (17 by default)
- `composer check-cs` checks the coding style (PHP-CS-Fixer) and `composer fix-cs` fixes it
- `composer phpstan` runs PHPStan at level `max`
- `composer tests` runs the whole quality pipeline

The GitHub Actions workflow runs the test suites on PHP 8.4, 8.5 and 8.6, each with PostgreSQL 17, 18 and 19 (nine combinations).
The coding style check runs on PHP 8.4 only, because PHP-CS-Fixer does not support PHP 8.6 syntax yet.
