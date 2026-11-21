# Codex Local Guidelines (CI4 API Starter)

## CRUD Creation Preference
- For new CRUD resources, prefer starting with:
  - `php spark make:crud {Resource} --domain {Domain} --route {slug}`
- This is a **recommended default**, not a mandatory rule.
- Manual CRUD file creation is valid when the task requires custom structure or the user requests it.

## Consistency Follow-ups After Scaffold
- Keep controllers thin (`ApiController` + `serviceName`).
- Register service in `app/Config/Services.php` when needed.
- Add/adjust routes in `app/Config/Routes.php`.
- Keep i18n parity (`app/Language/en` and `app/Language/es`).
- Add/update Unit/Integration/Feature tests.
