---
name: dcat-admin-plus
description: Apply this skill when writing, reviewing, or refactoring Dcat-plus Admin / Dcat Admin backend page code in this Laravel project. Use for App\Admin\Controllers, app/Admin/routes.php, admin menus, Grid/Form/Show CRUD pages, Dcat widgets, settings pages, uploads, modal forms, LazyRenderable, selectTable, admin_setting helpers, and framework-specific syntax or conventions for dcat-plus/laravel-admin. Do not use for app/Admin/Api backend API work.
---

# Dcat Admin Plus

## Overview

Use the local Dcat-plus Admin conventions in this project before applying generic Laravel admin patterns. The installed package is `dcat-plus/laravel-admin` and the admin code lives under `app/Admin`.

## First Steps

1. Inspect nearby files under `app/Admin` before writing new admin code.
2. Check `config/admin.php` for route prefix, namespace, auth, menu, upload, database model/table, and UI settings.
3. Check `vendor/dcat-plus/laravel-admin/src` when an API name or argument order is uncertain.
4. For broader syntax examples, read `references/dcat-patterns.md`.
5. For Dcat-plus demo-specific advanced examples, read `references/dcatplus-demo.md`.
6. For this project's current admin page map, read `references/project-admin-map.md`.
7. For verified local APIs and anti-patterns, read `references/local-api-and-antipatterns.md`.
8. For field selection and labels, read `references/field-mapping.md` and infer from migration comments first.
9. For a starter CRUD controller, copy from `assets/crud-controller.stub` and replace placeholders.
10. For row-level grid operations that need a modal form, copy from `assets/grid-row-modal-action.stub` and `assets/lazy-modal-form.stub`.

## Project Conventions

- Place admin page controllers in `app/Admin/Controllers` with namespace `App\Admin\Controllers`.
- Register admin routes in `app/Admin/routes.php` inside the existing `Route::group` that uses `config('admin.route.*')`.
- Prefer `Dcat\Admin\Http\Controllers\AdminController` for CRUD pages using `grid()`, `detail($id)`, and `form()`.
- Use `Dcat\Admin\Layout\Content` in `index(Content $content)` to set `header`, `description`, `breadcrumb`, and `body`.
- Use `Grid::make(new Model(), function (Grid $grid) { ... })` for list pages.
- Use `Form::make(new Model(), function (Form $form) { ... })` for create/edit pages.
- Use `Show::make($id, new Model(), function (Show $show) { ... })` for detail pages.
- Use `Dcat\Admin\Widgets\Form` for non-model settings/config forms and wrap them with `Card`, `Tab`, or `Modal` when needed.
- Keep labels and UI copy in Chinese when extending existing admin pages unless the surrounding feature is already English.
- Ignore `app/Admin/Api` for normal admin page tasks. The user has said backend admin API code is not useful for this skill.
- Add backend menus through the Dcat admin menu table/UI, not by hardcoding new menu entries in `app/Admin/bootstrap.php`.

## Common CRUD Shape

```php
<?php

namespace App\Admin\Controllers;

use App\Models\Example;
use Dcat\Admin\Form;
use Dcat\Admin\Grid;
use Dcat\Admin\Show;
use Dcat\Admin\Http\Controllers\AdminController;
use Dcat\Admin\Layout\Content;

class ExampleController extends AdminController
{
    public function index(Content $content)
    {
        return $content
            ->header('示例管理')
            ->description('列表')
            ->breadcrumb(['text' => '列表', 'url' => ''])
            ->body($this->grid());
    }

    protected function grid()
    {
        return Grid::make(new Example(), function (Grid $grid) {
            $grid->column('id')->sortable();
            $grid->column('name', '名称');
            $grid->column('status', '状态')->using(Example::$status_arr)->label([
                0 => 'danger',
                1 => 'success',
            ]);
            $grid->column('created_at')->date('Y-m-d');

            $grid->quickSearch(['name'])->placeholder('请输入名称');
            $grid->setActionClass(Grid\Displayers\Actions::class);

            $grid->filter(function (Grid\Filter $filter) {
                $filter->panel();
                $filter->expand(false);
                $filter->like('name', '名称')->width(3)->placeholder('请输入名称');
            });
        });
    }

    protected function detail($id)
    {
        return Show::make($id, new Example(), function (Show $show) {
            $show->field('id');
            $show->field('name', '名称');
            $show->field('created_at');
        });
    }

    protected function form()
    {
        return Form::make(new Example(), function (Form $form) {
            $form->display('id');
            $form->text('name', '名称')->required();
            $form->radio('status', '状态')->options(Example::$status_arr)->default(1);
        });
    }
}
```

Register it in `app/Admin/routes.php`:

```php
$router->resource('/examples', ExampleController::class);
```

When creating a new CRUD controller, prefer the reusable template at `assets/crud-controller.stub`, then adapt fields by reading the target model, migration comments, and closest sibling controller.

## Row Modal Actions

For table row operations such as audit, approve, reject, reset, verify, process, or confirm, prefer a Dcat `RowAction` that returns a `Modal` containing a lazy widget form. Start from:

- `assets/grid-row-modal-action.stub`
- `assets/lazy-modal-form.stub`

Then register the action in the target grid:

```php
$grid->actions(function (Grid\Displayers\Actions $actions) {
    $actions->append(new AuditAction());
});
```

Before implementing the form handler, inspect the target model and migration for the real status, remark, admin, and timestamp fields.

## Safety And Quality

- Do not invent Dcat method names. Verify unfamiliar APIs in `vendor/dcat-plus/laravel-admin/src` or official Dcat Admin 2.x docs.
- Prefer framework builders over custom Blade/HTML for CRUD pages, filters, actions, uploads, and setting forms.
- Keep database logic in Eloquent/query callbacks; avoid querying inside closures repeatedly if it can create N+1 behavior.
- Preserve existing admin auth guards and route middleware from `config/admin.php`.
- For passwords, use `customFormat(fn () => '')` on edit forms, ignore confirmation fields, hash during `saving`, and delete empty password input.
- For settings pages, use `admin_setting()` and `admin_setting_group()` consistently with existing `WebConfigController`.
- Run `php artisan config:clear` before tests. Use `composer test` for the full suite and `php artisan pest <file>` for targeted tests.

## Useful Local Examples

- `app/Admin/routes.php`: admin route registration.
- `app/Admin/Controllers/MemberUserController.php`: model CRUD page with Grid, filters, actions, Show, password handling, and Form hooks.
- `app/Admin/Controllers/WebConfigController.php`: settings page using widgets, tabs, cards, nested table fields, modal forms, and `JsonResponse`.
- `app/Admin/bootstrap.php`: global admin bootstrapping and CSS/JS extension examples. Do not add normal backend menus here.
- `config/admin.php`: route, auth, permission, upload, layout, and database conventions.
- Do not use `app/Admin/Api` as a source of patterns for ordinary Dcat admin pages.

## References

- Official documentation: https://dcat-admin.com/books/dcatplus-admin/#/
- Read `references/dcat-patterns.md` for compact syntax patterns and project-specific examples.
- Read `references/dcatplus-demo.md` for patterns extracted from `ycookies/dcatplus-demo`, including advanced Grid, Form, modal, LazyRenderable, layout, widget, and extension examples.
- Read `references/project-admin-map.md` for the admin discovery workflow, stable entry points, representative examples, and maintenance rules.
- Read `references/local-api-and-antipatterns.md` before using less common Dcat-plus helpers or when deciding what not to build.
- Read `references/field-mapping.md` when choosing `Grid`, `Form`, and `Show` fields from migration comments.
- Use `assets/crud-controller.stub` as the starting point for new model-backed admin CRUD controllers.
- Use `assets/grid-row-modal-action.stub` and `assets/lazy-modal-form.stub` for row-level audit/approve/reject/reset workflows that need a modal form.
