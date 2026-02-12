# Backend Alkalmazás - Teljes Programdokumentáció

## 📋 Tartalomjegyzék

1. [Áttekintés](#áttekintés)
2. [Technológiai Stack](#technológiai-stack)
3. [Telepítés és Beállítás](#telepítés-és-beállítás)
4. [Adatbázis Struktúra](#adatbázis-struktúra)
5. [API Végpontok](#api-végpontok)
6. [Webes Felület](#webes-felület)
7. [Modellek és Kapcsolatok](#modellek-és-kapcsolatok)
8. [Middleware és Jogosultságok](#middleware-és-jogosultságok)
9. [Tesztelés](#tesztelés)
10. [Használati Példák](#használati-példák)

---

## 🎯 Áttekintés

Ez egy Laravel 12 alapú feladatkezelő rendszer, amely lehetővé teszi:
- Felhasználók regisztrációját és bejelentkezését
- Admin felhasználók számára teljes CRUD műveletek (felhasználók, feladatok, hozzárendelések)
- Normál felhasználók számára saját feladatok megtekintését és állapot frissítését
- REST API és webes admin felület

### Főbb Funkciók
- ✅ Token alapú autentikáció (Laravel Sanctum)
- ✅ Szerepkör alapú hozzáférés (Admin / User)
- ✅ Soft delete minden erőforrásra
- ✅ RESTful API
- ✅ Admin webes kezelőfelület
- ✅ Task assignment rendszer (feladatok hozzárendelése felhasználókhoz)

---

## 🛠 Technológiai Stack

### Backend
- **Framework:** Laravel 12.x
- **PHP Verzió:** 8.2+
- **Adatbázis:** MySQL / SQLite
- **Autentikáció:** Laravel Sanctum
- **ORM:** Eloquent

### Frontend (Admin felület)
- **Template Engine:** Blade
- **CSS:** Alapvető Bootstrap/Tailwind (opcionális)

### Fejlesztői Eszközök
- **Package Manager:** Composer
- **Tesztelés:** PHPUnit
- **Code Style:** Laravel Pint

---

## 📦 Telepítés és Beállítás

### 1. Előfeltételek

Győződj meg róla, hogy telepítve van:
- PHP 8.2 vagy újabb
- Composer
- MySQL vagy XAMPP
- Git (opcionális)

### 2. Projekt Klónozása

```bash
git clone <repository-url>
cd backend-main
```

### 3. Composer Függőségek Telepítése

```bash
composer install
```

Ez telepíti az összes szükséges PHP csomagot, beleértve:
- Laravel Framework
- Laravel Sanctum (API token autentikáció)
- Laravel Tinker (interaktív shell)
- PHPUnit (tesztelés)
- Faker (adatgenerálás)

### 4. Környezeti Változók Beállítása

Másold le a `.env.example` fájlt `.env` névre:

```bash
copy .env.example .env
```

Szerkeszd a `.env` fájlt és állítsd be az adatbázis kapcsolatot:

```env
# Alkalmazás alapbeállítások
APP_NAME=Laravel
APP_ENV=local
APP_DEBUG=true
APP_URL=http://localhost:8000

# Adatbázis beállítások (MySQL)
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=backend_main
DB_USERNAME=root
DB_PASSWORD=

# Session és Cache
SESSION_DRIVER=database
CACHE_STORE=database
```

**SQLite használata esetén:**
```env
DB_CONNECTION=sqlite
# DB_HOST, DB_PORT, DB_DATABASE stb. nem szükséges
```

### 5. Alkalmazás Kulcs Generálása

```bash
php artisan key:generate
```

Ez generál egy egyedi titkosítási kulcsot az alkalmazás számára, amely a `APP_KEY` környezeti változóban tárolódik.

### 6. Adatbázis Létrehozása

**MySQL esetén (XAMPP):**
```bash
C:\xampp\mysql\bin\mysql.exe -u root -e "CREATE DATABASE IF NOT EXISTS backend_main CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;"
```

**SQLite esetén:**
```bash
New-Item -Path "database\database.sqlite" -ItemType File -Force
```

### 7. Adatbázis Migrációk Futtatása

```bash
php artisan migrate
```

Ez létrehozza az összes szükséges táblát:
- `users` - Felhasználók
- `tasks` - Feladatok
- `task_assignments` - Feladat hozzárendelések
- `personal_access_tokens` - API tokenek
- `cache`, `jobs`, `sessions` - Laravel rendszer táblák

### 8. Adatbázis Feltöltése Tesztadatokkal (Seeding)

```bash
php artisan db:seed
```

Ez létrehoz:
- 10 felhasználót (1 admin: admin@example.com, jelszó: password)
- 20 feladatot
- 30 feladat hozzárendelést

### 9. Teljes Újratelepítés (Fresh Install)

Ha mindent törölni és újra kezdeni szeretnél:

```bash
php artisan migrate:fresh --seed
```

Ez törli az összes táblát, újra létrehozza őket, és feltölti tesztadatokkal.

### 10. Szerver Indítása

```bash
php artisan serve
```

Az alkalmazás elérhető lesz: **http://127.0.0.1:8000**

---

## 🗄 Adatbázis Struktúra

### Users Tábla

A felhasználókat tárolja, admin és normál user szerepkörökkel.

```php
Schema::create('users', function (Blueprint $table) {
    $table->id();                              // Egyedi azonosító
    $table->string('name');                    // Felhasználó neve
    $table->string('email')->unique();         // Email cím (egyedi)
    $table->timestamp('email_verified_at')->nullable();
    $table->string('password');                // Hash-elt jelszó
    $table->string('department')->nullable();  // Osztály/részleg
    $table->string('phone')->nullable();       // Telefonszám
    $table->boolean('is_admin')->default(false); // Admin jogosultság
    $table->rememberToken();
    $table->timestamps();                      // created_at, updated_at
    $table->softDeletes();                     // deleted_at (soft delete)
});
```

**Indexek:**
- `email` - Egyedi index
- `deleted_at` - Index a soft delete-hez

### Tasks Tábla

A feladatokat tárolja.

```php
Schema::create('tasks', function (Blueprint $table) {
    $table->id();                              // Egyedi azonosító
    $table->string('title');                   // Feladat címe
    $table->text('description')->nullable();   // Részletes leírás
    $table->enum('priority', ['low', 'medium', 'high'])->default('medium');
    $table->date('due_date')->nullable();      // Határidő
    $table->enum('status', ['pending', 'in_progress', 'completed'])->default('pending');
    $table->timestamps();                      // created_at, updated_at
    $table->softDeletes();                     // deleted_at
});
```

**Prioritások:**
- `low` - Alacsony prioritás
- `medium` - Közepes prioritás
- `high` - Magas prioritás

**Státuszok:**
- `pending` - Függőben
- `in_progress` - Folyamatban
- `completed` - Befejezve

### Task Assignments Tábla

A feladatok és felhasználók közötti kapcsolatot tárolja (ki milyen feladaton dolgozik).

```php
Schema::create('task_assignments', function (Blueprint $table) {
    $table->id();                              // Egyedi azonosító
    $table->foreignId('user_id')->constrained()->onDelete('cascade');
    $table->foreignId('task_id')->constrained()->onDelete('cascade');
    $table->timestamp('assigned_at')->nullable(); // Hozzárendelés dátuma
    $table->timestamp('completed_at')->nullable(); // Befejezés dátuma
    $table->enum('status', ['pending', 'in_progress', 'completed'])->default('pending');
    $table->timestamps();
    $table->softDeletes();
});
```

**Kapcsolatok:**
- `user_id` → `users.id` (CASCADE DELETE)
- `task_id` → `tasks.id` (CASCADE DELETE)

### Personal Access Tokens Tábla

Laravel Sanctum által használt API tokenek tárolása.

```php
Schema::create('personal_access_tokens', function (Blueprint $table) {
    $table->id();
    $table->morphs('tokenable');               // user_id kapcsolat
    $table->string('name');                    // Token neve
    $table->string('token', 64)->unique();     // Hash-elt token
    $table->text('abilities')->nullable();     // Jogosultságok
    $table->timestamp('last_used_at')->nullable();
    $table->timestamp('expires_at')->nullable();
    $table->timestamps();
});
```

### ER Diagram (Entity Relationship)

```
┌─────────────┐         ┌──────────────────────┐         ┌─────────────┐
│    Users    │         │  Task_Assignments    │         │    Tasks    │
├─────────────┤         ├──────────────────────┤         ├─────────────┤
│ id          │◄───────┤│ id                   │├───────►│ id          │
│ name        │         │ user_id (FK)         │         │ title       │
│ email       │         │ task_id (FK)         │         │ description │
│ password    │         │ assigned_at          │         │ priority    │
│ department  │         │ completed_at         │         │ due_date    │
│ phone       │         │ status               │         │ status      │
│ is_admin    │         │ created_at           │         │ created_at  │
│ created_at  │         │ updated_at           │         │ updated_at  │
│ updated_at  │         │ deleted_at           │         │ deleted_at  │
│ deleted_at  │         └──────────────────────┘         └─────────────┘
└─────────────┘
```

---

##  API Végpontok

### Autentikáció Nélkül (Public)

#### 1. Ping Test
Ellenőrzi, hogy az API működik-e.

```http
GET /api/ping
```

**Válasz:**
```json
{
    "message": "pong",
    "timestamp": "2026-02-12 10:30:45"
}
```

**Példa kód (cURL):**
```bash
curl http://127.0.0.1:8000/api/ping
```

#### 2. Regisztráció

Új felhasználó regisztrálása.

```http
POST /api/register
Content-Type: application/json
```

**Request Body:**
```json
{
    "name": "Kovács János",
    "email": "kovacs.janos@example.com",
    "password": "jelszo123",
    "password_confirmation": "jelszo123",
    "department": "IT",
    "phone": "+36301234567"
}
```

**Validációs Szabályok:**
- `name`: kötelező, max 255 karakter
- `email`: kötelező, egyedi, valid email formátum
- `password`: kötelező, min 8 karakter, megerősítés szükséges
- `department`: opcionális
- `phone`: opcionális

**Válasz (201 Created):**
```json
{
    "message": "User registered successfully",
    "user": {
        "id": 11,
        "name": "Kovács János",
        "email": "kovacs.janos@example.com",
        "department": "IT",
        "phone": "+36301234567",
        "is_admin": false,
        "created_at": "2026-02-12T10:30:45.000000Z",
        "updated_at": "2026-02-12T10:30:45.000000Z"
    },
    "access_token": "1|xxxxxxxxxxxxxxxxxxxxxxxxxxx",
    "token_type": "Bearer"
}
```

**Példa kód (cURL):**
```bash
curl -X POST http://127.0.0.1:8000/api/register \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Kovács János",
    "email": "kovacs.janos@example.com",
    "password": "jelszo123",
    "password_confirmation": "jelszo123",
    "department": "IT",
    "phone": "+36301234567"
  }'
```

#### 3. Bejelentkezés

Meglévő felhasználó bejelentkezése.

```http
POST /api/login
Content-Type: application/json
```

**Request Body:**
```json
{
    "email": "admin@example.com",
    "password": "password"
}
```

**Válasz (200 OK):**
```json
{
    "message": "Login successful",
    "user": {
        "id": 1,
        "name": "Admin User",
        "email": "admin@example.com",
        "is_admin": true,
        "created_at": "2026-02-12T09:00:00.000000Z",
        "updated_at": "2026-02-12T09:00:00.000000Z"
    },
    "access_token": "2|yyyyyyyyyyyyyyyyyyyyyyyyyyyy",
    "token_type": "Bearer"
}
```

**Hibás bejelentkezés (422 Unprocessable Entity):**
```json
{
    "message": "The provided credentials are incorrect.",
    "errors": {
        "email": ["The provided credentials are incorrect."]
    }
}
```

**Példa kód (cURL):**
```bash
curl -X POST http://127.0.0.1:8000/api/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "admin@example.com",
    "password": "password"
  }'
```

---

### Autentikált Végpontok (Token szükséges)

Minden autentikált kéréshez szükséges a `Authorization` header:

```http
Authorization: Bearer {access_token}
```

#### 4. Kijelentkezés

Aktuális token érvénytelenítése.

```http
POST /api/logout
Authorization: Bearer {token}
```

**Válasz (200 OK):**
```json
{
    "message": "Logged out successfully"
}
```

**Példa kód (cURL):**
```bash
curl -X POST http://127.0.0.1:8000/api/logout \
  -H "Authorization: Bearer 2|yyyyyyyyyyyyyyyyyyyyyyyyyyyy"
```

#### 5. Profil Lekérése

Bejelentkezett felhasználó adatainak lekérése.

```http
GET /api/profile
Authorization: Bearer {token}
```

**Válasz (200 OK):**
```json
{
    "user": {
        "id": 1,
        "name": "Admin User",
        "email": "admin@example.com",
        "department": "Management",
        "phone": "+36301111111",
        "is_admin": true,
        "created_at": "2026-02-12T09:00:00.000000Z",
        "updated_at": "2026-02-12T09:00:00.000000Z"
    }
}
```

#### 6. Saját Feladatok Listázása

Bejelentkezett felhasználóhoz rendelt feladatok.

```http
GET /api/my-tasks
Authorization: Bearer {token}
```

**Válasz (200 OK):**
```json
{
    "tasks": [
        {
            "id": 1,
            "title": "Weboldal fejlesztés",
            "description": "Laravel backend készítése",
            "priority": "high",
            "due_date": "2026-02-20",
            "status": "in_progress",
            "created_at": "2026-02-12T09:00:00.000000Z",
            "task_assignments": [
                {
                    "id": 1,
                    "user_id": 2,
                    "task_id": 1,
                    "assigned_at": "2026-02-12T09:00:00.000000Z",
                    "completed_at": null,
                    "status": "in_progress"
                }
            ]
        }
    ]
}
```

#### 7. Feladat Állapot Frissítése

Saját feladat státuszának módosítása.

```http
PATCH /api/tasks/{id}/status
Authorization: Bearer {token}
Content-Type: application/json
```

**Request Body:**
```json
{
    "status": "completed",
    "completed_at": "2026-02-12T15:30:00Z"
}
```

**Lehetséges státuszok:**
- `pending`
- `in_progress`
- `completed`

**Válasz (200 OK):**
```json
{
    "message": "Task status updated successfully",
    "task": {
        "id": 1,
        "title": "Weboldal fejlesztés",
        "status": "completed",
        "task_assignments": [
            {
                "id": 1,
                "status": "completed",
                "completed_at": "2026-02-12T15:30:00.000000Z"
            }
        ]
    }
}
```

**Megjegyzés:** Ha a `status` értéke `completed` és nincs `completed_at` megadva, automatikusan az aktuális időpont kerül beállításra.

---

### Admin Végpontok (Token + Admin Jogosultság)

Ezek a végpontok csak admin felhasználók számára elérhetők (`is_admin = true`).

#### Felhasználó Kezelés

##### 8. Összes Felhasználó Listázása

```http
GET /api/admin/users
Authorization: Bearer {admin_token}
```

**Válasz (200 OK):**
```json
{
    "users": [
        {
            "id": 1,
            "name": "Admin User",
            "email": "admin@example.com",
            "department": "Management",
            "phone": "+36301111111",
            "is_admin": true,
            "created_at": "2026-02-12T09:00:00.000000Z",
            "updated_at": "2026-02-12T09:00:00.000000Z",
            "deleted_at": null
        },
        {
            "id": 2,
            "name": "Kovács János",
            "email": "kovacs@example.com",
            "is_admin": false,
            "deleted_at": null
        }
    ]
}
```

**Tartalmazza a soft-deleted felhasználókat is** (`deleted_at` nem null esetén).

##### 9. Egy Felhasználó Lekérése

```http
GET /api/admin/users/{id}
Authorization: Bearer {admin_token}
```

**Válasz (200 OK):**
```json
{
    "user": {
        "id": 2,
        "name": "Kovács János",
        "email": "kovacs@example.com",
        "department": "IT",
        "phone": "+36301234567",
        "is_admin": false,
        "created_at": "2026-02-12T09:30:00.000000Z",
        "updated_at": "2026-02-12T09:30:00.000000Z"
    }
}
```

##### 10. Új Felhasználó Létrehozása

```http
POST /api/admin/users
Authorization: Bearer {admin_token}
Content-Type: application/json
```

**Request Body:**
```json
{
    "name": "Nagy Péter",
    "email": "nagy.peter@example.com",
    "password": "jelszo123",
    "department": "HR",
    "phone": "+36302222222",
    "is_admin": false
}
```

**Válasz (201 Created):**
```json
{
    "message": "User created successfully",
    "user": {
        "id": 12,
        "name": "Nagy Péter",
        "email": "nagy.peter@example.com",
        "department": "HR",
        "is_admin": false
    }
}
```

##### 11. Felhasználó Módosítása

```http
PUT /api/admin/users/{id}
Authorization: Bearer {admin_token}
Content-Type: application/json
```

**Request Body:**
```json
{
    "name": "Nagy Péter Módosítva",
    "email": "nagy.peter.uj@example.com",
    "department": "Finance",
    "phone": "+36303333333",
    "is_admin": false
}
```

**Válasz (200 OK):**
```json
{
    "message": "User updated successfully",
    "user": {
        "id": 12,
        "name": "Nagy Péter Módosítva",
        "email": "nagy.peter.uj@example.com"
    }
}
```

##### 12. Felhasználó Törlése (Soft Delete)

```http
DELETE /api/admin/users/{id}
Authorization: Bearer {admin_token}
```

**Válasz (200 OK):**
```json
{
    "message": "User deleted successfully"
}
```

**Megjegyzés:** Soft delete - a rekord nem törlődik fizikailag, csak a `deleted_at` mező kap értéket.

---

#### Feladat Kezelés

##### 13. Összes Feladat Listázása

```http
GET /api/admin/tasks
Authorization: Bearer {admin_token}
```

**Válasz (200 OK):**
```json
{
    "tasks": [
        {
            "id": 1,
            "title": "Weboldal fejlesztés",
            "description": "Laravel backend",
            "priority": "high",
            "due_date": "2026-02-20",
            "status": "in_progress",
            "created_at": "2026-02-12T09:00:00.000000Z",
            "deleted_at": null,
            "task_assignments": [
                {
                    "id": 1,
                    "user_id": 2,
                    "task_id": 1,
                    "status": "in_progress",
                    "user": {
                        "id": 2,
                        "name": "Kovács János"
                    }
                }
            ]
        }
    ]
}
```

##### 14. Új Feladat Létrehozása

```http
POST /api/admin/tasks
Authorization: Bearer {admin_token}
Content-Type: application/json
```

**Request Body:**
```json
{
    "title": "Adatbázis optimalizálás",
    "description": "MySQL indexek létrehozása és lekérdezések optimalizálása",
    "priority": "high",
    "due_date": "2026-02-25",
    "status": "pending"
}
```

**Válasz (201 Created):**
```json
{
    "message": "Task created successfully",
    "task": {
        "id": 21,
        "title": "Adatbázis optimalizálás",
        "priority": "high",
        "status": "pending"
    }
}
```

##### 15. Feladat Módosítása

```http
PUT /api/admin/tasks/{id}
Authorization: Bearer {admin_token}
Content-Type: application/json
```

**Request Body:**
```json
{
    "title": "Adatbázis optimalizálás (frissítve)",
    "priority": "medium",
    "status": "in_progress"
}
```

##### 16. Feladat Törlése

```http
DELETE /api/admin/tasks/{id}
Authorization: Bearer {admin_token}
```

**Válasz (200 OK):**
```json
{
    "message": "Task deleted successfully"
}
```

---

#### Feladat Hozzárendelés Kezelés

##### 17. Összes Hozzárendelés Listázása

```http
GET /api/admin/assignments
Authorization: Bearer {admin_token}
```

**Válasz (200 OK):**
```json
{
    "assignments": [
        {
            "id": 1,
            "user_id": 2,
            "task_id": 1,
            "assigned_at": "2026-02-12T09:00:00.000000Z",
            "completed_at": null,
            "status": "in_progress",
            "user": {
                "id": 2,
                "name": "Kovács János",
                "email": "kovacs@example.com"
            },
            "task": {
                "id": 1,
                "title": "Weboldal fejlesztés",
                "priority": "high"
            }
        }
    ]
}
```

##### 18. Új Hozzárendelés Létrehozása

Feladat hozzárendelése egy felhasználóhoz.

```http
POST /api/admin/assignments
Authorization: Bearer {admin_token}
Content-Type: application/json
```

**Request Body:**
```json
{
    "user_id": 3,
    "task_id": 5,
    "assigned_at": "2026-02-12T10:00:00Z",
    "status": "pending"
}
```

**Válasz (201 Created):**
```json
{
    "message": "Assignment created successfully",
    "assignment": {
        "id": 31,
        "user_id": 3,
        "task_id": 5,
        "assigned_at": "2026-02-12T10:00:00.000000Z",
        "status": "pending"
    }
}
```

##### 19. Hozzárendelés Módosítása

```http
PUT /api/admin/assignments/{id}
Authorization: Bearer {admin_token}
Content-Type: application/json
```

**Request Body:**
```json
{
    "status": "completed",
    "completed_at": "2026-02-12T16:00:00Z"
}
```

##### 20. Hozzárendelés Törlése

```http
DELETE /api/admin/assignments/{id}
Authorization: Bearer {admin_token}
```

---

#### Helper Végpontok

##### 21. Feladat Hozzárendeléseinek Lekérése

Egy adott feladathoz tartozó összes hozzárendelés.

```http
GET /api/admin/tasks/{taskId}/assignments
Authorization: Bearer {admin_token}
```

**Válasz (200 OK):**
```json
{
    "assignments": [
        {
            "id": 1,
            "user_id": 2,
            "task_id": 1,
            "status": "in_progress",
            "user": {
                "id": 2,
                "name": "Kovács János"
            }
        }
    ]
}
```

##### 22. Felhasználó Hozzárendeléseinek Lekérése

Egy adott felhasználóhoz tartozó összes feladat hozzárendelés.

```http
GET /api/admin/users/{userId}/assignments
Authorization: Bearer {admin_token}
```

**Válasz (200 OK):**
```json
{
    "assignments": [
        {
            "id": 1,
            "user_id": 2,
            "task_id": 1,
            "status": "in_progress",
            "task": {
                "id": 1,
                "title": "Weboldal fejlesztés",
                "priority": "high"
            }
        }
    ]
}
```

---

##  Webes Felület

### Bejelentkezés

**URL:** `http://127.0.0.1:8000/login`

**Teszt Admin Fiók:**
- Email: `admin@example.com`
- Jelszó: `password`

### Admin Dashboard

**URL:** `http://127.0.0.1:8000/admin/dashboard`

A főoldalon látható:
- Felhasználók száma
- Feladatok száma
- Hozzárendelések száma
- Gyors navigációs linkek

### Felhasználók Kezelése

#### Lista Nézet
**URL:** `http://127.0.0.1:8000/admin/users`

Funkciók:
- Összes felhasználó listázása (táblázat formátumban)
- Szűrés törölt felhasználókra
- Új felhasználó hozzáadása gomb
- Műveletek: Szerkesztés, Törlés, Visszaállítás (törölt esetén)

#### Új Felhasználó Létrehozása
**URL:** `http://127.0.0.1:8000/admin/users/create`

Űrlap mezők:
- Név (kötelező)
- Email (kötelező, egyedi)
- Jelszó (kötelező, min 8 karakter)
- Jelszó megerősítése
- Osztály/Részleg
- Telefonszám
- Admin jogosultság (checkbox)

#### Felhasználó Szerkesztése
**URL:** `http://127.0.0.1:8000/admin/users/{id}/edit`

Ugyanazok a mezők, mint létrehozásnál, kivéve jelszó (opcionális módosításhoz).

### Feladatok Kezelése

#### Lista Nézet
**URL:** `http://127.0.0.1:8000/admin/tasks`

Táblázat oszlopok:
- ID
- Cím
- Prioritás (badge színkóddal)
- Határidő
- Státusz
- Létrehozva
- Műveletek

#### Új Feladat Létrehozása
**URL:** `http://127.0.0.1:8000/admin/tasks/create`

Űrlap mezők:
- Cím (kötelező)
- Leírás (textarea)
- Prioritás (dropdown: low, medium, high)
- Határidő (date picker)
- Státusz (dropdown: pending, in_progress, completed)

#### Feladat Szerkesztése
**URL:** `http://127.0.0.1:8000/admin/tasks/{id}/edit`

### Hozzárendelések Kezelése

#### Lista Nézet
**URL:** `http://127.0.0.1:8000/admin/assignments`

Táblázat oszlopok:
- ID
- Felhasználó neve
- Feladat címe
- Hozzárendelve
- Befejezve
- Státusz
- Műveletek

#### Új Hozzárendelés
**URL:** `http://127.0.0.1:8000/admin/assignments/create`

Űrlap mezők:
- Felhasználó (dropdown)
- Feladat (dropdown)
- Hozzárendelés dátuma
- Státusz

---

##  Modellek és Kapcsolatok

### User Model

**Fájl:** `app/Models/User.php`

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Database\Eloquent\SoftDeletes;
use Illuminate\Foundation\Auth\User as Authenticatable;
use Illuminate\Notifications\Notifiable;
use Laravel\Sanctum\HasApiTokens;

class User extends Authenticatable
{
    use HasFactory, Notifiable, SoftDeletes, HasApiTokens;

    protected $fillable = [
        'name',
        'email',
        'password',
        'department',
        'phone',
        'is_admin',
    ];

    protected $hidden = [
        'password',
        'remember_token',
    ];

    protected function casts(): array
    {
        return [
            'email_verified_at' => 'datetime',
            'password' => 'hashed',
            'is_admin' => 'boolean',
        ];
    }

    // Kapcsolatok
    public function taskAssignments()
    {
        return $this->hasMany(Task_assignment::class);
    }

    public function tasks()
    {
        return $this->hasManyThrough(Task::class, Task_assignment::class);
    }
}
```

**Funkciók:**
- `HasApiTokens` - Sanctum token kezelés
- `SoftDeletes` - Soft delete támogatás
- `Notifiable` - Értesítések küldése
- `HasFactory` - Factory pattern adatgeneráláshoz

**Kapcsolatok:**
- `taskAssignments()` - 1:N kapcsolat a Task_assignment-tel
- `tasks()` - N:M kapcsolat a Task-kal Task_assignment pivot táblán keresztül

### Task Model

**Fájl:** `app/Models/Task.php`

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\SoftDeletes;

class Task extends Model
{
    use HasFactory, SoftDeletes;

    protected $fillable = [
        'title',
        'description',
        'priority',
        'due_date',
        'status',
    ];

    protected function casts(): array
    {
        return [
            'due_date' => 'date',
        ];
    }

    // Kapcsolatok
    public function taskAssignments()
    {
        return $this->hasMany(Task_assignment::class);
    }

    public function users()
    {
        return $this->hasManyThrough(User::class, Task_assignment::class);
    }
}
```

**Kapcsolatok:**
- `taskAssignments()` - 1:N kapcsolat
- `users()` - N:M kapcsolat felhasználókkal

### Task_assignment Model

**Fájl:** `app/Models/Task_assignment.php`

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\SoftDeletes;

class Task_assignment extends Model
{
    use HasFactory, SoftDeletes;

    protected $fillable = [
        'user_id',
        'task_id',
        'assigned_at',
        'completed_at',
        'status',
    ];

    protected function casts(): array
    {
        return [
            'assigned_at' => 'datetime',
            'completed_at' => 'datetime',
        ];
    }

    // Kapcsolatok
    public function user()
    {
        return $this->belongsTo(User::class);
    }

    public function task()
    {
        return $this->belongsTo(Task::class);
    }
}
```

**Kapcsolatok:**
- `user()` - N:1 kapcsolat User-rel
- `task()` - N:1 kapcsolat Task-kal

---

##  Middleware és Jogosultságok

### Laravel Sanctum

Az alkalmazás Laravel Sanctum-ot használ API token autentikációhoz.

**Működés:**
1. Felhasználó bejelentkezik (`/api/login`)
2. Kapott token-t minden kérésnél el kell küldeni:
   ```
   Authorization: Bearer {token}
   ```
3. Kijelentkezéskor a token érvénytelenítődik

### Auth Middleware

**Fájl:** Laravel beépített `auth:sanctum` middleware

**Használat a route-okban:**
```php
Route::middleware('auth:sanctum')->group(function () {
    // Védett route-ok
});
```

### Admin Middleware

**Fájl:** `app/Http/Middleware/IsAdmin.php`

```php
<?php

namespace App\Http\Middleware;

use Closure;
use Illuminate\Http\Request;

class IsAdmin
{
    public function handle(Request $request, Closure $next)
    {
        if (!$request->user() || !$request->user()->is_admin) {
            return response()->json([
                'message' => 'Unauthorized. Admin access required.'
            ], 403);
        }

        return $next($request);
    }
}
```

**Regisztráció:** `bootstrap/app.php`
```php
->withMiddleware(function (Middleware $middleware) {
    $middleware->alias([
        'admin' => \App\Http\Middleware\IsAdmin::class,
    ]);
})
```

**Használat:**
```php
Route::middleware(['auth:sanctum', 'admin'])->group(function () {
    // Csak admin felhasználók férhetnek hozzá
});
```

---

##  Tesztelés

### PHPUnit Tesztek Futtatása

Összes teszt futtatása:
```bash
php artisan test
```

Részletes output:
```bash
php artisan test --verbose
```

Csak egy teszt osztály futtatása:
```bash
php artisan test --filter=AuthTest
```

### Teszt Struktúra

**Feature Tesztek:** `tests/Feature/`
- `AuthTest.php` - Autentikációs tesztek
- `UserTaskTest.php` - Felhasználó feladat műveletek
- `TaskAssignmentTest.php` - Hozzárendelés műveletek
- `AdminAccessTest.php` - Admin jogosultság tesztek

**Unit Tesztek:** `tests/Unit/`
- Egyedi model vagy osztály tesztek

### Példa Teszt

```php
<?php

namespace Tests\Feature;

use App\Models\User;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Tests\TestCase;

class AuthTest extends TestCase
{
    use RefreshDatabase;

    public function test_user_can_register()
    {
        $response = $this->postJson('/api/register', [
            'name' => 'Test User',
            'email' => 'test@example.com',
            'password' => 'password123',
            'password_confirmation' => 'password123',
        ]);

        $response->assertStatus(201)
                 ->assertJsonStructure([
                     'message',
                     'user',
                     'access_token',
                     'token_type'
                 ]);

        $this->assertDatabaseHas('users', [
            'email' => 'test@example.com'
        ]);
    }

    public function test_user_can_login()
    {
        $user = User::factory()->create([
            'email' => 'test@example.com',
            'password' => bcrypt('password123')
        ]);

        $response = $this->postJson('/api/login', [
            'email' => 'test@example.com',
            'password' => 'password123'
        ]);

        $response->assertStatus(200)
                 ->assertJsonStructure(['access_token']);
    }
}
```

---

##  Használati Példák

### 1. Teljes Regisztrációs Folyamat (Postman/cURL)

**1. lépés: Regisztráció**
```bash
curl -X POST http://127.0.0.1:8000/api/register \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Teszt Felhasználó",
    "email": "teszt@example.com",
    "password": "jelszo123",
    "password_confirmation": "jelszo123"
  }'
```

**Válasz:**
```json
{
  "access_token": "3|abc123xyz..."
}
```

**2. lépés: Saját Profil Lekérése**
```bash
curl http://127.0.0.1:8000/api/profile \
  -H "Authorization: Bearer 3|abc123xyz..."
```

**3. lépés: Saját Feladatok**
```bash
curl http://127.0.0.1:8000/api/my-tasks \
  -H "Authorization: Bearer 3|abc123xyz..."
```

### 2. Admin Műveletek

**Admin Bejelentkezés:**
```bash
curl -X POST http://127.0.0.1:8000/api/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "admin@example.com",
    "password": "password"
  }'
```

**Új Feladat Létrehozása:**
```bash
curl -X POST http://127.0.0.1:8000/api/admin/tasks \
  -H "Authorization: Bearer {admin_token}" \
  -H "Content-Type: application/json" \
  -d '{
    "title": "API Dokumentáció írása",
    "description": "Részletes API docs készítése",
    "priority": "high",
    "due_date": "2026-02-20",
    "status": "pending"
  }'
```

**Feladat Hozzárendelése Felhasználóhoz:**
```bash
curl -X POST http://127.0.0.1:8000/api/admin/assignments \
  -H "Authorization: Bearer {admin_token}" \
  -H "Content-Type: application/json" \
  -d '{
    "user_id": 2,
    "task_id": 21,
    "assigned_at": "2026-02-12T10:00:00Z",
    "status": "pending"
  }'
```

### 3. JavaScript Példa (Fetch API)

```javascript
// Bejelentkezés
async function login(email, password) {
  const response = await fetch('http://127.0.0.1:8000/api/login', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json'
    },
    body: JSON.stringify({ email, password })
  });
  
  const data = await response.json();
  localStorage.setItem('token', data.access_token);
  return data;
}

// Saját feladatok lekérése
async function getMyTasks() {
  const token = localStorage.getItem('token');
  
  const response = await fetch('http://127.0.0.1:8000/api/my-tasks', {
    headers: {
      'Authorization': `Bearer ${token}`
    }
  });
  
  return await response.json();
}

// Feladat állapot frissítése
async function updateTaskStatus(taskId, status) {
  const token = localStorage.getItem('token');
  
  const response = await fetch(`http://127.0.0.1:8000/api/tasks/${taskId}/status`, {
    method: 'PATCH',
    headers: {
      'Authorization': `Bearer ${token}`,
      'Content-Type': 'application/json'
    },
    body: JSON.stringify({ status })
  });
  
  return await response.json();
}
```

### 4. PHP Példa (Guzzle HTTP Client)

```php
<?php

use GuzzleHttp\Client;

$client = new Client(['base_uri' => 'http://127.0.0.1:8000']);

// Bejelentkezés
$response = $client->post('/api/login', [
    'json' => [
        'email' => 'admin@example.com',
        'password' => 'password'
    ]
]);

$data = json_decode($response->getBody(), true);
$token = $data['access_token'];

// Összes feladat lekérése (admin)
$response = $client->get('/api/admin/tasks', [
    'headers' => [
        'Authorization' => "Bearer {$token}"
    ]
]);

$tasks = json_decode($response->getBody(), true);
print_r($tasks);
```

---

##  Konfigurációs Fájlok

### .env Példa

```env
APP_NAME=TaskManager
APP_ENV=local
APP_KEY=base64:xyz...
APP_DEBUG=true
APP_URL=http://localhost:8000

# Adatbázis
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=backend_main
DB_USERNAME=root
DB_PASSWORD=

# Session
SESSION_DRIVER=database
SESSION_LIFETIME=120

# Cache
CACHE_STORE=database

# Queue
QUEUE_CONNECTION=database
```

### Sanctum Konfiguráció

**Fájl:** `config/sanctum.php`

Token lejárati idő beállítása:
```php
'expiration' => null, // Soha nem jár le
// vagy
'expiration' => 60,   // 60 perc után lejár
```

---

##  Adatbázis Seederek

### DatabaseSeeder

**Fájl:** `database/seeders/DatabaseSeeder.php`

```php
<?php

namespace Database\Seeders;

use Illuminate\Database\Seeder;

class DatabaseSeeder extends Seeder
{
    public function run(): void
    {
        $this->call([
            UserSeeder::class,
            TaskSeeder::class,
            TaskAssignmentSeeder::class,
        ]);
    }
}
```

### UserSeeder

Létrehoz 1 admin és 9 normál felhasználót:

```php
User::factory()->create([
    'name' => 'Admin User',
    'email' => 'admin@example.com',
    'password' => Hash::make('password'),
    'is_admin' => true,
]);

User::factory(9)->create(); // 9 random user
```

### TaskSeeder

Létrehoz 20 random feladatot:

```php
Task::factory(20)->create();
```

### TaskAssignmentSeeder

Létrehoz 30 random hozzárendelést:

```php
Task_assignment::factory(30)->create();
```

**Futtatás:**
```bash
php artisan db:seed
# vagy
php artisan db:seed --class=UserSeeder
```

---

##  Hasznos Artisan Parancsok

### Migrációk

```bash
# Összes migráció futtatása
php artisan migrate

# Migrációk visszavonása (1 lépés)
php artisan migrate:rollback

# Összes migráció visszavonása
php artisan migrate:reset

# Mindent töröl és újra létrehoz
php artisan migrate:fresh

# Fresh + seed
php artisan migrate:fresh --seed

# Migráció státusz
php artisan migrate:status
```

### Cache

```bash
# Config cache törlése
php artisan config:clear

# Route cache törlése
php artisan route:clear

# View cache törlése
php artisan view:clear

# Összes cache törlése
php artisan cache:clear

# Application cache-elése (production)
php artisan config:cache
php artisan route:cache
php artisan view:cache
```

### Tinker (Interaktív Shell)

```bash
php artisan tinker
```

Példák Tinker-ben:
```php
// Összes user
User::all();

// Admin user keresése
User::where('is_admin', true)->first();

// Új feladat létrehozása
Task::create(['title' => 'Test', 'priority' => 'high']);

// Token generálás
$user = User::find(1);
$token = $user->createToken('test-token')->plainTextToken;
```

### Queue

```bash
# Queue worker indítása
php artisan queue:work

# Queue listener
php artisan queue:listen

# Failed jobs listázása
php artisan queue:failed

# Failed job újrapróbálása
php artisan queue:retry {job-id}
```

---

##  Hibakezelés

### API Hibakódok

- `200` - OK (sikeres GET, PUT, PATCH, DELETE)
- `201` - Created (sikeres POST)
- `400` - Bad Request (hibás kérés formátum)
- `401` - Unauthorized (hiányzó vagy érvénytelen token)
- `403` - Forbidden (nincs jogosultság - nem admin)
- `404` - Not Found (erőforrás nem található)
- `422` - Unprocessable Entity (validációs hiba)
- `500` - Internal Server Error (szerver oldali hiba)

### Validációs Hibák

**Példa (422):**
```json
{
    "message": "The email has already been taken.",
    "errors": {
        "email": [
            "The email has already been taken."
        ],
        "password": [
            "The password must be at least 8 characters."
        ]
    }
}
```

### Autentikációs Hibák

**401 Unauthorized:**
```json
{
    "message": "Unauthenticated."
}
```

**403 Forbidden (nem admin):**
```json
{
    "message": "Unauthorized. Admin access required."
}
```

---

##  Biztonság

### Jelszó Tárolás

Jelszavak automatikusan hash-elve (bcrypt):
```php
'password' => 'hashed',  // Auto hashing
```

### Token Biztonság

- Tokenek hash-elve tárolódnak az adatbázisban
- Token visszavonás logout-kor
- Token scope-ok támogatása (opcionális)

### CORS

Cross-Origin kérések engedélyezése (`config/cors.php`):
```php
'paths' => ['api/*'],
'allowed_origins' => ['*'],  // Production-ben korlátozd!
```

### SQL Injection Védelem

Eloquent automatikusan véd SQL injection ellen:
```php
// Biztonságos (parameterized query)
User::where('email', $email)->first();

// NE használd:
DB::raw("SELECT * FROM users WHERE email = '$email'");
```

---

## 📱 Postman Kollekció

A `docs/postman_collection.json` fájl tartalmazza az összes API végpontot.

**Import Postman-be:**
1. Postman megnyitása
2. Import → File → `postman_collection.json`
3. Environment létrehozása:
   - `base_url`: `http://127.0.0.1:8000`
   - `token`: (login után automatikusan beállítódik)

---

##  Gyakori Problémák és Megoldások

### 1. "Class 'PDO' not found"

**Megoldás:**
Engedélyezd a PHP PDO extension-t:
```
php.ini-ben:
extension=pdo_mysql
```

### 2. "SQLSTATE[HY000] [1045] Access denied"

**Megoldás:**
Ellenőrizd a `.env` fájlban az adatbázis adatokat:
```env
DB_USERNAME=root
DB_PASSWORD=
```

### 3. "Route not found"

**Megoldás:**
Cache törlése:
```bash
php artisan route:clear
php artisan config:clear
```

### 4. "Unauthenticated" minden kérésnél

**Megoldás:**
Ellenőrizd, hogy:
- `Authorization: Bearer {token}` header helyesen van beállítva
- Token nem járt le
- User nem lett törölve

### 5. Storage Permission Error

**Megoldás (Windows):**
```bash
# Nincs szükség chmod-ra Windows-on
```

**Megoldás (Linux/Mac):**
```bash
chmod -R 775 storage bootstrap/cache
```

---

##  Összefoglalás

Ez a dokumentáció teljes körűen lefedi:
-  Telepítési lépések parancsokkal
-  Adatbázis struktúra részletesen
-  Összes API végpont példákkal
-  Webes felület használata
-  Modellek és kapcsolatok kóddal
-  Middleware és jogosultságok
-  Tesztelés
-  Használati példák (cURL, JavaScript, PHP)
-  Artisan parancsok
-  Hibakezelés és troubleshooting

**Következő lépések:**
1. Ismerkedj meg az API-val Postman segítségével
2. Próbáld ki a webes admin felületet
3. Futtasd le a teszteket
4. Kezdd el a saját funkciók fejlesztését!

---

**Készült:** 2026. február 12.  
**Laravel Verzió:** 12.x  
**PHP Verzió:** 8.2+
