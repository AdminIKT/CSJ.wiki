# Entorno de desarrollo con Laravel Sail

## Requisitos previos

- Instalar [Docker](https://docs.docker.com/engine/install/ubuntu/)

> Tras instalar Docker, añade tu usuario al grupo docker para no tener que usar `sudo`:
> ```bash
> sudo usermod -aG docker $USER
> newgrp docker
> ```

---

## Instalación

### 1. Clonar el repositorio

```bash
git clone https://github.com/AdminIKT/CSJ.git
cd CSJ
```

### 2. Crear el archivo de configuración

```bash
cp .env.example .env
```
Cambiar los siguientes valores:
- **Base de datos**:
  * DB_CONNECTION=mysql
  * DB_HOST=mysql
  * DB_PORT=3306
  * DB_DATABASE=laravel
  * DB_USERNAME=sail
  * DB_PASSWORD=password
  * DB_BACKUP_PATH="app/backups"

- **Configuraciones de Google**: GOOGLE_CLIENT_ID, GOOGLE_CLIENT_SECRET, GOOGLE_REDIRECT, GOOGLE_REFRESH_TOKEN, GOOGLE_DRIVE_ESTIMATES_FOLDER_ID, GOOGLE_DRIVE_INVOICES_FOLDER_ID, GOOGLE_DRIVE_BACKUPS_FOLDER_ID.

### 3. Instalar dependencias PHP

Esto utiliza un contenedor temporal para crear la carpeta `vendor/` en tu disco local. El contenedor se destruye al terminar.

```bash
docker run --rm -v $(pwd):/opt -w /opt laravelsail/php82-composer:latest composer install --ignore-platform-req=ext-gd
```

### 4. (Opcional) Añadir alias para Sail

Para no tener que escribir `./vendor/bin/sail` cada vez, añade esta línea a tu `~/.bashrc`:

```bash
alias sail='sh $([ -f sail ] && echo sail || echo vendor/bin/sail)'
```

Recarga el archivo:
```bash
source ~/.bashrc
```

A partir de aquí puedes usar `sail` directamente en lugar de `./vendor/bin/sail`.

### 5. Iniciar la aplicación

```bash
./vendor/bin/sail up -d
```

### 6. Importar la base de datos

```bash
./vendor/bin/sail mysql < backup.sql
```

### 7. Generar la API Key

```bash
./vendor/bin/sail artisan key:generate
```
---

## Acceso a la aplicación

Por defecto en [http://localhost/](http://localhost).

Si se ha configurado un puerto diferente en el `.env` con `APP_PORT`, acceder en `http://localhost:PUERTO`.

### Acceso a MySQL

```bash
./vendor/bin/sail mysql
```

---

## Tests

Sail ya crea automáticamente una base de datos `testing`.

### 1. Verificar que `phpunit.xml` apunta a la BBDD de test

```xml
<server name="DB_DATABASE" value="testing"/>
```

### 2. Crear .env.testing

```bash
cp .env .env.testing
```
Editar el archivo y Aapuntar a la base de datos de testing: DB_DATABASE=testing

### 3. Crear el esquema de test

```bash
./vendor/bin/sail artisan doctrine:schema:create --env=testing
```

### 4. Ejecutar los tests

Todos los tests:
```bash
./vendor/bin/sail test
```

Un test concreto:
```bash
./vendor/bin/sail test tests/Feature/AreaControllerTest.php
```

---

## Comandos útiles

| Comando | Descripción |
|---|---|
| `./vendor/bin/sail up -d` | Iniciar contenedores en segundo plano |
| `./vendor/bin/sail stop` | Parar contenedores |
| `./vendor/bin/sail down` | Eliminar contenedores |
| `./vendor/bin/sail down -v` | Eliminar contenedores y volúmenes (⚠️ borra la BBDD) |
| `./vendor/bin/sail mysql` | Acceder a MySQL |
| `./vendor/bin/sail artisan ...` | Ejecutar comandos Artisan |
| `./vendor/bin/sail composer ...` | Ejecutar comandos Composer |
| `./vendor/bin/sail npm ...` | Ejecutar comandos npm |
| `./vendor/bin/sail test` | Ejecutar tests |