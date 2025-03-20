# Configuración del Entorno Local

## Requisitos Previos
Antes de iniciar, asegúrate de tener instalados los siguientes componentes:

- **Servidor web** (en producción hay Apache) [[Descargar](https://www.apachefriends.org/es/index.html)](https://www.apachefriends.org/es/index.html)
- **PHP** → [[Descargar PHP](https://www.php.net/downloads)](https://www.php.net/downloads)
- **MySQL** (incluido en XAMPP o instalar por separado) → [[Descargar MySQL](https://dev.mysql.com/downloads/mysql/)](https://dev.mysql.com/downloads/mysql/)
- **Composer** (gestor de dependencias de PHP) → [[Descargar Composer](https://getcomposer.org/)](https://getcomposer.org/)
- **Node.js** (para gestionar dependencias frontend) → [[Descargar Node.js](https://nodejs.org/)](https://nodejs.org/)

## Pasos

### 1. Clonar el repositorio
Ejecuta el siguiente comando en la terminal para clonar el proyecto:

```sh
git clone https://github.com/AdminIKT/CSJ.git
cd C:/ruta/proyecto
```

### 2. Instalar dependencias
Ejecuta el siguiente comando para instalar las dependencias de PHP:

```sh
composer install
```

Si aparecen errores de dependencias, verifica que las extensiones necesarias de PHP estén activadas en el archivo `php.ini`. Algunos ejemplos:

```ini
extension=zip
extension=gd
```

### 3. Configurar variables de entorno
Copia el archivo de configuración de ejemplo y edítalo según tus necesidades:

```sh
cp .env.example .env
```

Edita el archivo `.env` y configura los siguientes valores:

- **Base de datos** (`DB_DATABASE`, `DB_USERNAME`, `DB_PASSWORD`)
- **Clave de aplicación** (`APP_KEY` → Generarla con `php artisan key:generate` o copiarla de producción)
- **Configuraciones de Google**

### 4. Crear e importar la base de datos

```sql
CREATE DATABASE CSJ;
```
```sh
mysql -u user -pxxxxx CSJ < backup.sql
```

### 5. Instalar dependencias de Node.js
Ejecuta el siguiente comando para instalar las dependencias del frontend:

```sh
npm install
```

## Levantar el Proyecto
Para iniciar el servidor de desarrollo, usa el siguiente comando:

```sh
php artisan serve
```

Esto iniciará Laravel en `http://127.0.0.1:8000/`.

---
Si tienes algún problema durante la instalación, revisa los logs de Laravel (`storage/logs/`) o ejecuta `php artisan config:clear` y `php artisan cache:clear` para limpiar caché de configuración.