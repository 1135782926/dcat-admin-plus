# Project Admin Discovery Guide

Use this guide to discover Dcat-plus Admin backend pages in this project. Do not treat this file as a complete live inventory; source code is authoritative. This file intentionally ignores `app/Admin/Api`; do not use backend API controllers as examples for normal admin page work.

## Dynamic Discovery Workflow

Before adding or changing an admin page:

1. Read `app/Admin/routes.php` to find current page routes and naming style.
2. List `app/Admin/Controllers` to find sibling controllers and representative examples.
3. Read the closest sibling controller before writing new `Grid`, `Form`, `Show`, widget, or settings code.
4. Read `app/Admin/bootstrap.php` when the change involves global assets or admin boot behavior.
5. Read `config/admin.php` when the change involves route prefix, namespace, middleware, auth, permissions, upload, layout, or built-in admin models.
6. Ignore `app/Admin/Api` unless the user explicitly asks for backend API work.

Useful commands:

```powershell
Get-ChildItem -Recurse -File app\Admin\Controllers
Get-Content app\Admin\routes.php
rg -n "admin_setting_group\(|Grid::make|Form::make|Show::make|new WidgetsForm|Tab::make|Modal::make|Card::make" app\Admin
```

## Stable Admin Entry Points

- `app/Admin/routes.php`: ordinary Dcat admin page routes. Inspect this first when discovering or registering pages.
- `app/Admin/Controllers`: ordinary Dcat admin page controllers.
- `app/Admin/bootstrap.php`: admin bootstrapping and places to register global CSS/JS if needed.
- `config/admin.php`: route prefix, namespace, middleware, auth, permissions, upload, layout, and built-in admin table/model names.

The configured page namespace is `App\Admin\Controllers`, and routes are registered inside a group shaped like:

```php
Route::group([
    'prefix'     => config('admin.route.prefix'),
    'namespace'  => config('admin.route.namespace'),
    'middleware' => config('admin.route.middleware'),
], function (Router $router) {
    // admin page routes
});
```

Use `app/Admin/routes.php` for new admin pages. Do not add Dcat admin page routes to `routes/web.php` unless the user explicitly asks for a non-admin page.

## Menu Convention

Backend menus are managed through the Dcat admin menu table/UI. Do not hardcode normal page menu entries in `app/Admin/bootstrap.php` or extension-style `$menu` arrays. After adding a new admin route/controller, the menu entry should be created or updated through the admin menu data/table workflow.

Use `config('admin.database.menu_table')` and the configured menu model only if a task explicitly asks to seed or migrate menu data. Otherwise, leave menu creation to the admin UI/table process.

## Representative Examples

These files are examples, not a complete list of pages:

- `MemberUserController`: model CRUD page; use as the default local example for `Grid`, `Show`, `Form`, filters, quick search, row action display class, and password handling.
- `WebConfigController`: settings/config page; use as the default local example for `Widgets\Form`, `Tab`, `Card`, `Modal`, `NestedForm`, `admin_setting_group()`, and `JsonResponse`.
- `HomeController`: dashboard/home page; use as the default local example for `Content`, `Row`, `Column`, `Alert`, `Card`, `Calendar`, `CoverCard`, and `ListGroup`.
- `OpenApiDocsController`: simple custom `Content` page.
- `AuthController`: extends Dcat's base auth controller for admin login behavior.

Prefer the closest sibling controller over these representative examples when a closer match exists.

## Dashboard Metrics

`app/Admin/Metrics/Examples` contains metrics widgets used by the dashboard. Inspect this directory when adding dashboard cards or metrics. For richer widget variants, read `dcatplus-demo.md`.

## Settings Groups

`WebConfigController` stores grouped settings with `admin_setting_group($groupName)` and `admin_setting_group($groupName, $data)`. Discover current groups from source rather than relying on this file as an inventory:

```powershell
rg -n "admin_setting_group\(" app\Admin\Controllers\WebConfigController.php
```

Current representative groups include:

- `sys_setting`
- `web_setting`
- `sms_mail`
- `oss`
- `wx_pay_config`
- `wx_pay_isv`
- `wx_gzh`
- `wxmin`
- `wxopen`
- `qywx`
- `platform_fuwu_info`
- `invoice_configs`

The group list may grow over time. When adding a new settings tab, follow the existing pattern:

```php
$formdata = admin_setting_group('group_name');
$form = new WidgetsForm($formdata);
$form->action('web-config/save');
$form->confirm('确认已经填写完整了吗？');
$form->hidden('group_name')->value('group_name');
$form->disableResetButton();
return Card::make('标题', $form);
```

## Upload Style

The project already uses Dcat-plus media fields:

```php
$form->photo('web_logo', '网站logo')
    ->nametype('datetime')
    ->remove(true)
    ->help('单图，可删除,文件重命名方式:datetime');
```

Prefer this style for admin settings uploads. Verify storage behavior in `config/admin.php` before changing upload paths or disks.

## CRUD Page Style

Use the closest sibling controller first. If there is no closer example, use `MemberUserController` as the default CRUD template:

- `index(Content $content)` returns `header`, `description`, `breadcrumb`, and `body($this->grid())`.
- `grid()` uses `Grid::make(new Model(), function (Grid $grid) { ... })`.
- Add `quickSearch()` for common text fields.
- Use `$grid->filter()` with `$filter->panel()` and `$filter->expand(false)`.
- Use `Grid\Displayers\Actions::class` for icon row actions when matching existing style.
- `detail($id)` uses `Show::make($id, new Model(), ...)`.
- `form()` uses `Form::make(new Model(), ...)`.

For new model-backed CRUD controllers, start from `assets/crud-controller.stub` and replace:

- `{{ model }}` with the model class basename, such as `MemberUser`.
- `{{ controller }}` with the controller class basename, such as `MemberUserController`.
- `{{ title }}` with the Chinese admin page title.

Then register a route in `app/Admin/routes.php`, usually:

```php
$router->resource('/kebab-resource-name', ResourceController::class);
```

Use kebab-case route URIs to match the existing `/member-user` style.

Password edit pattern:

- On edit, render password with `customFormat(fn () => '')`.
- Add `password_confirmation`, then `$form->ignore(['password_confirmation'])`.
- Hash in `$form->saving()`.
- Use `$form->deleteInput('password')` when the password field is empty.

## Row Modal Action Style

Use row modal actions for table row workflows such as audit, approve, reject, verify, reset password, process, or confirm.

Start from these templates:

- `assets/grid-row-modal-action.stub`
- `assets/lazy-modal-form.stub`

Register the action in the target grid:

```php
$grid->actions(function (Grid\Displayers\Actions $actions) {
    $actions->append(new AuditAction());
});
```

The action should pass the row key through `payload(['id' => $this->getKey()])`. The lazy form should:

- Implement `Dcat\Admin\Contracts\LazyRenderable`.
- Use `Dcat\Admin\Traits\LazyWidget`.
- Define `handle(array $input)` for persistence and response.
- Define `form()` for fields.
- Define `default()` when default field values are helpful.
- Return `$this->success(...)->refresh()` after successful changes.

Before writing the handler, inspect the target model, migration, and sibling code for real field names such as `status`, `audit_status`, `verify_status`, `audit_remark`, `audit_at`, or `audit_admin_id`.

## Dashboard Page Style

Use the closest dashboard/widget example first. If there is no closer example, `HomeController` composes dashboard content directly with Dcat widgets:

- Use `Alert::make(...)->info()` for intro notices.
- Use `$content->row(function (Row $row) { ... })` for dashboard layout.
- Use nested `Column` callbacks for stacked sidebar widgets.
- Use `Card::make($widget->render())` when wrapping widget output.
- Use `CoverCard::make()->add(...)->bg(...)->avatar(...)` for visual cards.
- Use `ListGroup::make()->add(...)` for environment/package info.

Prefer Dcat widgets over custom Blade for dashboard blocks unless the content truly needs a custom view.

## Explicit Non-Goals

- Do not build or refactor `app/Admin/Api` unless the user explicitly asks for that exact area.
- Do not infer backend API conventions from this skill.
- Do not add API routes when the request is for an admin page, settings tab, grid, form, or menu.

## Maintenance Rule

Do not update this skill just because a new admin page is added. Update this skill only when the project changes its admin conventions, Dcat-plus version assumptions, settings persistence pattern, upload style, routing style, or other reusable guidance.
