# AI Agent Instructions

## Repository purpose

This repository is the `NoticeBoardBundle` / `RecipeBundle` Symfony bundle. It is
intended to be copied or mounted into a Symfony 6 host application as
`src/NoticeBoardBundle`; it is not a complete standalone Symfony application.

Keep the historical model names (`NoticeBoards` and `NoticeBoardNotices`) unless
a change explicitly includes the associated controller, repository, Doctrine,
Twig, and routing migrations.

## Project structure

- `Controller/`: Symfony controllers and recipe/category request flows.
- `Entity/`: Doctrine entity classes.
- `Repository/`: Doctrine repositories.
- `Resources/config/`: routes, services, Twig, and Doctrine YAML mappings.
- `Resources/views/`: Twig templates, grouped under the bundle `Default/` view.
- `Resources/translations/`: translation resources.
- `Resources/public/`: distributable web assets. Treat minified libraries and
  bundled third-party assets as generated/vendor content unless the task
  specifically targets them.
- `Tests/`: bundle tests.

## Working conventions

- Preserve the `App\NoticeBoardBundle` namespace and the
  `@NoticeBoardBundle/...` Twig namespace.
- Use Doctrine entity classes and `ManagerRegistry` for new persistence code.
- Keep entity field names and relationships synchronized with
  `Resources/config/doctrine/*.orm.yml`.
- Update `Resources/config/routing.yml` whenever a controller action is added,
  removed, or renamed, and ensure route names match generated links.
- Use Twig forms and escaped template output. Do not mark user-authored recipe
  content safe unless there is a documented, reviewed reason.
- Do not commit database dumps, uploaded recipe images, secrets, host-application
  configuration, or `vendor/` dependencies.
- Make focused changes. Avoid broad modernization or style-only rewrites when
  fixing a specific issue, because this is an older bundle with legacy names.
- Prefer reusable controller/repository helpers over duplicating database queries
  and preserve existing behavior unless the requested change says otherwise.

## Installation and host integration

Follow `README.md` for host setup. In particular, a host Symfony application
must register this bundle, import `Resources/config/routing.yml`, configure the
Twig `NoticeBoardBundle` path, install required packages, and apply the Doctrine
schema.

The repository has no root `composer.json`, `bin/console`, frontend build
manifest, or checked-in database. Run Symfony commands from the host
application, not from this bundle directory.

Useful host commands are:

```bash
php bin/console lint:yaml src/NoticeBoardBundle/Resources/config/
php bin/console lint:twig src/NoticeBoardBundle/Resources/views/
php bin/console doctrine:schema:update --dump-sql
php bin/console doctrine:schema:update --force
php bin/console assets:install
php bin/phpunit
```

Only run `doctrine:schema:update --force` against a database intended for that
change.

## Validation

- For PHP changes, at minimum run `php -l` on every changed PHP file.
- For configuration changes, validate the affected YAML with the host Symfony
  console or a YAML parser.
- For Twig changes, run the host application's `lint:twig` command.
- For functional changes, use a configured host app to exercise the affected
  route and add or update the closest test under `Tests/`.
- If a standalone validation command cannot run because this is a bundle,
  report that limitation and the checks that were performed.
