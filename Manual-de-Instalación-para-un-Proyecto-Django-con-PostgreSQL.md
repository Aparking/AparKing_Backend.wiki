# Manual de Instalación para un Proyecto Django con PostgreSQL

## Herramientas Necesarias

- **Git**: Para clonar el proyecto desde GitHub.
- **Python**: versión 3.10.11
- **PostgreSQL**: La base de datos para el proyecto, versión 16.2

## Instalación y Configuración de Git

1. Descargar Git: Ve a la página de descargas de Git y descarga el instalador para Windows.
2. Instalar Git: Ejecuta el instalador y sigue las instrucciones. Durante la instalación, cuando te pregunte sobre qué editor usar por defecto, puedes seleccionar tu editor preferido. Asegúrate de elegir "Git from the command line and also from 3rd-party software" cuando se te pregunte sobre el PATH.
3. Verificar Instalación: Abre la terminal (puedes usar CMD, PowerShell o Git Bash) y escribe `git --version` para asegurarte de que Git está instalado correctamente.

## Instalación y Configuración de Python

1. Descargar Python: Ve a la página de descargas de Python y descarga la versión 3.10.1.
2. Instalar Python: Ejecuta el instalador. Asegúrate de marcar la casilla "Add Python 3.10 to PATH" al comienzo de la instalación.
3. Verificar Instalación: Abre la terminal y escribe `python --version` para verificar que Python está instalado correctamente.

## Instalación de PostgreSQL

1. Descargar PostgreSQL: Ve a la página de descargas de PostgreSQL y descarga el instalador para Windows para la versión 16.2 .
2. Instalar PostgreSQL: Ejecuta el instalador. Durante la instalación, selecciona un directorio de instalación (por defecto es `C:\Program Files\PostgreSQL\`). Recuerda el directorio donde instalas PostgreSQL, ya que necesitarás esta ruta para configurar las variables de entorno.
3. Configurar Variables de Entorno:
    - Haz clic derecho en 'Este PC' o 'Mi PC' en el escritorio o en el Explorador de Archivos.
    - Selecciona 'Propiedades' y luego 'Configuración avanzada del sistema'.
    - En la ventana de 'Propiedades del sistema', haz clic en 'Variables de entorno'.
    - En la sección 'Variables del sistema', busca la variable `Path` y selecciona 'Editar'.
    - Agrega la ruta del directorio `bin` de PostgreSQL, que será algo como `C:\Program Files\PostgreSQL\<version>\bin`.
4. Verificar Instalación: Abre la terminal y escribe `psql --version` para verificar que PostgreSQL está instalado correctamente.

## Clonar el Proyecto desde GitHub

1. Clonar el Repositorio: En la terminal, navega al directorio donde desees clonar el proyecto y ejecuta:

    ```bash
    git clone https://github.com/Aparking/AparKing_Backend.git
    ```
2. Navegar al Proyecto Clonado:

## Crear y Activar un Entorno Virtual

1. Instalar Virtualenv (si aún no está instalado):

    ```bash
    pip install virtualenv
    ```

2. Crear un Entorno Virtual:

    ```bash
    python -m venv miEntornoVirtual
    ```

3. Activar el Entorno Virtual:

    ```cmd
    .\venv\Scripts\activate
    ```

## Instalar Dependencias del Proyecto

1. Instalar Django y Otras Dependencias:

    ```bash
    pip install -r requirements.txt
    ```

## Configurar la Base de Datos PostgreSQL

1. Crear la Base de Datos y el Usuario en PostgreSQL:

    - Abre `psql` usando el usuario `postgres`:

        ```bash
        psql -U postgres
        ```
## Configurar la Base de Datos PostgreSQL (Continuación)

1. **Crear la Base de Datos y el Usuario en PostgreSQL**:
   - Dentro de `psql`, ejecuta los siguientes comandos:

    ```sql
    CREATE DATABASE mi_proyecto_db;
    ```
    - ahora debes conectarte a la base de datos en la que quieres crear el usuario y otorgar los permisos
    ```bash
        \c mi_proyecto_db
    ```
   - Crea y configura el usuario mi_usuario en PostgreSQL con contraseña y otorga todos los privilegios en la base de datos
    ```sql
    CREATE USER mi_usuario WITH PASSWORD 'mi_contraseña';
    ALTER ROLE mi_usuario SET client_encoding TO 'utf8';
    ALTER ROLE mi_usuario SET default_transaction_isolation TO 'read committed';
    ALTER ROLE mi_usuario SET timezone TO 'UTC';
    GRANT ALL PRIVILEGES ON DATABASE mi_proyecto_db TO mi_usuario;
    GRANT ALL PRIVILEGES ON ALL TABLES IN SCHEMA public TO mi_usuario;
    GRANT ALL PRIVILEGES ON ALL SEQUENCES IN SCHEMA public TO mi_usuario;
    GRANT ALL PRIVILEGES ON ALL FUNCTIONS IN SCHEMA public TO mi_usuario;

    ```

   - Asegúrate de reemplazar `mi_proyecto_db`, `mi_usuario`, y `mi_contraseña` con los valores que quieras utilizar para tu proyecto Django.
   - Sal de `psql` con `\q`.

## Actualizar Configuración de Django

1. **Modificar `local_settings.py`**:
   - Navega al archivo `local_settings.py` que se encuentra en la carpeta del proyecto Django.
   - Encuentra la sección `DATABASES` y actualízala con la información de la base de datos PostgreSQL:

    ```python
    DATABASES = {
        'default': {
            'ENGINE': 'django.db.backends.postgresql',
            'NAME': 'mi_proyecto_db',
            'USER': 'mi_usuario',
            'PASSWORD': 'mi_contraseña',
            'HOST': 'localhost',
            'PORT': '5432',
        }
    }
    ```
   -**Nota(si dejas todo por defecto al instalar postgreSQL  'USER' será postgres y 'PASSWORD' la que hayas especificado)
   - Guarda los cambios en el archivo `local_settings.py`.
## Realizar Migraciones y Crear Superusuario

1. **Aplicar Migraciones**:
   - Con el entorno virtual activado y en el directorio del proyecto, ejecuta:
     ```bash
     python manage.py migrate
     ```
   - Esto creará las tablas necesarias en la base de datos PostgreSQL.

2. **Crear Superusuario**:
   - Crea un superusuario para acceder al panel de administración de Django:
     ```bash
     python manage.py createsuperuser
     ```
   - Sigue las instrucciones en la terminal para configurar el superusuario.

## Ejecutar el Servidor de Desarrollo

1. **Iniciar el Servidor**:
   - Ejecuta el siguiente comando para iniciar el servidor de desarrollo de Django:
     ```bash
     python manage.py runserver
     ```
   - Abre un navegador y ve a `http://127.0.0.1:8000/` para verificar que el proyecto se ejecuta correctamente.

## Solución de Problemas Comunes

- Si tienes problemas para instalar `psycopg2`, puede ser necesario instalar algunas dependencias adicionales en tu sistema. En algunos casos, utilizar `psycopg2-binary` puede ser una solución más fácil.
- Si encuentras errores relacionados con el PATH de PostgreSQL, asegúrate de que la ruta al directorio `bin` de PostgreSQL esté correctamente agregada a la variable de entorno PATH.
- Si al ejecutar `psql` te encuentras con errores, verifica que PostgreSQL esté instalado y el servicio esté ejecutándose.


