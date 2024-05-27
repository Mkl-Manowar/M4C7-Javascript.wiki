# JavaScript
## ¿Que es?

**JavaScript**, comúnmente abreviado **JS**, es un lenguaje de programación orientado a objetos (OOP). Es una de los pilares de la web, ya que junto a HTML y CSS la gran mayoría de webs unan Javascript en la parte clientside de las páginas web. 

La característica diferenciadora de JS frente a otros lenguajes de programación es que puede ser leído, interpretado y ejecutado por la mayoría de navegadores web. Los otros lenguajes de programación precisan de algún tipo de framework para poder entender y ejecutar los comandos. Esto hace que JS sea el lenguaje predilecto a la hora de trabajar con páginas web, ya que no es necesario el uso de software externo que traduzca el código para que el navegador pueda entenderlo.

## Usos de JavaScript
* Desarrollo web: Puedes usar AngularJS para añadir más dinamismo a tus paginas web.
* Aplicaciones web: Mediante el uso de APIs, podemos tener aplicaciones potentes y detalladas ademas de faciles de utilizar. React es una biblioteca de codigo abierto que puede ayudar en este caso.
* Aplicaciones de servidor: Con la ayuda de Node.js, puedes utilizar JavaScript en servidores.
Relojes Inteligentes: Con la biblioteca PebbleJS, puedes usar JavaScript en relojes inteligentes para ayudar en las funcionalidades que requieran internet.

## Limitaciones de JavaScript
* Complejidad: Para dominar un lenguaje como JavaScript, un programador debe tener un conocimiento muy profundo del lenguaje para poder escribir scripts avanzados.
* Rendimiento: Pese a ser un lenguaje considerado ligero, JavaScript no proporciona el mismo nivel de rendimiento que otros lenguajes, ya que un programa complejo escrito en JS será más lento que otro en por ejemplo C++, aunque al ser utilizado principalmente para tareas sencillas en navegador, no hay perdida de rendimiento.
* Riesgos de seguridad: JavaScript puede ser utilizado para inyectar código no proveniente de la pagina web en el navegador del visitante.

# Tipos de datos en JavaScript
El último estándar ECMAScript define los tipos de datos primitivos (que no son objetos) y los complejos (objetos).

## Tipos de Datos Primitivos
* String: Los strings (o cadenas) son una lista de caracteres que conforman un texto.
* Numero: Son números. Por la manera en que JS almacena los números no es necesario usar _int_, _float_, etc, para declarar diferentes valores numéricos.
* Booleano: Solo pueden tener dos valores, verdadero o falso.
* Null: Este tipo solo tiene el valor _null_.
* Indefinido: Es una variable a la que no se le ha asignado un valor.
* Simbolo: Asignan un identificador único a un objeto.

### Ejemplos
Para declarar una variable hay que poner _var_ seguido del nombre de la variable, seguido del signo igual(=) y el valor de esta. JavaScript puede detectar automáticamente el tipo de dato que has ingresado por lo que no es necesario una sintaxis especifica para cada uno.

`var + nombreDeLaVariable = valor`

```
var string = "Esto es un string"
var number = 7
var boolean = True
var null = null
var undefined;
var Symbol = Symbol("identificador")
```

## Tipos de Datos No-Primitivos
Objetos: Los objetos en JavaScript son estructuras para almacenar una cantidad de datos. Pueden crearse usando llaves {} o le palabra clave _new_. Entender los objetos es fundamental ya que prácticamente todo es un objeto en JS.

### Creación de Objetos
Ambos de estos métodos son válidos para crear objetos:

`let car = new Object();`

`let car = {};`

### Ejemplos
```
var nombreObjeto = {
key1: "valor",
key2: "valor2,
key3: "valor3
}
```
#  Strings en JavaScript
Los **strings** o **datos de cadena** son secuencias de caracteres usadas para representar texto. Se utilizan entre comillas (‘ ‘) o comillas dobles(” “) y utilizan varios métodos para manipular el texto.

Partiendo de este ejemplo:

```
let ejemplo = "Estoy aprendiendo Javascript";
```
Veremos varios métodos que nos servirán para transformar el string de ejemplo de varias maneras.

## Métodos de Strings 
Estos son algunos de los métodos que podemos usar para transformar un string:

### Slice()
Slice(): Este método te permite cortar una parte que puedes definir con un índice inicial(recordando que el índice empieza en 0) y un índice final y te devuelve una nueva cadena.

```
let ejemplo = "Estoy aprendiendo Javascript";

let corteUno = ejemplo.slice(0,5);
let corteDos = ejemplo.slice(6,17);
let corteTres = ejemplo.slice(18,-1);

console.log(corteUno);
console.log(corteDos);
console.log(corteTres);

Output

Estoy
aprendiendo
Javascript

```

### Replace()
Replace(): Este método reemplaza una parte de la cadena con otra, dejando la original intacta.

```
let ejemplo = "Estoy aprendiendo Javascript";

let newString = ejemplo.replace("Javascript", "Python");

console.log(newString);

Output

Estoy aprendiendo Python
```
### toLowerCase() y toUpperCase()
toLowerCase(): Cambia todos los caracteres a minúsculas.
toUpperCase(); Hace lo mismo pero a mayúsculas.

```
let ejemplo = "Estoy aprendiendo Javascript";

console.log(ejemplo.toLowerCase());

Output

estoy aprendiendo javascript
```

### Concat()
Concat(): Combina dos strings y devuelve una nueva combinada.

```
let ejemplo = "Estoy aprendiendo Javascript";

let newString = " y es muy divertido!"

console.log(ejemplo.concat(newString));

Output

Estoy aprendiendo Python y es muy divertido!
```

Esto son solo algunos ejemplos de los varios métodos que hay disponibles, puedes aprender más sobre ellos en este [enlace.](https://www.w3schools.com/js/js_string_methods.asp)

# Condicionales
## ¿Qué son?
Los condicionales nos permiten ejecutar bloques de código dependiendo de si se cumplen ciertas condiciones o no. Si una condición se cumple, se ejecutara un bloque de código, si no se cumple se ejecutara otro.

## Tipos de Condicionales en JavaScript

Hay varios métodos que se pueden utilizar para declarar condicionales en JavaScript.

### if
La declaración _if_ ejecuta un bloque de código si una condición especifica es verdadera.

```
let edad = 27;

if (edad < 18) {
    console.log("No tienes edad suficiente para conducir");
}

Output
No tienes edad suficiente para conducir
```

### if-else
En la declaración _if-else_ realizara una acción para una condición especifica. Si la condición de _if _no es verdadera, se realizara lo que haya en la declaración _else_.

```
let edad = 14;

if (edad >= 18) {
    console.log("Tienes edad suficiente para conducir");
} else {
    console.log("No tienes edad suficiente para conducir";

Output
No tienes edad suficiente para conducir
```

### else-if
La declaración else if te permite manejar múltiples condiciones y resultados basado en si son verdaderas o falsas.

```
let edad = 17;

if (edad < 16) {
    console.log("No tienes edad suficiente edad para conducir");
} else if (edad < 18 {
    console.log("Puedes conducir con la autorización de un adulto";
} else {
    console.log("Puedes conducir")

Output
Puedes conducir con la autorización de un adulto
```

# Operador ternario
## ¿Que es?
El operador ternario es una forma de expresar las declaraciones condicionales de forma más compacta. En lugar de usar `if-else` usaremos la el simbolo `?`.

La sintaxis del operador ternario es la siguiente `condición ? valor si verdadero : valor si falso`

### Ejemplo:
```
let edad = 19;

var resultado = (edad < 18) ? console.log("No tienes edad suficiente para conducir") : console.log("Tienes edad suficiente para conducir");

console.log(resultado);

Output
Tienes edad suficiente para conducir
```
## Operador ternario anidado
Si en lugar de hacer una simple operación binaria, queremos usar el operador ternario para realizar condicionales más complejos, podemos utilizar operadores ternarios anidados.
Hemos de tener en cuenta que hacer esto complicara el código haciéndolo más difícil de leer, por lo que no es muy recomendable.

```
let edad = 17;

var resultado = (edad < 16) 
? console.log("No tienes edad suficiente para conducir") 
: (edad >= 18)
? console.log("Puedes conducir")
: console.log("Puedes conducir con la autorización de un adulto")

console.log(resultado);

Output
Puedes conducir con la autorización de un adulto
```
Puedes utilizar cuantos operadores ternarios quieras, pero es una practica recomendable usarlos solo para operaciones binarias para no complicar el código inecesariamente.

# Declaración de Funciones y Expresión de Funciones

Las funciones en JavaScript nos permiten llevar a cabo un conjunto de cálculos o acciones. En este apartado veremos la diferencia entre la **expresión** de funciones y la **declaración o definición** de funciones.

## Declaración de funciones
Una declaración de función, también conocida como definición de función, declara una función con la palabra clave función. La declaración de función debe tener un nombre. No requiere que se le asigne una variable ya que funcionan por su cuenta y son ejecutadas antes que cualquier otro bloque de código. La función puede accederse antes y después de la definición.

Syntaxis
```
function ejemploFuncion(x, y) {
    console.log( x + y);

var resultado = ejemploFuncion(3, 5);
console.log(resultado);

Output
8
```

## Expresión de funciones
Es similar a la declaración de función, pero no hace falta darle nombre, además pueden almacenarse en variables. Las expresiones de funciones se cargan y ejecutan solo cuando se alcanza esa línea de código y solo puede accederse después de la definición de la función.

Syntaxis
```
let suma = function (x, y) {
    console.log(x + y);

let resultado = suma(3, 3);
console.log(resultado);

Output
6
```

## Diferencias principales entre Declaración y Expresión de Funciones
### Declaración de Funciones
* La función debe tener nombre
* No requiere que se le asigne una variable
* El código se ejecuta antes que el resto
* Puedes acceder a la función antes y después de declararla

### Expresión de funciones
* No necesitan nombre
* Se pueden almacenar en una variable
* Se cargan y ejecutan solo cuando el interprete del programa llega a esa línea de código
* Solo se puede acceder a la función una vez definida

# La palabra clave _This_ en JavaScript
La palabra clave **this** se refiere a un objeto. El objeto al que se refiere variara dependiendo de como y donde se use **this**.

* En un método, **this** hace referencia al _objeto_.
* Por si solo, **this** se refiere al _objeto global_. En una ventana de navegador hará referencia a el objeto _global window_.
* En una función, **this** se refiere al _objeto global_ y si es una función en modo estricto **this** es _indefinido_.
* En un evento, **this** hace referencia al _elemento_ que recibe ese evento.

## This en objetos
En el siguiente ejemplo usaremos **this** para acceder a las propiedades del objeto.

```
let persona = {
    nombre: "Mikel",
    apellido: "Chaparro",
    nombreCompleto : function() {
        return this.nombre + " " + this.apellido;
    }
};

console.log(persona.nombreCompleto());

Output
Mikel Chaparro
```

En este caso, **this** hace referencia al objeto "persona" y siempre apuntara al valor que tenga el parámetro del objeto al que hace referencia.
## Call() y Apply()

Podemos utilizar los métodos _call()_ y _apply()_ para llamar un método de un objeto con otro objeto como argumento.

```
let persona = {
  nombreCompleto: function() {
    return this.nombre + " " + this.apellido;
  }
}

let persona2 = {
  nombre: "Mark",
  apellido: "Hamill",
}

var resultado = persona.nombreCompleto.call(persona2);

console.log(resultado)

Output
Mark Hamill
```

En este ejemplo hemos utilizado el método _call()_ para que persona utilice persona2 como argumento

## Bind()

Usando el método _bind()_ un objeto puede tomar prestado un método de otro objeto.

```
let persona = {
  nombre: "Mark",
  apellido: "Hamill",
  nombreCompleto: function() {
    return this.nombre + " " + this.apellido;
  }
}

let admin = {
  nombre: "Mark",
  apellido: "Hamill",}

let nombreAdmin = persona.nombreCompleto.bind(admin)

console.log(nombreAdmin());

Output
Mark Hamill
```

En este ejemplo, usamos _bind()_ para tomar prestado el método nombreCompleto de persona y usarlo en el objeto admin para despues imprimirlo en la consola.

## Orden de precedencia de This

El orden de prioridad de this es el sigiente:

1. bind()
1. apply() h call()
1. Método de un objeto
1. Global

Para determinar a que hace referencia **this** hazte estas preguntas.

* Está **this** siendo utilizado en una función invocada usando bind()?
* Está **this** siendo utilizado en una función invocada usando apply()?
* Está **this** siendo utilizado en una función invocada usando call()?
* Está **this** siendo utilizado en una función en un objeto(método)?
* Está **this** siendo utilizado en una función de alcance global ?