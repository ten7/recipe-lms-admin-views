# recipe-lms-admin-views

Drupal recipe that provides common administrative views for Drupal LMS.

## What it installs

- `drupal/views_bulk_operations` — bulk actions on Views results
- `drupal/views_bulk_edit` — bulk edit entities from a View
- `drupal/group_action` — bulk group membership actions

## Usage

In your project's `composer.json`, add the VCS source:

```json
"repositories": [
  {
    "type": "vcs",
    "url": "https://github.com/ten7/recipe-lms-admin-views"
  }
]
```

Then require and apply:

```bash
composer require ten7/recipe-lms-admin-views
drush recipe recipes/recipe-lms-admin-views
```

### Testing an unreleased version

To use the recipe before a tagged release, require the branch directly:

```bash
composer require ten7/recipe-lms-admin-views:dev-main
```

## Versioning

This package follows semantic versioning. Releases are tagged on `main`.
