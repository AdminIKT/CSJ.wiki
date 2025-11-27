# Configurar y ejecutar tests en Laravel con Doctrine

## Crear la base de datos de testing
```sql
CREATE DATABASE csj_test;
```

## Crear el archivo de entorno para tests
```bash
cp .env .env.testing
```

## Crear el esquema de Doctrine para el entorno de testing
```bash
php artisan doctrine:schema:create --env=testing
```

---

## Comandos útiles

### Limpiar y volver a crear el esquema
```bash
php artisan doctrine:schema:drop --force --env=testing
php artisan doctrine:schema:create --env=testing
```

---

## Ejecutar tests

### Ejecutar toda la batería de tests
```bash
./vendor/bin/pest --env=testing
```

### Ejecutar un archivo de test concreto
```bash
vendor/bin/pest tests/Features/AreaControllerTest.php
```

### Ejecutar un test específico dentro de un archivo
```bash
vendor/bin/pest tests/Feature/AreaControllerTest.php:54
```
