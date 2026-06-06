# Dcat-plus Admin Patterns

Use these patterns when creating or changing admin code in this project.

## Package Context

- Composer package: `dcat-plus/laravel-admin`.
- Installed version in this project: `2.0.12`.
- Source package homepage: `https://github.com/ycookies/dcat-plus-admin`.
- Official demo extension: `https://github.com/ycookies/dcatplus-demo`. Read `dcatplus-demo.md` when the task involves advanced components or Dcat-plus-only helpers.
- The package is a Dcat Admin derivative; when Dcat-plus-specific docs are absent, use Dcat Admin 2.x docs and verify the local vendor source.

## Routing

Admin routes belong in `app/Admin/routes.php`:

```php
Admin::routes();

Route::group([
    'prefix'     => config('admin.route.prefix'),
    'namespace'  => config('admin.route.namespace'),
    'middleware' => config('admin.route.middleware'),
], function (Router $router) {
    $router->get('/', 'HomeController@index');
    $router->resource('/member-user', MemberUserController::class);
});
```

Use controller strings for existing style (`'WebConfigController@index'`) or class constants where already present.

## Content Pages

```php
public function index(Content $content)
{
    return $content
        ->header('页面标题')
        ->description('列表')
        ->breadcrumb(['text' => '列表', 'url' => ''])
        ->body($this->grid());
}
```

For non-CRUD pages, return widgets or cards from helper methods and attach them with `body()`.

## Grid

```php
return Grid::make(new Model(), function (Grid $grid) {
    $grid->column('id')->sortable();
    $grid->column('avatar', '头像')->image('', 44, 44);
    $grid->column('status', '状态')->using(Model::$status_arr)->label([
        0 => 'danger',
        1 => 'success',
    ]);
    $grid->column('created_at')->date('Y-m-d');

    $grid->quickSearch(['name', 'phone'])->placeholder('请输入关键字');
    $grid->setActionClass(Grid\Displayers\Actions::class);

    $grid->actions(function (Grid\Displayers\Actions $actions) {
        // $actions->disableDelete();
        // $actions->disableEdit();
        // $actions->disableQuickEdit();
        // $actions->disableView();
    });

    $grid->filter(function (Grid\Filter $filter) {
        $filter->panel();
        $filter->expand(false);
        $filter->like('name', '名称')->width(3)->placeholder('请输入名称');
        $filter->equal('status', '状态')->select(Model::$status_arr)->width(3);
    });
});
```

Prefer `quickSearch()` for common fuzzy search fields and panel filters for explicit advanced conditions.

### Cloud Storage Images (COS/OSS/S3)

When images are stored in cloud storage (e.g., Tencent COS, Alibaba OSS, AWS S3), use `display()` to generate the full URL first, then chain `image()` to render:

```php
use Illuminate\Support\Facades\Storage;

// Tencent COS
$grid->column('image', '图片')->display(function ($value) {
    return Storage::disk('cos')->url($value);
})->image();

// Alibaba OSS
$grid->column('image', '图片')->display(function ($value) {
    return Storage::disk('oss')->url($value);
})->image();

// AWS S3
$grid->column('image', '图片')->display(function ($value) {
    return Storage::disk('s3')->url($value);
})->image();
```

This pattern stores relative paths in the database (e.g., `images/xxx.png`) and generates full URLs dynamically for display. The same pattern works for `Show` pages:

```php
$show->field('image', '图片')->unescape()->as(function ($value) {
    return '<img src="' . Storage::disk('cos')->url($value) . '" width="300">';
});
```

## Form

```php
return Form::make(new Model(), function (Form $form) {
    $form->display('id');
    $form->text('name', '名称')->required();
    $form->image('avatar', '头像');
    $form->radio('status', '状态')->options(Model::$status_arr)->default(1);

    $form->saving(function (Form $form) {
        // Normalize or hash values before persistence.
    });
});
```

Password edit pattern:

```php
$id = $form->getKey();

if ($id) {
    $form->password('password', trans('admin.password'))
        ->minLength(5)
        ->maxLength(20)
        ->customFormat(function () {
            return '';
        });
} else {
    $form->password('password', trans('admin.password'))
        ->required()
        ->minLength(5)
        ->maxLength(20);
}

$form->password('password_confirmation', '确认密码')
    ->same('password')
    ->required();

$form->ignore(['password_confirmation']);

$form->saving(function (Form $form) {
    if ($form->password && $form->model()->get('password') != $form->password) {
        $form->password = bcrypt($form->password);
    }

    if (! $form->password) {
        $form->deleteInput('password');
    }
});
```

## Show

```php
return Show::make($id, new Model(), function (Show $show) {
    $show->field('id');
    $show->field('name', '名称');
    $show->field('created_at');
});
```

Use `Show` for simple details and disable buttons through `Show` tools when a detail page should be read-only.

## Widget Settings Forms

Use `Dcat\Admin\Widgets\Form` for forms not backed by a single Eloquent CRUD resource:

```php
$formdata = admin_setting_group('web_setting');
$form = new WidgetsForm($formdata);
$form->confirm('确认已经填写完整了吗？');
$form->action('web-config/save');
$form->hidden('group_name')->value('web_setting');
$form->text('web_name', '网站名称');
$form->photo('web_logo', '网站logo')
    ->nametype('datetime')
    ->remove(true)
    ->help('单图，可删除,文件重命名方式:datetime');
$form->disableResetButton();

return Card::make('网站信息', $form);
```

Tabs:

```php
$tab = Tab::make();
$tab->add('网站信息', $this->tabWeb(), false, 'setting-tabWeb');
return $tab->withCard();
```

Nested table fields:

```php
$form->table('mail_template', '邮件内容模板', function (NestedForm $table) {
    $table->text('mail_template_name', '模板名')->required();
    $table->textarea('mail_template_contents', '模板内容')->required();
});
```

Modal:

```php
$modal = Modal::make()
    ->lg()
    ->title('测试短信')
    ->body($form2)
    ->button('<button class="btn btn-white btn-outline">测试短信</button>');
```

## Json Responses

For widget form submissions, prefer `Dcat\Admin\Http\JsonResponse`:

```php
return JsonResponse::make()
    ->success('保存成功')
    ->refresh();
```

Throw `Dcat\Admin\Exception\ApiException` for admin API validation or domain errors where existing code does so.

## Assets And Bootstrap

Use `app/Admin/bootstrap.php` for global admin customizations:

```php
Admin::css('/packages/example/css/styles.css');
Admin::js('/packages/example/js/main.js');

Admin::menu(function (\Dcat\Admin\Layout\Menu $menu) {
    // Add or adjust menu entries when needed.
});
```

## Verification Checklist

- Confirm imports use `Dcat\Admin\...` classes, not Laravel Nova/Filament/OpenAdmin classes.
- Confirm routes are inside the admin route group and match `config('admin.route.namespace')`.
- Confirm model CRUD controllers extend `AdminController`.
- Confirm widget forms have an `action()` and hidden grouping fields if saving grouped settings.
- Confirm uploads use existing field style (`image`, `photo`, `file`) and existing upload config.
- Run `php artisan config:clear` before tests.
