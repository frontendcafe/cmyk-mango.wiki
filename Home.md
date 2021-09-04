Bienvenido a la wiki!

## Estructura del proyecto

```
|   index.html                         # Archivo HTML de entrada
|
+---js                                 # Lógica (archivos .js)
|   index.js                           # Lógica de la app
|   login.js                           # Lógica de la página de login
|   registro.js                        # Lógica de la página de registro

+---css                                # Estilos CSS (archivos .css)
|   index.js                           # Estilos de la app
|   login.css                          # Estilos de la página de login
|   registro.css                       # Estilos de la página de registro
|
+---assets                             # Archivos estáticos
|   |   +---img                        # Imágenes
|
|   .gitignore                         # Git: Archivos y directorios ignorados por Git
|   .prettierrc.json                   # Prettier: Configuración de formateo del código
|   package-lock.json                  # Npm: Instantánea del árbol de dependencias
|   package.json                       # Npm: El manifiesto, scripts de desarrollo y dependencias
|   README.md                          # Documentación
|
+---node_modules                       # Npm: Módulos de Node.js
```

## Archivos HTML

index.html: home, registrarse, iniciar sesión, mis reuniones nuevo perfil

reuniones.html: mis reuniones

reunion.html: detalles de reunión, votación completa

nueva-reunion.html: nueva reunión, opciones disponibles, enviar encuesta, confirmación

perfil.html: mi perfil

votaciones.html: votaciones

## Consideraciones técnicas

### Convenciones de naming

Usar camelCase para el nombre de las variables
```
let name = 'Juan';
```

Usar UPPERCASE para el nombre de las constantes
```
const APP_NAME = 'Mango';
```

Usar camelCase para el nombre de las funciones
```
function createHello(name) {
  return `Hello ${name}`;
}
```

## Recursos útiles

[Diseño](https://www.figma.com/file/cv13MXRMnu8sKsXWmnvQvh/MANGO?node-id=33%3A2373)