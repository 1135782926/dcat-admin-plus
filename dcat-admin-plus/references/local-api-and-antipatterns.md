# Local API And Anti-Patterns

Use this file to avoid hallucinating Dcat-plus methods and to keep agents focused on useful backend page work.

## Locally Verified Dcat-plus APIs

These APIs were found in the current installed package under `vendor/dcat-plus/laravel-admin/src`.

### Grid

- `Grid::withBorder(bool $value = true)`
- `Grid::fixColumns(int $head, int $tail = -1)`
- `Grid::combine(string $column, array $columnNames, ?string $label = null)`
- `Grid\Column::switchGroup(...)`
- `Grid\Column::progressBar(...)`
- `Grid\Column::code()`
- `Grid\Column::explode()`

### Grid Filter

- `Grid\Filter\AbstractFilter::selectTable(LazyRenderable $table)`
- `Grid\Filter\AbstractFilter::multipleSelectTable(LazyRenderable $table)`
- `Grid\Filter::withBorder(...)`

### Form

- `Form::dialog(?string $title = null)`
- `Form::multipleSteps()` via `Form\Steps\FormStepServiceProvider`
- `Form::selectTable(...)` via field registry
- `Form::multipleSelectTable(...)` via field registry
- `Form::embeds(...)`
- `Form::keyValue(...)`
- `Form::photo(...)`, `photos(...)`, and `iconimg(...)` via `Form\Extend\FormMedia\FormMediaServiceProvider`
- `Form::diyForm(...)` via `Form\Extend\Diyforms\DcatDiyFormServiceProvider`
- `ImageField::exampleImg($src)`

### Show And Widgets

- `Show\Field::video(...)`
- `Widgets\Table::withBorder()`

## Demo-Observed But Verify Before Use

The demo shows these patterns. They appear supported by local source or extension registration, but still inspect the implementation before using them in a user-facing feature:

- `mediaSelector(...)`
- `video(...)` as a form field
- `photos(...)->pageSize(...)->limit(...)->remove(...)`
- `photo(...)->path(...)->nametype(...)->remove(...)`
- `iconimg(...)->nametype(...)->remove(...)`
- `diyForm(...)->themeColor(...)`

## Anti-Patterns

- Do not use `app/Admin/Api` as a model for Dcat admin pages. The user has said admin API code is not useful here.
- Do not add backend API routes or controllers for a request that asks for a backend/admin page.
- Do not place Dcat admin page routes in `routes/web.php`; use `app/Admin/routes.php`.
- Do not use Filament, Nova, Backpack, OpenAdmin, or Laravel-admin APIs unless the user explicitly asks for a different framework.
- Do not hand-roll Blade CRUD pages when `Grid`, `Form`, `Show`, or Dcat widgets fit the task.
- Do not copy the demo extension namespace (`Dcat\Admin\DcatplusDemo`) into this app. Use `App\Admin\Controllers`.
- Do not copy demo fake-data controllers directly into production pages. Convert examples into model/repository-backed code.
- Do not invent Dcat-plus method names. Search `vendor/dcat-plus/laravel-admin/src` first.
- Do not change `config/admin.php` route/auth/permission settings casually; read the existing value and preserve it unless the request is specifically about configuration.
- Do not create new setting groups without adding the hidden `group_name` field and matching save handling.

## Preferred Decisions

- For model CRUD pages, start from `MemberUserController`.
- For settings/config pages, start from `WebConfigController`.
- For dashboard/widget pages, start from `HomeController` and then consult `dcatplus-demo.md`.
- For advanced grid/form widgets, use `dcatplus-demo.md`, then verify local vendor source.
- For uploads, prefer the existing `photo()->nametype('datetime')->remove(true)` style unless the field requires multiple files.
