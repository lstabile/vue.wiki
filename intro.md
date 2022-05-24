# Introducción

Vue es un framework progresivo para construir interfaces de usuario ([Vue](https://v3.vuejs.org/guide/introduction.html)). Se construye sobre HTML, CSS y JavaScript y proveé modelos declarativos y basados en componentes que nos ayudan a desarrollar interfaces de usuario de forma muy eficiente. 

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

Para vincular el archivo index.html con la aplicación con **Vue** necesitamos definir otro script desde el html que corresponde a montar nuestra aplicación con **Vue**. El script se corresponde a una línea en la que definimos una constante que llamamos `mountedApp` y le asignamos el valor que retorna `app.mount("#app")` donde el objeto `app` al que se le aplica el mount es el nombre de la constante (definido en `main.js`) que devuelve la función `Vue.createApp()`. Luego, el parámetro `"#app"` se corresponde al id elegido en el `div` dentro del `body` del html. Dentro del mismo mostramos el contenido del atributo titulo del objeto devuelto por la funciono `data()` en un `h1` haciendo uso de la anotación de **Vue** para tal fin que es con doble llaves `{{ }}`. Tiene que estar dentro del `div` que tiene el `id="app"`.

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
    <div id="app">
        <h1>{{titulo}}</h1>
    </div>

    <script src="main.js"></script>
    <script>
        const mountedApp = app.mount('#app');
    </script>
</body>
</html>
```

Otro punto importante a notar es que `Vue.createApp()` se conoce dentro de main.js porque viene del CDN incluido en el archivo `index.html`. El orden de los `script` también son importantes. En el `head` se incluye el CDN con `<script src="https://unpkg.com/vue@3"></script>`, luego al final del `body` se incluye el `main.js` con `<script src="main.js"></script>` y finalmente lo montamos con `<script> const mountedApp = app.mount('#app'); </script>`.

# Conceptos básicos
## Renderizar datos de forma declarativa

Las dobles llaves utilizadas en el ejemplo de arriba `{{}}` nos permiten escribir expresiones de JavaScript dentro del HTML. Por ejemplo `<h2>{{cantidad > 1000? 'es mayor a mil.' : 'es menor a mil'<h2>`. Ese valor se debería agregar como atributo al objeto que devuelve la función `data()` de `app`.

## Atributo v-bind

Para crear vínculos reactivos entre nuestros datos y los **"atributos de HTML"** utilizamos una directiva de **Vue** llamada `v-bind`. Volviendo al ejemplo podemos tener los siguiente en nuestro `main.js`.

```javascript
const app = Vue.createApp({
    data() {
        return {
            cuenta: 'Vista',
            cantidad: 0,
            enlaceYoutube: 'https://youtube.com/bluuweb',
        }
    }
})
```
Si quisiéramos agregar la referencia al `enlaceYouTube` a un ancla deberíamos usar `<a v-bind:href="enlaceYoutube">Youtube</a>` (abreviado: `<a :href="enlaceYoutube">Youtube</a>`) pues `<a href="{{enlaceYoutube}}">Youtube</a>` no va a funcionar. Quedaría entonces:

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
    <div id="app">
        <h1>Mi banco {{titulo}}</h1>
        <h2>Saldo: {{cantidad}}</h2>
        <a :href="enlaceYoutube">youtube</a>
    </div>

    <script src="main.js"></script>
    <script>
        const mountedApp = app.mount('#app');
    </script>
</body>
</html>
```

De modo que no vamos a usar las dobles llaves cuando se refieran a los atributos en HTML. 

## v-if v-else

`v-if` y `v-else` son directivas para trabajar con datos condicionales, por ejemplo:

```html
<h2 v-if="activa">Cuenta activada</h2>
<h2 v-else>Cuenta desactivada</h2>
```
En este caso si `activa` vale `true`, se estaría pintando el primer `<h2>` y en caso contrario se estaría pintando el segundo `<h2>`. 

También podríamos tener más de una condición tal como mostramos a continuación:

```html
<h2 v-if="cantidad > 100">Cantidad: {{cantidad}}</h2>
<h2 v-else-if="cantidad <= 100 && cantidad > 0">
    Cantidad: <span style="color:red">{{cantidad}}</span>
</h2>
<h2 v-else>Sin cantidad: {{cantidad}}</h2>
```

## v-for

Podemos recorrer array de objetos con la directiva `v-for`.

```html
<hr>
<h2>Servicios disponibles:</h2>
<ul>
    <li v-for="item in servicios">{{item}}</li>
</ul>
```

```javascript
const app = Vue.createApp({
    data() {
        return {
            cuenta: 'Vista',
            cantidad: 200,
            estado: true,
            servicios: ['Transferencias', 'Pagos', 'Giros']
        }
    }
})
```

Generalmente el `v-for` nos pide una `key` de modo que cada elemento de la colección sea único. Para el caso de arriba podríamos usar el índice del array como clave (`:key`). El hecho de agregar `:key` lo que estamos haciendo es usar `v-bind` tal como lo vimos arriba en su forma abreviada. A su vez, para utilizar los índices del array declaramos el `v-for` de la siguiente manera `v-for="(item, index) in servicios" :key="index"` de modo que incluso podríamos pintarlo en la página como vemos a continuación:

```html
<hr>
<h2>Servicios disponibles:</h2>
<ul>
    <li v-for="(item, index) in servicios" :key="index">{{index + 1}} - {{item}}</li>
</ul>
```

## v-on:click

Nos permite capturar el evento click por ejemplo de un botón. A continuación vamos a modificar la cantidad de saldo de nuestra cuenta haciendo click en un botón para incrementarlo de a 100. Agregamos entonces:

```html
<hr>
<button v-on:click="agregarSaldo" >Aumentar Saldo</button>
```

También podemos escribirlo de forma abreviada utilizando `@` tal como vemos a continuación `<button @click="agregarSaldo">Agregar Saldo</button>`. El método `agregarSaldo` debemos definirlo en nuestro archivo `main.js` de la siguiente manera:

```javascript
const app = Vue.createApp({
    data() {
        return {
            cuenta: 'Vista',
            cantidad: 200,
            estado: true,
            servicios: ['Transferencias', 'Pagos', 'Giros']
        }
    },
    methods: {
        agregarSaldo() { 
            this.cantidad = this.cantidad + 100
        }
    }
})
```

Como vemos arriba, por medio de `this` podemos acceder al objeto que devuelve la operación `data()`. 

## Desactivar botón


