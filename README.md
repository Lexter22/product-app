# Laravel Product CRUD Guide (MVC)

This project is a simple Product CRUD app built with Laravel.

CRUD means:
- Create a product
- Read product list and details
- Update a product
- Delete a product

This guide explains how it was built, how MVC works in this project, and what to do and avoid.

## 1. Prerequisites

Install:
- PHP (8.2+ recommended)
- Composer
- Node.js and npm
- A local database connection configured in `.env`

## 2. Install Project Dependencies

Run:

```bash
composer install
npm install
```

## 3. Configure Environment

Copy the environment file and generate app key:

```bash
cp .env.example .env
php artisan key:generate
```

## 4. Database Setup (Laravel-Managed Tables)

In this project flow, Laravel handles table creation through migrations.

Make sure your `.env` has a working database connection, then run:

```bash
php artisan migrate
```

This creates the required tables (including `products`) from migration files.

## 5. Create Model and Migration

Command:

```bash
php artisan make:model Product -m
```

Migration defines the `products` table columns:
- `name`
- `description`
- `price`
- timestamps

Model defines fillable fields for mass assignment.

## 6. Create Resource Controller

Command:

```bash
php artisan make:controller ProductController --resource
```

This creates standard CRUD methods:
- `index`
- `create`
- `store`
- `show`
- `edit`
- `update`
- `destroy`

## 7. Define Routes

In [routes/web.php](routes/web.php), use:

```php
Route::resource('products', ProductController::class);
```

This single line creates all CRUD routes automatically.

## 8. Build Views

Create blade templates in `resources/views/products/`:
- `index.blade.php`
- `create.blade.php`
- `show.blade.php`
- `edit.blade.php`

Use a shared layout file for consistent UI.

## 9. MVC Approach (How It Works)

### MVC Illustration

```mermaid
flowchart LR
	U[User Browser] -->|HTTP Request| R[Route: routes/web.php]
	R --> C[Controller: ProductController]
	C -->|Read/Write| M[Model: Product]
	M -->|SQL| D[(Database)]
	D --> M
	M -->|Data| C
	C -->|Pass data| V[View: Blade template]
	V -->|HTML Response| U
```

Quick meaning:
- Route decides which controller method runs.
- Controller handles request logic and validation.
- Model communicates with the database.
- View renders final HTML for the browser.

### Model (M)

Location: [app/Models/Product.php](app/Models/Product.php)

Role:
- Talks to the database through Eloquent ORM
- Represents one `products` table record
- Controls safe mass assignment through `fillable`

### View (V)

Location examples:
- [resources/views/products/index.blade.php](resources/views/products/index.blade.php)
- [resources/views/products/create.blade.php](resources/views/products/create.blade.php)

Role:
- Shows HTML pages
- Renders data passed by controller
- Contains forms for create and update

### Controller (C)

Location: [app/Http/Controllers/ProductController.php](app/Http/Controllers/ProductController.php)

Role:
- Receives HTTP requests
- Validates form input
- Calls model methods (`create`, `update`, `delete`, query)
- Returns correct view or redirect response

### Request Flow Example

Create product flow:
1. User opens `/products/create`.
2. Controller returns create view.
3. User submits form to `/products`.
4. Controller validates input.
5. Controller calls `Product::create(...)`.
6. User is redirected to products index with success message.

## 10. Run the Application

Serve app:

```bash
php artisan serve
```

Open:

```text
http://127.0.0.1:8000/products
```

## 11. Useful Commands

```bash
php artisan route:list
php artisan migrate:status
php artisan test
```

## 12. Do's and Don'ts

### Do's

- Do keep database logic in models, not views.
- Do validate request data in `store` and `update`.
- Do use route names like `route('products.index')`.
- Do use mass assignment safely with `fillable`.
- Do keep blade files in `resources/views/products/` when using `view('products.*')`.
- Do use migrations for schema changes instead of editing tables manually.

### Don'ts

- Do not put SQL queries directly in blade views.
- Do not skip validation for form input.
- Do not use `$request->all()` unless your model has strict `fillable` fields.
- Do not mix unrelated logic inside controllers.
- Do not rename views/routes without updating controller references.

## 13. Common Issues and Fixes

### Issue: View not found (`products.index`, etc.)

Cause:
- Blade files are not in `resources/views/products/`.

Fix:
- Create/move files into `resources/views/products/`.

### Issue: Table `products` does not exist

Cause:
- Migrations were not run.

Fix:

```bash
php artisan migrate
```

### Issue: Class/trait or return type errors in controller/model

Cause:
- Missing imports or wrong type hints.

Fix:
- Ensure correct imports in controller and model.

## 14. Final Checklist

- `.env` is configured
- Migration ran successfully
- Resource route exists
- Controller methods implemented
- Blade files created under `products` folder
- Create/Edit/Delete actions work from browser

This README is meant to be your practical reference while building and debugging Laravel CRUD using the MVC pattern.
