# Introducción

Vue es un framework progresivo para construir interfaces de usuario ([Vue](https://v3.vuejs.org/guide/introduction.html (opens new window) #)). Se construye sobre HTML, CSS y JavaScript y proveé modelos declarativos y basados en componentes que nos ayudan a desarrollar interfaces de usuario de forma muy eficiente. 

Para trabajar con Vue tenemos dos opciones. La primera es descargárnos las dependencias a través de `npm` como vermos más adelante. La segunda y mucho más sencilla es hacer referencia al CDN desde nuestro sitio web simplemente incluyendo el script `<script src="https://unpkg.com/vue@3"></script>`

Lo que vamos a hacer entonces es abrir Visual Studio Code, abrir un directorio que llamamos Vue y en él mismo creamos un archivo `index.html` con el siguiente contenido:

```html
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <script src="https://unpkg.com/vue@3"></script>

    <title>Vue</title>
</head>
<body>
    
</body>
</html>
``` 

El siguiente paso es crear un `div` dentro el `body` con `id="app"`. Dentro de este `div` vamos a tener incorporado **Vue** de modo que podríamos tener una parte con **Vue** y el resto con HTML u otro. Vamos a incluir también al final un archivo que definiremos a continuación y llamaremos `main.js`.

```html
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <script src="https://unpkg.com/vue@3"></script>

    <title>Hola Mundo</title>
</head>
<body>
    <div id="app">

    </div>

    <script src="main.js"></script>
</body>
</html>
```

A continuación creamos un archivo `main.js` en el mismo directorio con la siguiente información:

```javascript
console.log('Funcionando')
```

Finalmente hacemos click con el botón derecho en `index.html` y vamos a `Open with Live Server`. Esto efectivamente va a abrir nuestro archivo en el navegador donde si vamos a la consola veremos un mensaje de **Vue** aparte del `'Funcionando'` que pusimos nosotros.

```console
You are running a development build of Vue.
Make sure to use the production build (*.prod.js) when deploying for production.
```

A continuación volvemos al `main.js`, borramos el `console.log` y agregamos el siguiente contenido en donde declaramos una constante que llamamos `app` y lo instancias con `Vue.createApp()` el cual recibe un objeto. En dicho objeto creamos un método que se llama `data()` y devuelve un objeto con un atributo que se llama `titulo` el cual vincularemos en nuestra página web.

```javascript
const app = Vue.createApp({
    data() { 
        return {
            titulo: 'Este es un hola mundo con Vue.js'
        }
    }
})
```

