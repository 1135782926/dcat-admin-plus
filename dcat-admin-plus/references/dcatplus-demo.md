# Dcat-plus Demo Patterns

Patterns extracted from `ycookies/dcatplus-demo` at commit `96ac1e8`. Use these when building richer Dcat-plus Admin pages or when a method appears in the demo but not in ordinary Dcat Admin examples. Verify local package support in `vendor/dcat-plus/laravel-admin/src` before using a pattern in production code.

## Demo Extension Structure

The demo is a Dcat Admin extension package:

```json
{
  "autoload": {
    "psr-4": {
      "Dcat\\Admin\\DcatplusDemo\\": "src/"
    }
  },
  "extra": {
    "dcat-admin": "Dcat\\Admin\\DcatplusDemo\\DcatplusDemoServiceProvider"
  }
}
```

Its service provider extends `Dcat\Admin\Extend\ServiceProvider` and declares extension assets and menu entries:

```php
class DcatplusDemoServiceProvider extends ServiceProvider
{
    protected $js = ['js/index.js'];
    protected $css = ['css/index.css'];

    protected $menu = [
        [
            'title' => 'Dcat-plus 示例大全',
            'uri'   => 'dcatplus-demo',
            'icon'  => 'feather icon-monitor',
        ],
        [
            'parent' => 'Dcat-plus 示例大全',
            'title'  => '数据表格',
            'icon'   => 'feather icon-grid',
            'uri'    => '',
        ],
    ];

    public function settingForm()
    {
        return new Setting($this);
    }
}
```

For this project, prefer `app/Admin/bootstrap.php` and `app/Admin/routes.php` unless creating a reusable Dcat extension package.

## Demo Routes

The demo groups routes under a prefix and uses controller strings or class references:

```php
Route::prefix('dcatplus-demo')
    ->namespace('Dcat\\Admin\\DcatplusDemo\\Http\\Controllers')
    ->group(function () {
        Route::get('/', DcatplusDemoController::class.'@index');
        Route::resource('grid', 'Full\\GridController', ['except' => ['create', 'show', 'destroy']]);
        Route::get('form/step', 'Full\\StepFormController@index');
        Route::post('form/step', 'Full\\StepFormController@store');
    });
```

Inside this app, register routes inside the existing admin group in `app/Admin/routes.php` so the configured prefix, namespace, and middleware stay consistent.

## Non-Model Grid Data

Use `new Grid(null, ...)` plus `model()->setData()` for generated or API-backed arrays:

```php
return new Grid(null, function (Grid $grid) {
    $grid->number();
    $grid->column('id')->code()->sortable();
    $grid->column('label')->explode()->label();
    $grid->column('progressBar')->progressBar()->sortable();
    $grid->column('select')->select(['GET', 'POST', 'PUT', 'DELETE']);
    $grid->column('switch')->switch();
    $grid->column('checkbox')->checkbox(['GET', 'POST', 'PUT', 'DELETE']);

    $grid->model()->setData($rows);
    $grid->disableCreateButton();
    $grid->disableActions();
    $grid->disableBatchDelete();
    $grid->disablePagination();
});
```

Use a repository class instead of `null` when the dataset needs query/filter/pagination semantics.

## Advanced Grid Displayers

Useful column displayers from the demo:

```php
$grid->column('expand')
    ->display('展开')
    ->expand(PostTable::make());

$grid->column('switchGroup')
    ->if(fn () => $this->id !== 1)
    ->switchGroup(['is_new', 'is_hot', 'published'])
    ->else()
    ->display('<i>None</i>');

$grid->column('avgYearCost')->display('异步表格')->modal('弹窗标题', UserTable::make());
```

Use `expand()` and `modal()` with `LazyRenderable` classes for expensive nested content.

## Advanced Grid Layout

The demo uses several Dcat-plus grid enhancements:

```php
$grid->showColumnSelector();
$grid->combine('avgCost', ['avgMonthCost', 'avgQuarterCost', 'avgYearCost'])->help('提示信息演示');
$grid->tableCollapse(false);
$grid->withBorder();
$grid->fixColumns(2);
$grid->column('room_name')->width('140')->setAttributes(['mergeRows' => '1']);
$grid->rowSelector()->style('success')->click();
```

Use these only when the data shape needs them:

- `combine()` for grouped headers.
- `setAttributes(['mergeRows' => '1'])` for merge-row reports.
- `fixColumns(2)` for wide tables.
- `withBorder()` for dense report tables.
- `tableCollapse(false)` to keep table sections open.

## Grid Filters And Select Tables

The demo uses rich filters:

```php
$grid->filter(function (Grid\Filter $filter) {
    $group = function (Grid\Filter\Group $group) {
        $group->equal('等于');
        $group->gt('大于');
        $group->lt('小于');
        $group->like('包含');
        $group->match('正则');
    };

    $filter->group('id', $group)->width('350px');
    $filter->group('date', $group)->date()->width('350px');
    $filter->between('between', 'Between')->datetime();
    $filter->equal('user', 'User')
        ->selectTable(UserTable::make())
        ->title('User')
        ->model(Administrator::class)
        ->width('300px');
});
```

For relation-heavy selects, prefer a dedicated `LazyRenderable` grid such as `UserTable`.

## SelectTable LazyRenderable

```php
use Dcat\Admin\Grid;
use Dcat\Admin\Grid\LazyRenderable;

class UserTable extends LazyRenderable
{
    public function grid(): Grid
    {
        return Grid::make(new Administrator(), function (Grid $grid) {
            $grid->column('id', 'ID')->sortable();
            $grid->column('username');
            $grid->column('name');
            $grid->quickSearch(['id', 'username', 'name']);
            $grid->paginate(10);
            $grid->disableActions();
        });
    }
}
```

Then bind it in a form:

```php
$form->selectTable('user_id', '用户')
    ->title('User')
    ->from(UserTable::make())
    ->model(Administrator::class, 'id', 'name');

$form->multipleSelectTable('user_ids', '用户')
    ->title('User')
    ->max(4)
    ->from(UserTable::make())
    ->model(Administrator::class, 'id', 'name');
```

## Dcat-plus Form Fields

The demo shows many fields beyond plain text/select:

```php
$form->icon('icon', 'icon');
$form->rate('rate', 'rate')->addElementClass(['rate01', 'rateok'], false);
$form->decimal('decimal', 'decimal');
$form->currency('currency', 'currency');
$form->switch('switch', 'switch')->default(1);
$form->tags('keywords');
$form->listbox('listbox', 'listbox')->options($names);
$form->editor('editor', 'editor');
$form->markdown('markdown', 'markdown');
$form->keyValue('keyValue1', '键值对象')->setKeyLabel('键名')->setValueLabel('键值');
$form->embeds('embeds', '固定键值对象', function ($form) {
    $form->text('key1')->required();
    $form->email('key2')->required();
});
$form->list('list_name', '一维数组')->max(10)->min(5);
$form->array('column_name', '二维数组', function ($table) {
    $table->text('key');
    $table->text('value');
})->saveAsJson();
```

Commented demo fields that may exist in Dcat-plus and should be verified locally before use:

```php
$form->iconimg('rights_icon', '图标')->nametype('datetime')->remove(true);
$form->photo('photo1', '图片1')->nametype('datetime')->remove(true);
$form->photos('photo4', '图片4')->limit(9)->remove(true);
$form->video('video1', '视频1')->path('video')->nametype('uniqid')->remove(true);
$form->mediaSelector('images', '系列图片')->options(['length' => 10, 'type' => 'image']);
```

The current project already uses `photo()->nametype()->remove()` in `WebConfigController`; follow that local style for uploads.

## Dynamic Forms

Use `when()` on radio, checkbox, select, and multipleSelect fields to show conditional fields:

```php
$form->radio('mode', '登陆方式')
    ->options([1 => '账号登陆', 2 => 'token登陆'])
    ->when([1], function (Form $form) {
        $form->text('account')->required();
        $form->text('password')->required();
    })
    ->when([2], function (Form $form) {
        $form->text('token')->required();
    })
    ->default(2);
```

The demo also uses `tab()` around conditional examples for clearer grouping.

## Form Layouts

Column layout:

```php
$form->column(6, function (Form $form) {
    $form->text('name')->required();
});
$form->column(6, function (Form $form) {
    $form->image('avatar');
});
```

Row layout:

```php
$form->row(function ($form) {
    $form->width(3)->text('name')->required();
    $form->width(3)->date('born')->required();
    $form->width(12)->textarea('remark');
});
```

Block layout:

```php
$form->block(8, function (Form\BlockForm $form) {
    $form->title('基本设置');
    $form->showFooter();
    $form->width(9, 2);
    $form->column(6, fn (Form\BlockForm $form) => $form->text('name'));
});
```

Tab layout:

```php
$form->tab('Basic info', function (Form $form) {
    $form->text('username');
})->tab('Profile', function (Form $form) {
    $form->image('avatar');
});
```

Use these to keep long admin forms scannable instead of creating multiple unrelated pages.

## Step Forms

Use `multipleSteps()` for multi-page workflows:

```php
return new Form(null, function (Form $form) {
    $form->title('分步表单');
    $form->action('dcatplus-demo/form/step');
    $form->disableListButton();

    $form->multipleSteps()
        ->remember()
        ->width('950px')
        ->add('基本信息', function (StepForm $step) {
            $step->text('name', '姓名')->required()->maxLength(20);
            $step->radio('sex', '性别')->options(['未知', '男', '女'])->default(0);
        })
        ->add('地址', function (StepForm $step) {
            $step->text('address', '街道地址');
        })
        ->done(function () use ($form) {
            return view('admin::form.steps.completion-page', [
                'title' => '操作成功',
                'createUrl' => $form->resource(0),
                'backUrl' => $form->resource(0),
            ]);
        });
});
```

On store:

```php
return $this->form()->saving(function (Form $form) {
    $form->multipleSteps()->flushStash();

    return response(
        $form->multipleSteps()->done()->render()
    );
})->store();
```

## Dialog Forms

Use `Form::dialog()` for non-iframe create/edit form popups:

```php
Form::dialog('新增角色')
    ->click('.create-form')
    ->url('auth/roles/create')
    ->width('700px')
    ->height('650px')
    ->success('Dcat.reload()');

Form::dialog('编辑角色')
    ->click('.edit-form')
    ->success('Dcat.reload()');
```

When binding multiple buttons with one class, put each target URL in the button `data-url` attribute.

## RowAction With Modal Form

Use a `RowAction` when a grid row needs a custom modal workflow:

```php
use Dcat\Admin\Grid\RowAction;
use Dcat\Admin\Widgets\Modal;

class ResetPassword extends RowAction
{
    protected $title = '修改密码';

    public function render()
    {
        $form = ResetPasswordForm::make()->payload(['id' => $this->getKey()]);

        return Modal::make()
            ->lg()
            ->title($this->title)
            ->body($form)
            ->button($this->title);
    }
}
```

Pair it with a lazy widget form:

```php
use Dcat\Admin\Contracts\LazyRenderable;
use Dcat\Admin\Traits\LazyWidget;
use Dcat\Admin\Widgets\Form;

class ResetPasswordForm extends Form implements LazyRenderable
{
    use LazyWidget;

    public function handle(array $input)
    {
        $id = $input['id'] ?? null;

        if (! $id) {
            return $this->error('参数错误');
        }

        return $this->success('密码修改成功');
    }

    public function form()
    {
        $this->password('password')->required();
        $this->password('password_confirm')->same('password');
        $this->hidden('id')->attribute('id', 'reset-password-id');
    }

    public function default()
    {
        return [
            'password' => '',
            'password_confirm' => '',
        ];
    }
}
```

## Modals And Lazy Content

The demo uses `Modal::make()` with plain content, lazy charts, lazy forms, and lazy grids:

```php
Modal::make()
    ->lg()
    ->delay(300)
    ->title('异步加载 - 表格')
    ->body(UserTable::make())
    ->button('<button class="btn btn-white"><i class="feather icon-grid"></i> 异步加载</button>');
```

Use `delay()` when the lazy-loaded content has charts or scripts that need loading time.

## Layout And Content

`Content` can compose rows and columns without Blade:

```php
$content->row(Alert::make('示例说明', '标题')->success());
$content->row(function (Row $row) {
    $row->column(4, new TotalUsers());
    $row->column(4, new NewUsers());
    $row->column(4, new NewDevices());
});
```

Nested layout:

```php
$content->row(function (Row $row) {
    $row->column(9, function (Column $column) {
        $column->row(function (Row $row) {
            $row->column(4, $contentA);
            $row->column(4, $contentB);
        });
    });
    $row->column(3, $sidebar);
});
```

## Widgets Inventory

The demo includes examples for these widgets and components. Prefer these Dcat widgets over hand-written HTML when building admin pages:

- `Alert`, `Callout`, `Box`, `Card`, `CoverCard`, `PricingCard`, `DataCard`
- `Tab`, `Dropdown`, `Navbar`, `NavList`, `ListGroup`
- `Modal`, `Dialog`, `Layer`, `Tooltip`, `Loading`
- `Table`, `MediaList`, `Timeline`, `InfoList`
- Metrics widgets such as `Card`, `Line`, `Donut`, `Bar`, `Round`, `RadialBar`, `SingleRound`

When using a widget for the first time, inspect the corresponding demo controller under `src/Http/Controllers/Components` or `src/Http/Controllers/Metrics/Examples`.
