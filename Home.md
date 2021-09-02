Bienvenido a la wiki!

## Estructura del proyecto

```
|   .gitignore                         # Git: Archivos y directorios ignorados por Git
|   .prettierrc.json                   # Prettier: Configuración de formateo del código
|   package-lock.json                  # Npm: Instantánea del árbol de dependencias
|   package.json                       # Npm: El manifiesto, scripts de desarrollo y dependencias
|   README.md                          # Documentación
|
+---node_modules                       # Npm: Módulos de Node.js
|
+---public                             # Archivos estáticos (cuando compila son copiados)
|
+---src
|   |   app.js                         # Archivo de entrada
|   |
|   +---components                     # Componentes
|   |   |---formularioLogin            # Formulario de login
|   |   |   formularioLogin.js         # Lógica del formulario de login
|   |   |   formularioLogin.css        # Estilos del formulario de login
|   |
|   +---config                         # Configuración o constantes
|   |
|   +---pages                          # Páginas, pantallas o vistas
|   |   |   index.js                   # Archivo barrel
|   |   |---login                      # Página de login
|   |   |   login.js                   # Lógica de la página de login
|   |   |   login.css                  # Estilos de la página de login
|   |
|   +---router                         # Router
|   |       index.js                   # Instancia del router
|   |       rutas.js                   # Definición de las rutas
|   |
|   +---services                       # Servicios externos
|   |   +---api                        # Comunicación con el servidor
|   |   |       nombre-api.js          # Ejemplo de módulo
|   |   peticion.ts                    # Función que se encarga de hacer las peticiones
|   |
|   +---assets                         # Archivos estáticos (cuando compila son procesados por Webpack)
|   |   +---fonts                      # Fuentes
|   |   +---img                        # Imágenes
|   |   \---styles                     # Estilos CSS
|   |           index.css              # Archivos principal
|   |           fuentes.css            # Fuentes personalizadas
|   |           variables.css          # Variables
```

## Recursos útiles

[Diseño](https://www.figma.com/file/cv13MXRMnu8sKsXWmnvQvh/MANGO?node-id=33%3A2373)