# Field Mapping By Migration Comments

Use migration field comments as the primary signal when generating Dcat-plus Admin `Grid`, `Form`, and `Show` fields. The field name and database type are secondary signals. Always inspect the model, migration, casts, and closest sibling controller before finalizing.

## Discovery Workflow

1. Find the model table from the model's `$table` or Laravel naming convention.
2. Read the table migration and collect each column's `comment(...)`, type, nullable/default, and indexes.
3. Use the Chinese comment as the admin label.
4. Prefer comments over raw column names for UI copy.
5. For ambiguous enum/status fields, look for model arrays such as `$status_arr`, casts, constants, or sibling controller usage.
6. Keep technical columns out of create/edit forms unless useful: `id`, `created_at`, `updated_at`, `deleted_at`, tokens, remember tokens, password hashes, and internal counters.

Useful command:

```powershell
rg -n "Schema::create|comment\(" database\migrations
```

## Grid Defaults

- Show `id` first with `sortable()`.
- Show concise business fields from comments.
- Use `date('Y-m-d')` for date/time display unless full precision matters.
- Add `quickSearch()` for comment/name fields such as `名称`, `用户名`, `昵称`, `手机`, `邮箱`, `标题`, `编号`.
- Add panel filters for common searchable fields and status/type fields.
- Use `sortable()` for `排序`, `金额`, `余额`, `积分`, and timestamp fields.
- Avoid showing long text, JSON blobs, password fields, tokens, and internal flags unless requested.

## Form Defaults

- Use required fields based on migration nullable/default and business meaning.
- Use comment text as label.
- Use `display('id')`, `display('created_at')`, and `display('updated_at')` for edit pages when useful.
- Do not include password hash fields directly; use the password edit pattern from `project-admin-map.md`.
- For foreign-key-like fields, prefer `select()` or `selectTable()` only after inspecting related models and sibling pages.

## Comment Keyword Mapping

Use these mappings when comments contain the keyword. If multiple rules match, choose the more specific business meaning.

| Comment signal | Grid | Form |
|---|---|---|
| `名称`, `标题`, `用户名`, `昵称`, `真实姓名` | `column()` | `text()->required()` if non-null |
| `手机`, `手机号` | `column()` + quickSearch | `mobile()` or `text()` |
| `邮箱` | `column()` + quickSearch | `email()` |
| `网址`, `链接`, `URL`, `域名` | `link()` or `column()` | `url()` or `text()` |
| `图片`, `头像`, `logo`, `图标`, `ICO` | `image('', 44, 44)` | `photo()` for Dcat-plus media style, or `image()` when matching sibling code |
| `视频` | `video()` if supported/display needed | verify local support before using form video field |
| `状态`, `类型`, `性别`, `是否`, `启用`, `显示`, `认证`, `验证` | `using(...)->label(...)` or `switch()` | `radio()` / `select()` / `switch()` with model options |
| `排序` | `sortable()` | `number()->default(0)` |
| `金额`, `余额`, `价格`, `费用`, `总额`, `冻结金额` | `sortable()` | `decimal()` |
| `积分`, `数量`, `次数`, `未读消息数量` | `sortable()` | `number()` |
| `时间`, `日期`, `过期`, `登录时间`, `成为` | `date()` / `display()` | `datetime()` or `date()` |
| `IP` | `column()` | `ip()` or `text()` |
| `描述`, `备注`, `说明`, `内容`, `签名` | `limit(...)` | `textarea()` |
| `关键字`, `标签` | `label()` or `explode()->label()` | `tags()` |
| `规格值`, `模板`, `配置`, `参数`, `JSON` | concise display or hide | `table()`, `array()`, `keyValue()`, or `embeds()` based on data shape |
| `密码` | hide or masked action | password edit pattern |

## Type Fallbacks

Use these when comments are too generic:

- `string` under 255 chars: `text()`.
- long `text`: `textarea()`.
- `tinyInteger` / `boolean`: `switch()` or `radio()` when it is a binary flag.
- `integer` / `bigInteger`: `number()` unless it is a foreign key.
- `float` / `decimal`: `decimal()`.
- `json`: `array()`, `table()`, `keyValue()`, or `embeds()` after inspecting shape.
- `date`: `date()`.
- `dateTime` / `timestamp`: `datetime()`.
- `enum`: `radio()` or `select()` using enum values, with Chinese labels when known.

## Option Sources

Use option sources in this order:

1. Existing model static arrays such as `Model::$status_arr`.
2. Model constants or methods.
3. Sibling controller options.
4. Migration enum values.
5. A small local array with Chinese labels if the business meaning is obvious.

For grid status labels, prefer:

```php
$grid->column('status', '状态')->using(Model::$status_arr)->label([
    0 => 'danger',
    1 => 'success',
]);
```

For forms:

```php
$form->radio('status', '状态')->options(Model::$status_arr)->default(1);
```

## Project Examples

From `member_users`:

- `用户名`, `手机`, `邮箱`: grid columns, quick search, text/mobile/email form fields.
- `头像(小)`: grid image, form upload if editable.
- `状态`: use model options and labels when available.
- `余额`, `冻结金额`, `积分`: sortable grid columns, decimal/number form fields if editable.
- `上次登录时间`, `注册IP`: usually display-only in grid/detail, not editable.
- `密码`: use custom password edit pattern, never display raw hash.

From `banners`:

- `名称`: text field, quick search.
- `类型`: select/radio if known options exist; otherwise text/select after checking business code.
- `图片链接`: image/photo upload or URL field depending on storage convention.
- `排序`: number field and sortable grid column.

From `sku_attribute`:

- `规格名称`: text field.
- `规格类型`: enum `checkbox/radio`, use radio/select with Chinese labels.
- `规格值`: JSON field, use `table()` or `array()->saveAsJson()` depending on expected shape.
- `排序`: number field and sortable grid column.

## Cautions

- Do not blindly expose every database column in forms.
- Do not infer relation selects from `_id` alone; inspect model relationships first.
- Do not use `photo()` for remote URL-only fields unless the app stores uploads for that field.
- Do not overwrite existing option arrays; reuse them.
- Do not add fake labels for enum/status values if business meaning is unclear; ask or inspect existing code.
