## Introducción
El manual se redacta con intención de conocer cómo se usa la base del conocimiento de la aplicación, para actualizar toda la documentación durante el desarrollo de la misma.

## Contenido
### Requisitos de instalación
El uso de Docusaurus requiere la instalación de [Node.js](https://nodejs.org/en/download/) (versión 18.0 o superior), por lo que se deberá implementar previo al uso de la base del conocimiento.

Una vez instalado, se podrá comprobar su instalación accediendo a **cmd** y ejecutando el siguiente comando:
```node -v```

### Instalación Docusaurus
Para poder utilizar Docusaurus e instalarlo correctamente, primero debemos clonar el repositorio donde está alojado el proyecto de Docusaurus.
* Link al repositorio: [Docusaurus](https://github.com/Aparking/BaseConocimiento)

Una vez clonado, se deberá navegar hacia la ruta ```Docusaurus/classic```, y ejecutar los siguientes comandos abriendo un terminal:
* Para instalar Docusaurus:
```npm install```

* Para arrancar Docusaurus:
```npm start```

Con esto, deberías poder abrir en local la base del conocimiento.

### Creación de documentos
En Docusaurus, todos los documentos que se suben se realizan con Markdown y se estructuran por carpetas dependiendo del contenido (para mejor referencia, mirar cómo se estructura nuestra base del conocimiento).

Creando simplemente un documento con extension .md, tendrás una nueva entrada añadida en la página.

Transformar documentos de texto en Markdown, es un proceso bastante sencillo a realizar por medio de IA. Aquí te dejo un página que sirve de ayuda para ello:
* [Word to Markdown Converter](https://word2md.com/)

Una vez subidos los documentos, solo quedaría hacer commit siguiendo los estándares definidos en la Gestión de la Configuración y reflejando los cambios en la rama ```main```, Vercel se desplegará automáticamente subiendo los nuevos cambios.

### Cómo reportar la IA usada en Markdown

Se accede al contenido de esta sección en el proyecto:

![image](https://github.com/Aparking/AparKing_Backend/assets/73227047/50683976-426b-4846-9e94-8637fe70f8e5)

Una vez localizados aquí, simplemente sería añadir una sección más a la tabla correspondiente donde se vaya a hacer el reporte de IA, incluyendo nombre, fecha y una descripción junto al link de la conversación (si se tuviese enlace).
