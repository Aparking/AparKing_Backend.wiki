> *Si encuentras algún fallo en el manual contacta con **@alepervaz** o **@juancarlosrl**.*
# Índice
1. [Frontend](#Frontend)
   1. [Requisitos](#requisitos-frontend)
   2. [Guía de Instalación](#guia-instalacion-frontend)
   3. [Guía de Desinstalación](#guia-desinstalacion-frontend)
   4. [Recursos de Frontend](#recursos-frontend)
2. [Backend](#Backend)
   1. [Requisitos](#requisitos-backend)
   2. [Guía de Instalación](#guia-instalacion-backend)
   3. [Guía de Desinstalación](#guia-desinstalacion-backend)
   4. [Recursos de Backend](#recursos-backend)
3. [Extensiones de VSCode](#extensiones-vscode)
4. [Recursos Extra](#recursos-extra)
---
# Frontend

<a name="requisitos-frontend"><a/>
## Requisitos
### 1. Entorno de Desarrollo
- **NVM**: 1.1.12 (Windows) / 0.39.7 (MacOS y Linux)
- **Node**: 20.11.1 LTS
- **Angular**: 17.2.0
- **Ionic**: 7
- **Capacitor**
### 2. Dependencias
### Ionic
- PWA Elements
### Capacitor
- Geolocation
### 3. Extensiones de VSCode
- Angular Language Service
- Angular Snippets: 16
- Ionic

<a name="guia-instalacion-frontend"><a/>
## Guía de Instalación
### Instalación de NVM  - `Windows`
#### 1. Descarga el instalador de NVM
Descarga el archivo de `nvm-setup.exe` del siguiente [enlace](https://github.com/coreybutler/nvm-windows/releases/tag/1.1.12).
#### 2. Ejecuta el instalador y completa la instalación
#### 3. Comprueba la instalación de NVM
```Shell
nvm -v
```
### Instalación de NVM - `MacOS y Linux`
#### 1. Navegar al directorio de home
```Shell
cd ~
```
#### 2. Crea el archivo `.zshrc` (si no existe)
```Shell
touch .zshrc
```
#### 3. Instalar Rossetta - `MacOS Serie M`
```Shell
softwareupdate --install-rosetta
```
#### 4. Instala NVM
```Shell
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh | bash
```
Abre el archivo de `.zshrc` (o `bashrc` según tu caso):
```Shell
open ~/.zshrc
```
Comprueba que se han añadido las siguientes líneas:
```
export NVM_DIR="$HOME/.nvm"
[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"  # This loads nvm
[ -s "$NVM_DIR/bash_completion" ] && \. "$NVM_DIR/bash_completion"  # This loads nvm bash_completion
```
#### 5. Recarga la configuración del terminal
```Shell
source ~/.zshrc
```
#### 6. Comprueba la instalación de NVM
```Shell
nvm -v
```
### Instalación de Node
#### 1. Instala Node usando NVM
```Shell
nvm install 20.11.1
```
#### 2. Indica la versión de Node a usar
```Shell
nvm alias default v20.11.1
```
> Cierra y abre la terminal en caso de que no se actualice la versión que estás usando
#### 3. Limpia la cache:
```Shell
nvm cache clear
```
### Instalación de Angular
#### 1. Instala Angular de forma Global
```Shell
npm install -g @angular/cli@17.2.0
```
#### 2. Comprueba que se ha instalado correctamente
```Shell
ng version
```
### Instalación de Ionic
#### 1. Instalación de Ionic
```Shell
npm install -g @ionic/cli@7 native-run cordova-res
```
#### 2. Instalación de las dependencias de Ionic
```Shell
npm install -g @ionic/pwa-elements
```
#### 3. Instalación de dependencias de Capacitor
```Shell
npm install -g @capacitor/geolocation
```
### Configuración del Proyecto
#### Clonar el Proyecto desde GitHub
```Shell
git clone https://github.com/Aparking/AparKing_Frontend.git
```
### Uso de Angular
> En nuestro caso al usar Ionic **no vamos a hacer uso de estos comandos**
#### Crear Proyecto
> Este comando es sólo para inicializar un proyecto de 0, no hace falta que lo ejecutes
```Shell
ng new {nombre del proyecto}
```
#### Arrancar proyecto
```Shell
ng serve
```
### Uso de Ionic
#### 1. Crear Proyecto
> Este comando es sólo para inicializar un proyecto de 0, no hace falta que lo ejecutes
```Shell
ionic start {nombre del proyecto} tabs --type=angular --capacitor
```
#### 2. Arrancar proyecto
```Shell
ionic serve
```
Si estás usando `Windows` y te sale que la ejecución de scripts está deshabilitada sigue los siguientes pasos:
- Abre el PowerShell (no el cmd)
- Ejecuta el siguiente comando:
```Shell
set-executionpolicy remotesigned
```
### Extensiones de VSCode
- [Angular Essentials](https://marketplace.visualstudio.com/items?itemName=Gydunhn.angular-essentials)
- [Angular 17 Snippets](https://marketplace.visualstudio.com/items?itemName=Mikael.Angular-BeastCode)
- [Ionic](https://marketplace.visualstudio.com/items?itemName=ionic.ionic)
- [Ionic Snippets](https://marketplace.visualstudio.com/items?itemName=fivethree.vscode-ionic-snippets)

<a name="guia-desinstalacion-frontend"><a/>
## Guía de Desinstalación
### Desinstalar NVM - `MacOS y Linux`
#### 1. Elimina el directorio de NVM
```Shell
rm -rf $NVM_DIR
```
#### 2. Accede a la configuración de la consola
```Shell
open ~/.zshrc
```
#### 3. Elimina la configuración de la consola
Elimina el siguiente fragmento de la configuración:
```
export NVM_DIR="$HOME/.nvm"
[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"  # This loads nvm
[ -s "$NVM_DIR/bash_completion" ] && \. "$NVM_DIR/bash_completion"  # This loads nvm bash_completion
```
### Desinstalar Node
> [!Ojo]
> No puedes desinstalar la versión de Node que estás usando
#### 1. Instala versión nuevo:
```Shell
nvm install 20.11.1
```
#### 2. Desinstalar versión antigua
```Shell
nvm use 20.11.1 && nvm uninstall {versión antigua}
```
### Desinstalar Angular
#### 1. Desinstala Angular:
```Shell
npm uninstall -g @angular/cli@17.3
```
#### 2. Limpia la cache:
```Shell
npm cache verify
```
### Desinstalar Ionic
#### 1. Desinstala Ionic
```Shell
npm uninstall -g @ionic/cli@7
```

<a name="recursos-frontend"><a/>
## Recursos de Frontend
- [Angular](https://youtu.be/JWhRMyyF7nc)
- Ionic `TO-DO`
- [Ionic UI Components](https://ionicframework.com/docs/components)
- Capacitor `TO-DO`
---
# Backend

<a name="requisitos-backend"><a/>
## Requisitos
### 1. Entorno de Desarrollo
- **Git**
- **Python**: 3.10.11
- **Django**: 
- **PostgreSQL**: 16.2
### 2. Dependencias
- Django Rest Framework
- Django CORS Headers
### 3. Extensiones de VSCode
- Python Extension Pack

<a name="guia-instalacion-backend"><a/>
## Guía de Instalación
### Instalación de Git
#### 1. Descarga el instalador de Git
Descarga el archivo de instalación del siguiente [enlace](https://git-scm.com/downloads).
#### 2. Ejecuta el instalador y completa la instalación
> [!Ojo]
> Asegúrate de elegir `Git from the command line and also from 3rd-party software` cuando se te pregunte sobre el PATH.

#### 3. Comprueba la instalación de Git
```Shell
git --version
```
### Instalación de Python - `Windows`
#### 1. Descargar el instalador de Python
Descarga el archivo de instalación del siguiente [enlace](https://www.python.org/downloads/release/python-31011/).
#### 2. Ejecuta el instalador y completa la instalación. 

> [!Ojo]
> Asegúrate de marcar la casilla `Add Python 3.10 to PATH` al comienzo de la instalación.
#### 3. Comprueba la instalación de Python 
```Shell
python --version
```
### Instalación de Python - `MacOS y Linux`
> [!TO-DO]
> TO-DO
### Instalación de PostgreSQL - `Windows`
#### 1. Descargar el instalador de PostgreSQL
Descarga el archivo de instalación de la `versión 16.2` del siguiente [enlace](https://www.enterprisedb.com/downloads/postgres-postgresql-downloads).
#### 2. Ejecuta el instalador y completa la instalación. 
#### 3. Configura las variables de entorno
1. En el buscador de `Windows` escribe `Variables de Entorno`.
2. En la parte inferior haz click en `Variables de Entorno`.
3. En la sección `Variables del Sistema`, busca `Path`y selecciona `Editar`.
4. Agrega la siguiente ruta:
```Shell
C:\Program Files\PostgreSQL\16\bin
```
#### 4. Comprueba la instalación de PostgreSQL 
```Shell
psql --version
```
### Instalación de PostgreSQL - `MacOS y Linux`
#### 1. Instala Homebrew
```Shell
/bin/bash -c "$(curl -fsSL
https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```
#### 2. Instala PostgreSQL con Homebrew
```Shell
brew install postgresql@16
```
Abre el archivo de `.zshrc` (o `bashrc` según tu caso):
```Shell
open ~/.zshrc
```
Añade las siguientes líneas:
```Shell
# PostgreSQL
export PATH="/opt/homebrew/opt/postgresql@16/bin:$PATH"
```
#### 3. Recarga la configuración del terminal
```Shell
source ~/.zshrc
```
#### 4. Comprueba la instalación de PostgreSQL 
```Shell
psql --version
```
#### 5. Arranca la base de datos
Si quieres que se arranque al encender el equipo usa el siguiente comando:
```Shell
brew services start postgresql@16
```
Si sólo quieres que se arranque una vez usa el siguiente comando:
```Shell
LC_ALL="C" /opt/homebrew/opt/postgresql@16/bin/postgres -D /opt/homebrew/var/postgresql@16
```
### Configuración del proyecto
#### 1. Clonar el Proyecto desde GitHub
```Shell
git clone https://github.com/Aparking/AparKing_Backend.git
```
#### 2. Activar el Entorno Virtual
##### 1. Instalar Virtualenv:
```Shell
pip install virtualenv
```
##### 2. Crear un Entorno Virtual:
```Shell
python -m venv venv
```
##### 3. Activar el Entorno Virtual:
Para `Windows` usa el siguiente comando:
```Shell
.\venv\Scripts\activate
```
Para `MacOS y Linux` usa el siguiente comando:
```Shell
source ./venv/bin/activate
```
Cuando quieras desactivar el Entorno Virtual usa el siguiente comando:
```Shell
deactivate
```
#### 3. Instalar Django y Otras Dependencias:
```Shell
pip install -r requirements.txt
```
### Configurar la Base de Datos PostgreSQL
#### 1. Abre psql
Para `Windows` ejecuta el siguiente comando:
```Shell
psql -U postgres
```
Para `MacOS y Linux` ejecuta el siguiente comando:
```Shell
psql -U {tu nombre de usuario del SO} postgres
```
#### 2. Crear la Base de Datos
```sql
CREATE DATABASE aparking_db;
```
Respuesta: `CREATE DATABASE`
> Si necesitas borrar la base de datos ejecuta el siguiente comando
```sql
DROP DATABASE aparking_db;
```
Respuesta: `DROP DATABASE`
#### 3. Conéctate a la base de datos
```sql
\c aparking_db
```
Respuesta: `Ahora está conectado a la base de datos «aparking_db» con el usuario «{tu nombre de usuario}».`
#### 4. Crea el usuario para la base de datos
```sql
CREATE USER aparking WITH PASSWORD 'aparking';
```
```sql
ALTER ROLE aparking SET client_encoding TO 'utf8';
```
Respuesta: `ALTER ROLE`
```sql
ALTER ROLE aparking SET default_transaction_isolation TO 'read committed';
```
Respuesta:
Respuesta: `ALTER ROLE`
```sql
ALTER ROLE aparking SET timezone TO 'UTC';
```
Respuesta: `ALTER ROLE`
#### 5. Otorga todos los permisos
```sql
ALTER USER aparking WITH SUPERUSER;
```
Respuesta: `ALTER ROLE`
```sql
GRANT ALL PRIVILEGES ON DATABASE aparking_db TO aparking;
```
Respuesta: `GRANT`
```sql
GRANT ALL PRIVILEGES ON ALL TABLES IN SCHEMA public TO aparking;
```
Respuesta: `GRANT`
```sql
GRANT ALL PRIVILEGES ON ALL SEQUENCES IN SCHEMA public TO aparking;
```
Respuesta: `GRANT`
```sql
GRANT ALL PRIVILEGES ON ALL FUNCTIONS IN SCHEMA public TO aparking;
```
Respuesta: `GRANT`
#### 6. Sal de psql
```sql
\q
```
### Actualizar Configuración de Django
#### 1. Navega al archivo `local_settings.py` 
Se encuentra en la carpeta del proyecto Django.
> Cópialo de local_settings_example.py
#### 2. Encuentra la sección `DATABASES`
Actualízala con la información de la base de datos PostgreSQL:
```python
DATABASES = {
	'default': {
		'ENGINE': 'django.db.backends.postgresql',
		'NAME': 'aparking_db',
		'USER': 'aparking',
		'PASSWORD': 'aparking',
		'HOST': 'localhost',
		'PORT': '5432',
	}
}
```
### Uso de Django
#### 1. Crear Super Usuario:
> Necesitas haber ejecutado antes el `migrate` para poder crear un super usuario
Crea un super usuario para acceder al panel de administración de Django:
```Shell
python manage.py createsuperuser
```
> Sigue las instrucciones en la terminal para configurar el super usuario.

Configura el super usuario de la siguiente forma:
- **Username**: admin
- **Email address**: déjalo vacío (enter)
- **Password**: admin
- **Bypass password**: y
#### 2. Hacer Migraciones
```Shell
python manage.py makemigrations
```
#### 3. Aplicar Migraciones
Con el entorno virtual activado y en el directorio del proyecto, ejecuta:
```Shell
python manage.py migrate
```
#### 4. Ejecutar el Servidor de Desarrollo
```Shell
python manage.py runserver
```
   - La ruta por defecto es `http://127.0.0.1:8000/`.
#### 5. Comprueba que Django se ha configurado correctamente
Accede a la ruta `http://127.0.0.1:8000/admin` y comprueba que puedes acceder con el super usuario creado anteriormente.

<a name="guia-desinstalacion-backend"><a/>
## Guia de Desinstalación
> TO-DO

<a name="recursos-backend"><a/>
## Recursos de Backend
- Django `TO-DO`
- [Django Rest Framework](https://www.django-rest-framework.org/tutorial/quickstart/)
---
<a name="extensiones-vscode"><a/>
# Extensiones de VSCode
- **ESLint**
- **Prettier**
   
   Configuración:
   ```json
   "editor.formatOnSave": true,
   "editor.codeActionsOnSave": {
       "source.organizeImports": true
   }
   ```
- **GitLens**
- **Thunder Client**
- **EditorConfig fro VSCode**
- **Path Intellisense**
- **Auto Rename Tag**
- **Auto Close Tag**

<a name="recursos-extra"><a/>
# Recursos Extra
- [UML](https://drive.google.com/file/d/1RUGeWm69W2DxBIdpvVHHlDddUT2H9cu4/view?usp=sharing](https://drive.google.com/file/d/1RUGeWm69W2DxBIdpvVHHlDddUT2H9cu4/view?usp=sharing "https://drive.google.com/file/d/1RUGeWm69W2DxBIdpvVHHlDddUT2H9cu4/view?usp=sharing")
- Angular + Django 
	- [Parte 1](https://youtu.be/z_H-oxQVsPw?list=PLffr_B-r5kqqxZ5rfJtFgcVr_BtgoAplp)
	- [Parte 2](https://youtu.be/kXxmhFk6STc)