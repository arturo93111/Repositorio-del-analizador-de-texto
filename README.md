Proyecto: Comparador de texto — Química

inicio de la aplicacion para analizar texto y dirigirla a un tema con la cantidad de porcentaje de texto que cumple, desarrollada en Python y Streamlit con una base de datos de palabras clave almacenada en PostgreSQL.
Ojetivo:
es determinar si un texto pertenece al tema de Química, ignorando conectores o palabras vacías.

Contenido del proyecto

appquimic.py - Código principal de la aplicación Streamlit.

chemistry_db - Base de datos local PostgreSQL con el esquema quimica.

palabras_quimica - Tabla con 55 palabras clave de química y sus sinónimos.

.venv/ - Entorno virtual de Python.

Requerimientos del sistema
-Windows 11 
-WSL2 
-Python 
-PostgreSQL 

Librerías:
-streamlit
-pandas
-sqlalchemy
-psycopg2-binary

Instalar PostgreSQL dentro de WSL
sudo apt update
sudo apt install postgresql postgresql-contrib
sudo service postgresql start

Crear usuario y base de datos
sudo -i -u postgres
psql
CREATE ROLE chem_user WITH LOGIN PASSWORD 'Quimica2025!';
ALTER ROLE chem_user CREATEDB;
CREATE DATABASE chemistry_db OWNER chem_user;
\q
exit

Configurar PostgreSQL para conexión local
Editar archivo de configuración:
sudo nano /etc/postgresql/16/main/postgresql.conf
Descomentar o agregar:
listen_addresses = 'localhost'
agregar:
sudo nano /etc/postgresql/16/main/pg_hba.conf
Y cambia las líneas por:
local   all             all                                     trust
host    all             all             127.0.0.1/32            md5
Guarda y reinicia:
sudo service postgresql restart
Crear el esquema y tabla en PostgreSQL
Conéctate a la BD:
psql -U chem_user -d chemistry_db -h 127.0.0.1
Crea el esquema y tabla:
CREATE SCHEMA quimica AUTHORIZATION chem_user;
CREATE TABLE quimica.palabras_quimica (
    id SERIAL PRIMARY KEY,
    palabra TEXT NOT NULL,
    porcentaje_identidad INTEGER,
    sinonimos TEXT[]
);
Insertar palabras clave de Química

Se insertaron 50 términos base, más 5 palabras compuestas separadas (total: 55 registros).

Instalar dependencias:

pip install streamlit pandas sqlalchemy psycopg2-binary

Código principal de la aplicación

Archivo: appquimic.py
Este archivo contiene:
-Conexión dinámica a PostgreSQL 
-Lectura de la tabla palabras_quimica.
-Normalización de palabras (minúsculas, sin acentos).
-Tokenización del texto ingresado.
-Ignora conectores o palabras vacías (stopwords).
-Cálculo del porcentaje de coincidencia con el vocabulario de Química.

Activar entorno virtual:

source .venv/bin/activate

Ejecutar Streamlit:

streamlit run appquimic.py
Abrir en el navegador:
http://localhost:8501

Configuración dentro de la app
En el sidebar:
PGHOST: 127.0.0.1
PGDATABASE: chemistry_db
PGUSER: chem_user
PGPASSWORD: xxxxx


