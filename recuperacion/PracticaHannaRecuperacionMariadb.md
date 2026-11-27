== 🌸== == 🌸== == 🌸== == 🌸== == 🌸== == 🌸== == 🌸== == 🌸==

## **Tecnológico Nacional de México**

## **Instituto Tecnológico de Milpa Alta II**

## **Práctica 1: Recuperación de una base de datos en MariaDB**


🌟Materia: Administración de base de datos

💻Carrera: Ingeniería en Sistemas Computacionales

🌟Semestre: Quinto

🌟Profesor: Bollas Paredes Diego Alberto

🌟Alumna: Hanna Alejandra Vilchis Sánchez

🌟Fecha: 26 de noviembre de 2026

== 🌸== == 🌸== == 🌸== == 🌸== == 🌸== == 🌸== == 🌸== == 🌸==
---

## Introducción

La recuperación es el conjunto de técnicas que permiten devolver la base de datos a un estado consistente después de un fallo, sin perder datos confirmados (COMMIT) y sin dejar transacciones a medias. Se apoya en las propiedades ACID, sobre todo:

Atomicidad: una transacción se aplica completa o no se aplica.
Durabilidad: lo confirmado no se pierde aunque el servidor se caiga.

## Objetivo

Hacer un respaldo de una base de datos, simular un desastre (borrarla por error) y **recuperarla** desde la terminal usando solo MariaDB.

- **Parte A:** respaldo y restauración con `mariadb-dump`.
- **Parte B:** recuperar también los datos posteriores al respaldo usando el binlog.

## Requisitos

- MariaDB instalado y en ejecución.
- Una terminal con acceso a un usuario administrador de MariaDB (en los ejemplos, `root`).
- Una carpeta de trabajo:

```bash
mkdir practica1 && cd practica1
```

![Carpeta](img-recup/recup1.png)

> En versiones anteriores a MariaDB 10.5 los comandos se llaman `mysql`, `mysqldump` y `mysqlbinlog`.

---

## PARTE A: Respaldo y restauración

## Paso 1. Crear la base de datos y los datos

Entrar al cliente:

```bash
mariadb -u root -p
```
![Carpeta](img-recup/recup2.png)
Ejecutar:

```sql
CREATE DATABASE tienda;
USE tienda;

CREATE TABLE clientes (
    id INT AUTO_INCREMENT PRIMARY KEY,
    nombre VARCHAR(100),
    email VARCHAR(100)
);

INSERT INTO clientes (nombre, email) VALUES
('Ana Torres', 'ana@correo.com'),
('Luis Perez', 'luis@correo.com'),
('Maria Gomez', 'maria@correo.com'),
('Carlos Ruiz', 'carlos@correo.com'),
('Sofia Diaz', 'sofia@correo.com');

SELECT COUNT(*) FROM clientes;
```

**Resultado esperado:** `5`

![Carpeta](img-recup/recup3.png)

Salir:

```sql
EXIT;
```
![Carpeta](img-recup/recup4.png)
## Paso 2. Hacer el respaldo

Desde la terminal:

```bash
mariadb-dump -u root -p --databases tienda > tienda_backup.sql
```
![Carpeta](img-recup/recup5.png)

Comprobar que el archivo se creó:

```bash
ls -lh tienda_backup.sql
```
![Carpeta](img-recup/recup6.png)

**Resultado esperado:** el archivo existe y tiene un tamaño mayor a 0.

## Paso 3. Simular el desastre

```bash
mariadb -u root -p
```

```sql
DROP DATABASE tienda;
SHOW DATABASES;
```

**Resultado esperado:** la base `tienda` ya no aparece en la lista.

Salir con `EXIT;`
![Carpeta](img-recup/recup7.png)
## Paso 4. Restaurar el respaldo

```bash
mariadb -u root -p < tienda_backup.sql
```
![Carpeta](img-recup/recup8.png)

## Paso 5. Verificar la recuperación

```bash
mariadb -u root -p -e "SELECT * FROM tienda.clientes;"
```
![Carpeta](img-recup/recup9.png)

**Resultado esperado:** aparecen los 5 clientes.

**Parte A completada.**

---

## PARTE B: Recuperar datos posteriores al respaldo con el binlog

En la Parte A, todo lo que se hubiera guardado **después** del respaldo se habría perdido. El **binlog** registra todos los cambios y permite recuperarlos.

## Paso 1. Activar el binlog

Editar el archivo de configuración (en Debian/Ubuntu):

```bash
sudo nano /etc/mysql/mariadb.conf.d/50-server.cnf
```
![Carpeta](img-recup/recup10.png)

(En otras distribuciones puede ser `/etc/my.cnf.d/server.cnf`.)

Debajo de la sección `[mariadbd]` agregar:

```ini
log_bin = /var/lib/mysql/mariadb-bin
server_id = 1
```
![Carpeta](img-recup/recup11.png)

Guardar y reiniciar:

```bash
sudo systemctl restart mariadb
```

Verificar:

```bash
mariadb -u root -p -e "SHOW VARIABLES LIKE 'log_bin';"
```

**Resultado esperado:** `log_bin = ON`
![Carpeta](img-recup/recup12.png)
## Paso 2. Hacer un respaldo que guarde la posición del binlog

```bash
mariadb-dump -u root -p --databases tienda --flush-logs --master-data=2 > tienda_pitr.sql
```
![Carpeta](img-recup/recup13.png)

Buscar la posición guardada:

```bash
grep "CHANGE MASTER" tienda_pitr.sql
```
![Carpeta](img-recup/recup14.png)
**Resultado esperado** (los números pueden variar):

```
-- CHANGE MASTER TO MASTER_LOG_FILE='mariadb-bin.000002', MASTER_LOG_POS=330;
```

Anota el **archivo** y la **posición**.

## Paso 3. Agregar datos nuevos (posteriores al respaldo)

```bash
mariadb -u root -p
```

```sql
USE tienda;
INSERT INTO clientes (nombre, email) VALUES
('Pedro Nunez', 'pedro@correo.com'),
('Laura Vega', 'laura@correo.com');

SELECT COUNT(*) FROM clientes;
```

**Resultado esperado:** `7`

Esperar unos 5 segundos y consultar la hora:

```sql
SELECT NOW();
```

Anota la hora. Ejemplo: `2026-11-24 14:31:20`

![Carpeta](img-recup/img15.png)

## Paso 4. Simular el error

Esperar otros 5 segundos y ejecutar:

```sql
DELETE FROM clientes;
SELECT COUNT(*) FROM clientes;
```

**Resultado esperado:** `0`

Salir con `EXIT;`
![Carpeta](img-recup/recup16.png)
## Paso 5. Restaurar el respaldo

```bash
mariadb -u root -p < tienda_pitr.sql
```
![Carpeta](img-recup/recup17.png)

En este punto solo hay 5 clientes (faltan Pedro y Laura).

## Paso 6. Aplicar el binlog hasta antes del error

Usar la posición y el archivo que anotaste, y la hora anotada en el Paso 3:

```bash
sudo mariadb-binlog --start-position=330 --stop-datetime="2026-11-24 14:31:20" \
    /var/lib/mysql/mariadb-bin.000002 | mariadb -u root -p
```
![Carpeta](img-recup/recup18.png)

## Paso 7. Verificar

```bash
mariadb -u root -p -e "SELECT * FROM tienda.clientes;"
```

**Resultado esperado:** 7 clientes, incluyendo **Pedro Nunez** y **Laura Vega**.

![Carpeta](img-recup/recup19.png)

**Parte B completada:** se recuperó todo excepto el `DELETE` accidental.

---

## Conclusión 
El binary log es indispensable ya que registra cada movimiento que se realiza dentro de la base de datos, para así tener todo a la hora de hacer un respaldo, al iguak que saber a que momento se restaurará la base de datos 
