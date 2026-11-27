== 🌸== == 🌸== == 🌸== == 🌸== == 🌸== == 🌸== == 🌸== == 🌸==

## **Tecnológico Nacional de México**

## **Instituto Tecnológico de Milpa Alta II**

## Práctica 2: Migración de una base de datos en MariaDB


🌟Materia: Administración de base de datos

💻Carrera: Ingeniería en Sistemas Computacionales

🌟Semestre: Quinto

🌟Profesor: Bollas Paredes Diego Alberto

🌟Alumna: Hanna Alejandra Vilchis Sánchez

🌟Fecha: 26 de noviembre de 2026

== 🌸== == 🌸== == 🌸== == 🌸== == 🌸== == 🌸== == 🌸== == 🌸==
---

## Introducción

La migración de una base de datos es el proceso de trasladar estructura, datos y lógica (tablas, vistas, procedimientos, triggers, eventos, usuarios y permisos) desde un origen hacia un destino, conservando la integridad de la información y minimizando la interrupción del servicio.

En MariaDB los casos más comunes son:

- Pasar la base a otro servidor (nuevo hardware, otra red).
- Actualizar de versión (ej. 10.6 → 11.4).
- Migrar de MySQL a MariaDB.
- Migrar desde otro motor (PostgreSQL, SQL Server, Oracle) hacia MariaDB.
- Mover de local (on-premise) a la nube (Amazon RDS for MariaDB, Azure, SkySQL, etc.).

## Objetivo

Migrar una base de datos completa (estructura, datos y vista) hacia una **base nueva** usando solo MariaDB desde la terminal, y **validar** que la migración quedó íntegra.

## Requisitos

- MariaDB instalado y en ejecución.
- Una terminal con acceso a un usuario administrador de MariaDB (en los ejemplos, `root`).
- Una carpeta de trabajo:

```bash
mkdir practica2 && cd practica2
```
![Carpeta](img-mig/mig1.png)

> En versiones anteriores a MariaDB 10.5 los comandos se llaman `mysql` y `mysqldump`.

## Escenario

```
┌──────────────┐    mariadb-dump     ┌──────────────────┐
│  biblioteca  │ ──────────────────► │ biblioteca_nueva │
│   (origen)   │    archivo .sql     │    (destino)     │
└──────────────┘                     └──────────────────┘
```

> Para mantenerla sencilla, origen y destino están en el mismo servidor. Si tuvieras un segundo servidor, el proceso es idéntico: solo copias el archivo `.sql` y lo importas allá.

---

## Paso 1. Crear la base de datos de origen

```bash
mariadb -u root -p
```

```sql
CREATE DATABASE biblioteca;
USE biblioteca;

CREATE TABLE autores (
    id INT AUTO_INCREMENT PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL,
    pais VARCHAR(50)
);

CREATE TABLE libros (
    id INT AUTO_INCREMENT PRIMARY KEY,
    titulo VARCHAR(150) NOT NULL,
    anio INT,
    autor_id INT NOT NULL,
    FOREIGN KEY (autor_id) REFERENCES autores(id)
);

INSERT INTO autores (nombre, pais) VALUES
('Gabriel Garcia Marquez', 'Colombia'),
('Julio Cortazar', 'Argentina'),
('Octavio Paz', 'Mexico');

INSERT INTO libros (titulo, anio, autor_id) VALUES
('Cien anos de soledad', 1967, 1),
('El amor en los tiempos del colera', 1985, 1),
('Rayuela', 1963, 2),
('El laberinto de la soledad', 1950, 3);

CREATE VIEW v_libros_autor AS
SELECT l.titulo, l.anio, a.nombre AS autor
FROM libros l
JOIN autores a ON a.id = l.autor_id;

SELECT * FROM v_libros_autor;
```

**Resultado esperado:** la vista muestra los 4 libros con su autor.

Salir con `EXIT;`

![Carpeta](img-mig/mig2.png)

## Paso 2. Registrar los datos del origen (para comparar después)

```bash
mariadb -u root -p -e "
SELECT COUNT(*) AS autores FROM biblioteca.autores;
SELECT COUNT(*) AS libros FROM biblioteca.libros;
CHECKSUM TABLE biblioteca.autores, biblioteca.libros;"
```

**Resultado esperado:** 3 autores, 4 libros y un valor de `Checksum` para cada tabla.

![Carpeta](img-mig/mig3.png)

**Anota** estos resultados.

## Paso 3. Hacer un respaldo de seguridad antes de migrar

```bash
mariadb-dump -u root -p --databases biblioteca > respaldo_previo.sql
```

Comprobar que se creó:

```bash
ls -lh respaldo_previo.sql
```
![Carpeta](img-mig/mig4.png)
> Regla de oro: **siempre** se respalda antes de migrar.

## Paso 4. Exportar la base de datos

Se exporta **sin** la opción `--databases` para que el archivo no cree ni use la base original y podamos importarlo en otra con distinto nombre:

```bash
mariadb-dump -u root -p --single-transaction --routines --triggers --events biblioteca > biblioteca_migracion.sql
```
![Carpeta](img-mig/mig5.png)

## Paso 5. Crear la base de datos de destino

```bash
mariadb -u root -p -e "CREATE DATABASE biblioteca_nueva;"
```
![Carpeta](img-mig/mig6.png)

## Paso 6. Importar en el destino

```bash
mariadb -u root -p biblioteca_nueva < biblioteca_migracion.sql
```
![Carpeta](img-mig/mig7.png)

Si no aparece ningún error, la importación fue exitosa.

## Paso 7. Validar la migración

### 7.1 Comparar conteos y checksum

```bash
mariadb -u root -p -e "
SELECT COUNT(*) AS autores FROM biblioteca_nueva.autores;
SELECT COUNT(*) AS libros FROM biblioteca_nueva.libros;
CHECKSUM TABLE biblioteca_nueva.autores, biblioteca_nueva.libros;"
```
**Resultado esperado:** 3 autores, 4 libros y los **mismos valores de `Checksum`** del Paso 2.
![Carpeta](img-mig/mig8.png)

### 7.2 Verificar que la vista funciona

```bash
mariadb -u root -p -e "SELECT * FROM biblioteca_nueva.v_libros_autor;"
```
**Resultado esperado:** los mismos 4 libros con su autor.
![Carpeta](img-mig/mig9.png)
### 7.3 Verificar la integridad referencial

```bash
mariadb -u root -p -e "INSERT INTO biblioteca_nueva.libros (titulo, anio, autor_id) VALUES ('Prueba', 2020, 999);"
```
**Resultado esperado:** error de clave foránea. Esto confirma que la restricción también se migró.
![Carpeta](img-mig/mig10.png)
### 7.4 Verificar la estructura

```bash
mariadb -u root -p -e "SHOW CREATE TABLE biblioteca_nueva.libros\G"
```
![Carpeta](img-mig/mig11.png)
## Paso 8. Registrar el resultado

Completa esta tabla:

| Comprobación | Origen | Destino | ¿Coincide? |
|---|---|---|---|
| Filas en `autores` | 3 |3 | si |
| Filas en `libros` | 4 | 4 | si|
| Checksum `autores` |1 |1 |si |
| Checksum `libros` | 1|1 | si|
| Vista `v_libros_autor` funciona | Sí |si |si |
| Clave foránea activa | Sí |si | si|

Si todo coincide, la migración fue exitosa.

---
**Conclusión**

Realizar una migración es de ayuda para poder pasar toda la base de datos de un servidor a otro tratando de mantener la integridad de todos los datos, el checksum también es de ayuda para verificar que todos los datos se han pasado correctamente.