# Laravel User API

A secure Laravel 12 REST API for user registration, login, authenticated CRUD operations, and logout using Sanctum. Built with clean JSON responses, token-based access, and Postman-tested endpoints.

## 🚀 Features

- User registration with token issuance
- Login with Sanctum authentication
- Protected routes using `auth:sanctum` middleware
- Full CRUD operations on users
- Secure logout with token revocation
- Clean JSON responses for all endpoints

## 🛠️ Tech Stack

- Laravel 12
- Sanctum
- PHP 8+
- MySQL
- Postman (for testing)

## 🖼️ Screenshots

### 📝 Register
![Register](screenshots/register.png)

### 🔑 Login
![Login](screenshots/login.png)

### 🔒 Authenticated GET
![Authenticated GET](screenshots/authenticated-get.png)

### ✏️ Update User
![Update User](screenshots/edit-and-Update.png)

### 🗑️ Delete User
![Delete User](screenshots/delete-user.png)

### 🚪 Logout
![Logout](screenshots/logout.png)
-------------------------------------------------------------------------------------------------------------------------------

## 📄 License

This project is licensed under the MIT License.

## 🙌 Author

Built with ❤️ by [Waleed](https://github.com/your-username)
-------------------------------------------------------------------------------------------------------------------------------
## 📦 Installation

```bash
git clone https://github.com/your-username/laravel-user-api.git
cd laravel-user-api
composer install
cp .env.example .env
php artisan key:generate
php artisan migrate
php artisan serve

