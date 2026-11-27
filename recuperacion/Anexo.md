== 🌸== == 🌸== == 🌸== == 🌸== == 🌸== == 🌸== == 🌸== == 🌸==

## **Tecnológico Nacional de México**

## **Instituto Tecnológico de Milpa Alta II**

## **Anexo**


🌟Materia: Administración de base de datos

💻Carrera: Ingeniería en Sistemas Computacionales

🌟Semestre: Quinto

🌟Profesor: Bollas Paredes Diego Alberto

🌟Alumna: Hanna Alejandra Vilchis Sánchez

🌟Fecha: 26 de noviembre de 2026

== 🌸== == 🌸== == 🌸== == 🌸== == 🌸== == 🌸== == 🌸== == 🌸==

El respaldo y la recuperación de bases de datos en MariaDB desde la terminal permiten proteger la información frente a pérdidas accidentales mediante dos estrategias complementarias: la restauración lógica completa y la recuperación a un punto en el tiempo con el registro binario (binlog). 

El primer enfoque consiste en generar un respaldo lógico con mariadb-dump. Al ejecutar mariadb-dump -u root -p --databases tienda > tienda_backup.sql, se guarda en un archivo SQL tanto la estructura como los registros de la base de datos, incluyendo las sentencias necesarias para recrearla gracias al parámetro --databases, la base puede restaurarse incluso después de una eliminación total (DROP DATABASE) ejecutando mariadb -u root -p < tienda_backup.sql y validando los datos recuperados mediante una consulta SELECT. No obstante, este método únicamente devuelve la base de datos al instante exacto en que se realizó el respaldo, por lo que cualquier registro ingresado posteriormente se pierde.

Para recuperar también la información generada después del respaldo se utiliza el binlog, un registro que almacena todas con el binlog habilitado, el respaldo base debe crearse indicando el punto exacto desde el cual se registrarán los cambios futuros mediante el comando mariadb-dump -u root -p --databases tienda --flush-logs --master-data=2 > tienda_pitr.sql. 

La opción --flush-logs abre un nuevo archivo de registro binario para aislar las transacciones posteriores, mientras que --master-data=2 inserta como comentario dentro del respaldo el archivo y la posición inicial del binlog, datos que se obtienen posteriormente con grep "CHANGE MASTER" tienda_pitr.sql (valores MASTER_LOG_FILE y MASTER_LOG_POS). Contar con estos datos, junto con la referencia de la hora del servidor previa a un incidente (SELECT NOW()), resulta esencial para delimitar con precisión la recuperación.

Ante un error posterior al respaldo, como un borrado accidental de registros (DELETE FROM clientes;), la recuperación se realiza en dos fases. Primero se carga el archivo de respaldo base con mariadb -u root -p < tienda_pitr.sql para restaurar los datos existentes hasta el momento del corte. 

Se reaplican únicamente las operaciones válidas posteriores mediante mariadb-binlog, indicando con --start-position la posición guardada en el respaldo y con --stop-datetime la fecha y hora inmediatamente anteriores al error, enviando esa salida al cliente de MariaDB (por ejemplo, sudo mariadb-binlog --start-position=330 --stop-datetime="2026-11-24 14:31:20" /var/lib/mysql/mariadb-bin.000002 | mariadb -u root -p). Finalmente, al consultar la tabla afectada con SELECT, se confirma que se restauraron tanto los registros originales como los agregados después del respaldo, excluyendo la operación destructiva.