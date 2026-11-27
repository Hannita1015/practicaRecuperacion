== 🌸== == 🌸== == 🌸== == 🌸== == 🌸== == 🌸== == 🌸== == 🌸==

## **Tecnológico Nacional de México**

## **Instituto Tecnológico de Milpa Alta II**

## Anexo

🌟Materia: Administración de base de datos

💻Carrera: Ingeniería en Sistemas Computacionales

🌟Semestre: Quinto

🌟Profesor: Bollas Paredes Diego Alberto

🌟Alumna: Hanna Alejandra Vilchis Sánchez

🌟Fecha: 26 de noviembre de 2026

== 🌸== == 🌸== == 🌸== == 🌸== == 🌸== == 🌸== == 🌸== == 🌸==
---

- La migración de una base de datos en MariaDB requiere planificación previa para evitar interrupciones del servicio y garantizar la integridad de la información. 
- Como primer paso indispensable, siempre debe realizarse un respaldo completo de la base de datos de origen antes de iniciar el proceso; este respaldo funciona como un punto de retorno seguro (rollback) que permite restaurar el sistema a su estado original en caso de que ocurran cortes de red, errores humanos, corrupción de archivos o incompatibilidades entre versiones durante el traslado.

- Al exportar los datos con mariadb-dump, existen opciones determinantes según el entorno y el objetivo de la migración. La opción --single-transaction permite obtener una instantánea consistente de la base de datos dentro de una sola transacción (REPEATABLE READ) sin bloquear las tablas, lo cual resulta esencial en bases activas que utilizan motores transaccionales como InnoDB para que usuarios y aplicaciones continúen operando con normalidad durante el volcado.  
- Por otro lado, incluir el parámetro --databases agrega dentro del archivo .sql las sentencias CREATE DATABASE y USE, facilitando la migración de una o varias bases conservando su nombre original sin necesidad de crearlas previamente en el destino; en cambio, exportar sin --databases guarda únicamente la estructura de las tablas y sus registros, lo que obliga a crear la base manualmente antes de importar, pero ofrece la flexibilidad de restaurar la información bajo un nombre distinto.

- Una vez concluida la importación en el entorno destino, es fundamental validar que los datos se transfirieron sin pérdidas ni alteraciones mediante dos comprobaciones complementarias. 
- La primera consiste en comparar la estructura y el volumen de registros entre origen y destino, verificando que existan exactamente las mismas tablas (SHOW TABLES;) y la misma cantidad de filas en cada una (SELECT COUNT(*) FROM tabla;). 
- La segunda se enfoca en la integridad del contenido, comparando sumas de comprobación con CHECKSUM TABLE tabla; o realizando consultas SELECT sobre registros clave para confirmar que los valores, caracteres especiales y relaciones se conservaron intactos.
