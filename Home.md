# Course Checkpoint 8. Preguntas Teóricas

## 1. ¿Qué tipo de bucles hay en JS?

Una de las principales ventajas de la programación es la posibilidad de crear bucles y repeticiones para tareas específicas, y que no tengamos que realizar el mismo código varias veces de forma manual.

![Bucle JS](https://lenguajejs.com/fundamentos/introduccion/conceptos-previos/bucles-iteraciones.png)

Los bucles nos permiten simplificar nuestro código, que sea más fácil de leer e incluso más fácil de modificar y mantener.

### Conceptos de bucles

Antes de ver cómo funcionan los diferentes tipos de bucles, es necesario conocer algunos conceptos básicos relacionados con los bucles.

![Bucles img JS](https://lenguajejs.com/fundamentos/estructuras-de-control/flujo-de-ejecucion/bucles-flujo-repeticion.png)

#### Condición

En los bucles, se evalúa una condición para saber si se debe seguir repitiendo el bucle o se debe finalizar. Habitualmente, lo que se suele hacer es establecer que si la condición es verdadera, se vuelve a repetir el bucle. Por el contrario, si es falsa, se finaliza. Sin embargo, esta condición puede variar dependiendo de la implementación.

#### Iteración

Esto se refiere a cada una de las repeticiones de un bucle. Por ejemplo, si un bucle se repite como en el primer gráfico (de 0 a 3*), se dice que hay 4 iteraciones.

#### Contador

Muchas veces, los bucles que creamos incorporan un contador, que no es más que algo que irá guardando un número para contar el número de repeticiones realizadas, y así finalizar cuando se llegue a otro número concreto. Dicho contador hay que inicializarlo (crearlo y darle un valor) antes de comenzar el bucle.

#### Incremento

Al igual que tenemos un contador en un bucle, también debemos tener una parte donde hagamos un incremento (o un decremento) de dicho contador. Si no lo tuviéramos, el contador no cambiaría y la condición siempre sería verdadera, por lo que sería imposible salir del bucle.

#### Bucle infinito

Es posible que cometamos un error creando el bucle y nos quedemos en un bucle infinito, es decir, en una situación donde nuestro programa se queda eternamente en bucle y nunca termina. Esta situación siempre hay que evitarla. Para ello, lo que debemos hacer es siempre comprobar que existe un incremento (o decremento) y que en algún momento la condición va a ser falsa y se podrá salir del bucle.

>Si se produce un bucle infinito, nuestro programa se quedará atascado y tendremos que forzar para finalizarlo. Siempre hay que tener cuidado al crear un bucle para que no sea infinito.


### Tipos de Bucles en JavaScript

#### 1.  Bucle while

El `bucle while` ejecuta un bloque de código siempre que la condición especificada sea true. Es decir que se repite, revisando la condición en cada iteración y sólo se detiene cuando la condición es falsa. Es útil cuando no se sabe de antemano cuántas veces se debe ejecutar el bucle. Es posible usar la sentencia `break` para interrumpir el bucle, y también la sentencia `continue` para avanzar a la siguiente iteración.

Sintaxis
```javascript
while (condición) {
    // Código a ejecutar en cada iteración
}
```
Aquí, la `condición` se evalúa antes de cada iteración. Si es _true_, el bucle continúa; si es _false_, el bucle se detiene.

Por ejemplo:
```javascript
let i = 0;  // Inicialización de la variable contador

// Condición: Mientras la variable contador sea menor de 5
while (i < 5) {
  console.log("Valor de i:", i);

  i = i + 1; // Incrementamos el valor de i
}
```
Veamos qué es lo que ocurre a la hora de ejecutar este código:

  1. Antes de entrar en el `bucle while`, se inicializa la variable i al valor 0.
  2. Antes de realizar la primera iteración del bucle, comprobamos la condición.
  3. Si la condición es verdadera, hacemos las tareas que están indentadas dentro del bucle.
  4. Mostramos por pantalla el valor de i.
  5. Luego, incrementamos el valor de i sumándole 1 a lo que ya teníamos en i.
  6. Terminamos la iteración del bucle, por lo que volvemos al inicio del while a hacer una nueva iteración.
  7. Volvemos al punto 2. donde comprobamos de nuevo la condición del bucle.
  8. Repetimos hasta que la condición sea falsa. Entonces, salimos del bucle y continuamos el programa.


El `bucle while` es muy simple, pero requiere no olvidarse accidentalmente de la inicialización y el incremento (además de la condición). Más adelante veremos otro tipo de bucle denominado `bucle for`, que tiene una sintaxis diferente y, habitualmente, se suele utilizar más en el día a día.

>La operación i = i + 1 es lo que se suele llamar un incremento de una variable. Es muy común simplificarla como i++, que hace exactamente lo mismo: aumenta en 1 su valor.

#### 2. Bucle do...while

El bucle `do...while` es similar a while, pero garantiza que el bloque de código se ejecute al menos una vez antes de evaluar la condición.

Sintaxis
```javascript
do {
    // Código a ejecutar en cada iteración
} while (condición);
```
Para entenderlo bien, antes de ver el bucle `do while` vamos a analizar el siguiente ejemplo:

```JS
let i = 5;

while (i < 5) {
  console.log("Hola a todos");
  i = i + 1;
}

console.log("Bucle finalizado");
```
Aquí, aún teniendo un bucle, este ejemplo nunca mostrará el texto ‘Hola a todos', puesto que la condición nunca será verdadera, porque ya ha empezado como falsa (i ya vale 5 desde el inicio). Por lo tanto, nunca se llega a realizar el interior del bucle.

Con el bucle `do while` podemos obligar a que **siempre** se realice el interior del bucle al menos una vez:
```JS
let i = 5;

do {
  console.log("Hola a todos");
  i = i + 1;
} while (i < 5);

console.log("Bucle finalizado");
```
Cabe destacar los siguientes detalles de la variación `do while`:

- En lugar de utilizar un `while` desde el principio junto a la condición, escribimos `do`.
- El `while` con la condición se traslada al final del bucle.
- Lo que ocurre en este caso es que el interior del bucle se realiza siempre, y sólo se analiza la condición al terminar el bucle, por lo que aunque no se cumpla, se va a realizar al menos una vez.
  
> Este ejemplo suele ser interesante cuando queremos establecer un bucle pero queremos que siempre se realice una vez, independientemente de si cumple o no la condición.


#### 3. Bucle for


El `bucle for` se utiliza para ejecutar un bloque de código un número específico de veces. Este bucle se caracteriza en que se va a repetir, revisando la condición en cada iteración, hasta que no se cumpla la condición propuesta. Es adecuado para iterar sobre secuencias numéricas o estructuras de datos con un tamaño conocido.

Se puede interrumpir el bucle utilizando la sentencia `break`. Además, también se puede saltar a la siguiente iteración del bucle mediante la sentencia `continue`.

Sintaxis
```javascript
for (inicialización; condición; expresión final) {
    // Código a ejecutar en cada iteración
}
```

- Inicialización: Se ejecuta una vez al inicio del bucle. Generalmente se usa para declarar e inicializar la variable de control del bucle.
- Condición: Se evalúa antes de cada iteración. Si es _true_, el bucle continúa; si es _false_, el bucle se detiene.
- Expresión final: Se ejecuta después de cada iteración. Generalmente se usa para actualizar la variable de control.

Veamos un ejemplo muy similar al que hemos realizado con el bucle `while` anteriormente:
```javascript
// for (inicialización; condición; incremento)
for (let i = 0; i < 5; i++) {
  console.log("Valor de i:", i);
}
````
Como vemos, la sintaxis de un `bucle for` es mucho más compacta y rápida de escribir que la de un `bucle while`, sin embargo puede parecernos más críptica cuando la vemos por primera vez.

La sintaxis del `bucle for` es mucho más práctica porque te obliga a escribir la inicialización, la condición y el incremento antes del propio bucle, y eso hace que no te olvides de estos tres puntos fundamentales, cosa que suele ocurrir en los `bucles while`, lo que suele desembocar en un bucle infinito. Aunque también puede ocurrir en el `bucle for`, suele ser menos habitual.

Analicemos la sintaxis del bucle:

- Separemos por `;` lo que establecemos dentro de los paréntesis del for.
- Lo primero es la inicialización let i = 0. Esto ocurre sólo una vez antes de empezar el bucle.
- Lo segundo es la condición i < 5. Esto se comprueba al principio de cada iteración.
- Lo tercero es el incremento i++, es decir, i = i + 1. Esto ocurre al final de cada iteración.


#### 4. Bucle for...in
   
El bucle `for...in` se utiliza para iterar sobre las propiedades enumerables de un objeto. Es adecuado para iterar sobre las propiedades de un objeto. No debe usarse para iterar sobre arrays debido a que el orden de las propiedades no está garantizado.

Sintaxis
```javascript
for (variable in objeto) {
    // Código a ejecutar en cada iteración
}
```
En cada iteración, la `variable` se establece en el nombre de una propiedad diferente del objeto.

Por ejemplo:
```javascript
const objeto = {a: 1, b: 2, c: 3};

for (let clave in objeto) {
    console.log(`${clave}: ${objeto[clave]}`); // Output: a: 1, b: 2, c: 3
}
```

#### 5. Bucle for...of

El bucle `for...of` se utiliza para iterar sobre valores iterables como arrays, strings, Maps, Sets, etc.

Sintaxis
```javascript
for (variable of iterable) {
    // Código a ejecutar en cada iteración
}
```
En cada iteración, la `variable` se establece en el siguiente valor del `iterable`.

Por ejemplo:
```javascript
const array = [1, 2, 3, 4, 5];

for (let valor of array) {
    console.log(valor); // Output: 1, 2, 3, 4, 5
}
```

### Interrumpir bucles

Por norma general, un buen hábito de programación cuando creamos bucles es pensar la forma de hacer que esos bucles siempre vayan desde un número inicial a un número final y terminen las repeticiones. De esta forma son predecibles y fáciles de leer. Sin embargo, en algunas ocasiones nos puede interesar hacer interrupciones o saltos de iteraciones para conseguir algo más específico que con un bucle íntegro.

#### Saltar una iteración

Imaginemos un caso donde queremos saltarnos una iteración concreta. Por ejemplo, queremos hacer un bucle que muestre los números del 0 al 10, pero queremos que el número 5 se lo salte y no lo muestre, continuando con el resto.

Para eso podemos hacer uso de `continue`, que es una sentencia que al llegar a ella dentro de un bucle, el programa salta y abandona esa iteración, volviendo al principio del bucle:
```JS
for (let i = 0; i < 11; i++) {
  if (i == 5) {
    continue;
  }

  console.log("Valor de i:", i);
}
```
Así pues, en este caso se van a realizar las iteraciones desde 0 hasta 4, en la iteración del 5 se entrará en el `if` y se evaluará como verdadera, ejecutando el continue y saltando a la siguiente iteración. Por lo tanto continuará desde la iteración 6 hasta la 10.

En resumen, la iteración 5 nunca llegará al `console.log`, por lo que no se mostrará en la pantalla.

#### Cuidado con los bucles infinitos

Se debe tener  mucho cuidado si se usa `continue` y un `bucle while`, puesto que puede crear un bucle infinito:
```JS
let i = 0;


while (i < 11) {


  if (i == 5) {
    continue;       // ❌ CUIDADO, bucle infinito
  }


  console.log("Iteración número ", i);
  i = i + 1;
}


console.log("Bucle finalizado.")
```
En este ejemplo, observamos que el incremento que tenemos en la última línea dentro del bucle `i = i + 1;`, a diferencia del `bucle for`, no ocurre en el `bucle while` dentro del _if_, por lo que en la iteración 5, se entrará en el bucle _if_, el `continue` hará que se salte al principio del bucle pero no se incrementará el contador porque en ningún caso estamos pasando por el incremento. Por esa razón, nos quedaremos en un eterno bucle infinito, salvo que incluyamos un incremento dentro del _if_ y antes del `continue`.

> La diferencia del `continue` en el `bucle while` y en el `bucle for`, es que en el primero, el incremento se hace de forma manual y se tiene que llegar explícitamente a esa parte para incrementar el valor del contador. En el caso del _for_, el incremento va incluido en la parte entre paréntesis, por lo que al hacer el `continue` se incrementa automáticamente.

De la misma forma que tenemos un `continue` que interrumpe la iteración y vuelve al inicio a evaluar la condición, tenemos un `break` que nos permite interrumpir el bucle y abandonarlo. Esto puede ser bastante útil cuando queremos que se abandone el bucle por una condición especial.

Por ejemplo, cambiemos el `continue` de un ejemplo anterior por el `break`:
```JS
for (let i = 0; i < 11; i++) {
  if (i == 5) {
    break;
  }


  console.log("Valor de i:", i);
}
```
En este caso, se van a realizar las iteraciones desde el 0 al 4, y cuando lleguemos a la iteración 5, se entrará en el _if_ y como cumple su condición, se hará un `break` y se abandonará el _for_, continuando el resto del programa.

```JS
let i = 0;


while (i < 11) {
  if (i == 5) {
    break;
  }


  console.log("Iteración número ", i);
  i = i + 1;
}


console.log("Bucle finalizado.")
```
En este otro caso, podemos ver que no hay conflicto con los `bucle while`, ya que el `break` no vuelve a evaluar la condición del bucle, sino que directamente abandona el `bucle while`, por lo que es seguro utilizarlo tanto en _for_ como en _while_.

> No obstante,  estas interrupciones sólo deben usarse en casos muy específicos. Siempre es preferible que el bucle sea predecible y no tenga demasiadas situaciones excepcionales que interrumpan el flujo, ya que a la larga son difíciles de modificar y mantener.

### Bucle forEach

De forma complementaria, podemos mencionar a `forEach`, que es un método que pertenece a los arrays en JavaScript. Permite ejecutar una función proporcionada una vez por cada elemento del array.

Sintaxis

```javascript
array.forEach(function(elemento, índice, array) {
    // Código a ejecutar en cada iteración
});
```
Por ejemplo:

```javascript
const array = [1, 2, 3, 4, 5];

array.forEach(function(elemento) {
  console.log(elemento);
});
```
En este ejemplo, `forEach` itera sobre todos los elementos del array y los imprime en la consola.

> `forEach` es útil para realizar acciones sobre cada elemento del array, pero no se puede detener o romper a mitad de camino (como se puede hacer con break en un `bucle for`). Si se necesita esa funcionalidad, hay que considera usar un `bucle for`.


### Buenas Prácticas Generales

- Evitar Bucles Infinitos: Hay que asegurarse de que la condición del bucle se volverá falsa en algún momento. Esto evitará bucles infinitos que pueden congelar nuestro programa.

- Inicialización y Declaración de Variables: Hay que declarar las variables de control del bucle dentro del bucle `for` para limitar su alcance al bucle. Esto ayuda a evitar errores y hace que el código sea más legible.

- Usar el Bucle Adecuado para la Tarea: Se debe utilizar el tipo de bucle que mejor se adapte a la tarea en cuestión. Por ejemplo, `for` para un número fijo de iteraciones, `while` para una condición dinámica, `for...in` para propiedades de objetos, y `for...of` para valores de iterables.

- Optimización del Código Dentro del Bucle: Se debe evitar realizar operaciones costosas dentro del bucle. En su lugar, se debe realizar las operaciones necesarias antes del bucle y utilizar las variables dentro del bucle.

- Uso de Métodos de Array: En muchos casos, los métodos de array como `forEach`, `map`, `filter`, y `reduce` pueden ser más legibles y concisos que los bucles tradicionales.


## 2.¿Cuáles son las diferencias entre const, let y var?

Al declarar variables en JavaScript, se tienen tres opciones: `var`, `let` y `const`. Aunque las tres palabras clave permiten declarar variables, tienen diferentes alcances y comportamientos que se deben conocer. Las analizaremos a continuación.


### Var

Var es la forma tradicional de declarar variables en JavaScript, antes de la introducción de ES6 (ECMAScript 2015). Sin embargo, hay problemas asociados a las variables declaradas con `var`. Por eso fue necesario que surgieran nuevas formas de declarar variables. En primer lugar, vamos a entender más sobre `var` antes de discutir esos problemas.

Sintaxis
```javascript
var x = 10;
```

Var es la más flexible de las tres palabras clave, ya que permite declarar la misma variable varias veces y reasignarle valores.

Con `var` también se puede crear una variable sin asignarle un valor al momento de crearla.
```javascript
var productos;  // se inicia vacia
```

Y asignar el valor después basado en alguna condición o asignar el valor dependiendo del resultado de una función.

```javascript
var productos;

productos = ['Producto 1', 'Producto 2'];   // la variable productos ya tendrá valores asociados a ella
```
También en `var` es posible asignar el valor a una variable y después reescribirlo:

```javascript
var edad = 18;
edad = 19; // el valor ha sido re-asignado
```
De esta forma, la variable edad fue creada con el valor 18, pero en algún otro lugar del código puede ser reescrita o un valor nuevo asignado.

#### El problema de var (Scope)

Uno de los grandes problemas de las variables con `var` es lo que en JavaScript se conoce como _Scope_, que es básicamente en que parte de nuestro programa una variable y su valor son accesibles por otro código.

Veamos un ejemplo:
```javascript
var nombre = 'Juan';

if(nombre) {
   var nombre = 'Pedro';
   console.log(nombre, ' dentro del IF');
}

console.log(nombre, ' fuera del IF');
```
En ambos casos se imprime el valor de ‘Pedro’, si bien da la impresión de que estamos reescribiendo la variable nombre (o creando una nueva variable), se puede notar que la que está fuera del _if_ (considerado un _Scope Global_) también muestra el valor de la que esta dentro.

En otras palabras, si se declara una variable dentro de un bloque o bucle, sigue estando disponible fuera de ese bloque o bucle, lo que puede dar lugar a resultados inesperados al intentar reutilizar nombres de variables o al trabajar con funciones anidadas.

#### Características

- Alcance de Función: Las variables declaradas con `var` tienen alcance de función o global si no están dentro de una función.

- Hoisting: Las declaraciones de `var` se elevan (hoisted) al comienzo del contexto de ejecución, pero no su inicialización.

- Redefinición y Reasignación: Permite tanto la redefinición como la reasignación de variables.

Por ejemplo:
```javascript
function ejemploVar() {
    console.log(x); // Output: undefined (hoisting)
    var x = 10;
    console.log(x); // Output: 10
}


ejemploVar();


if (true) {
    var y = 20;
}
console.log(y); // Output: 20 (y es accesible fuera del bloque)
```
### Let

Let es una palabra clave relativamente nueva introducida en ES6. Se introdujo para resolver algunos de los problemas asociados con `var`. La principal diferencia entre `let` y `var` es que `let` tiene ámbito de bloque. Esto significa que una variable declarada con `let` sólo está disponible dentro del bloque en el que se declara. Si se declara una variable dentro de un bloque o bucle, no estará disponible fuera de ese bloque o bucle.

Sintaxis
```javascript
let x = 10;
```
Al igual que con `var`, también en `let`, una variable puede ser creada sin tener un valor de inicio:
```javascript
let productos; // se inicia vacia
```
y asignarlo más adelante:
```javascript
let productos;

productos = ['Producto 1', 'Producto 2']; // la variable productos ya tendrá valores asociados a ella
```
Ademas, se puede reasignar un valor a pesar de crear la variable con un valor previo:
```javascript
let edad = 18;
edad = 19; // el valor ha sido reasignado
```

#### Las variables let y el Scope

Utilizando `let` el _Scope_ de las variables está definido por las llaves { } de un _if_ o una función. A continuación, utilizaremos el mismo código anterior pero ahora con `let` dentro del bloque:
```javascript
var nombre = 'Juan';


if(nombre) {
   let nombre = 'Pedro';
   console.log(nombre, ' dentro del IF');
}

console.log(nombre, ' fuera del IF');
```
Ahora, es importante notar que el resultado es: _Pedro dentro del IF_ y _Juan fuera del IF_, por lo tanto,  se puede ver que,  a diferencia de `var`, cuando se utiliza `let` el valor no se reescribe y se preserva el valor del bloque de código (o función), lo cual es mucho mejor resultado y lo esperado.

Si en ambos casos utilizamos `let nombre`, nos dará un error, ya que estaremos creando 2 variables con el mismo nombre – que también puede llegar a ser confuso y se puede considerar una contradicción – pero es normal tener un error si se crea una variable global con un nombre y otra dentro de un bloque con el mismo nombre.

#### Características

- Alcance de Bloque: Las variables declaradas con `let` tienen alcance de bloque (dentro de {}).

- Hoisting: Las declaraciones de `let` se elevan al comienzo del bloque, pero no pueden ser utilizadas hasta que se ejecuta la declaración (_Temporal Dead Zone_).

- Reasignación pero no Redefinición: Permite la reasignación de variables pero no su redefinición dentro del mismo ámbito.

Por ejemplo:
```javascript
function ejemploLet() {
    // console.log(x); // Error: Cannot access 'x' before initialization
    let x = 10;
    console.log(x); // Output: 10
}


ejemploLet();


if (true) {
    let y = 20;
    console.log(y); // Output: 20
}
// console.log(y); // Error: y is not defined (alcance de bloque)
```

### Const

Const es otra palabra clave introducida en ES6, y se utiliza para declarar constantes. Una constante es un valor que no puede ser reasignado una vez que ha sido declarado. Esto puede ser útil cuando se trabaja con valores que nunca deben cambiar, como las constantes matemáticas o las opciones de configuración.

Sintaxis
```javascript
const x = 10;
```

Hay diferencias muy claras con `let`:

- Una variable con `const` debe tener un valor al ser creada:
```js
const nombre = 'Juan'; // Es necesario agregar un valor
```

- Si se crea una variable con `const` sin valor asignado, tendremos un error:
```js
const productos;
```
- No se pueden re-asignar los valores:
```js
const edad = 18;
edad = 19;
```
Si ejecutamos el código anterior en la consola del navegador, notaremos que nos da un error: _Uncaught TypeError: Assignment to constant variable_, esto es debido a que una variable con `const` no se puede reasignar.

#### Características

- Alcance de Bloque: Las variables declaradas con `const` tienen alcance de bloque y su valor estará únicamente disponible dentro de un bloque de código (if o función).

- Hoisting: Las declaraciones de `const` se elevan al comienzo del bloque, pero no pueden ser utilizadas hasta que se ejecuta la declaración (_Temporal Dead Zone_).

- No Reasignable: No permite la reasignación del valor de la variable después de su declaración. Sin embargo, los objetos y arrays declarados con `const` pueden ser modificados.

Por ejemplo:
```javascript
function ejemploConst() {
    const x = 10;
    console.log(x); // Output: 10
    // x = 20; // Error: Assignment to constant variable.
}

ejemploConst();


if (true) {
    const y = 20;
    console.log(y); // Output: 20
}
// console.log(y); // Error: y is not defined (alcance de bloque)
```

Ahora veremos casos de Objetos y Arrays con `const`:

```javascript
const obj = {a: 1, b: 2};
obj.a = 3; // Permitido
console.log(obj); // Output: {a: 3, b: 2}


// obj = {c: 4}; // Error: Assignment to constant variable.


const arr = [1, 2, 3];
arr.push(4); // Permitido
console.log(arr); // Output: [1, 2, 3, 4]


// arr = [5, 6, 7]; // Error: Assignment to constant variable.
```

Por último, a modo de resumen, podemos apreciar la siguiente tabla de comparación de `var`, `let` y `const`:

| Característica  | var | let | const |
| ------------- | ------- | ------ | ------ |
| Alcance  | Función o global | Bloque | Bloque |
| Hoisting  | Sí, con inicialización _undefined_ | Sí, pero en Temporal Dead Zone | Sí, pero en Temporal Dead Zone |
| Redefinición  | Sí | No | No |
| Reasignación  | Sí | Sí | No |


>_Temporal Dead Zone_ es el periodo en el cual una variable declarada con `let` o `const` existe, pero no se puede acceder a ella. Este periodo va desde el comienzo del bloque de código en el que la variable está declarada hasta el punto en el código donde realmente se declara la variable.

### Buenas Prácticas

- Usar `let` y `const` en lugar de `var`: `let` y `const` son más predecibles y evitan errores relacionados con el alcance y el hoisting.

- Preferir `const` para valores inmutables: Si no se necesita reasignar una variable, es mejor utilizar `const` para indicar claramente que la variable no debe cambiar.

- Minimizar el Alcance de las Variables: Hay que declarar variables lo más cerca posible de su primer uso para mejorar la legibilidad y mantener el código más limpio.

- Usar nombres significativos: Hay que asegurarse de que los nombres de las variables sean descriptivos y reflejen su propósito.

- Evitar Redefinir Variables: Con `let` y `const` se evitará la redefinición accidental de variables y, si el codigo del programa es extenso, puede llevar a errores difíciles de detectar.

Ejemplo de Buenas Prácticas:

```javascript
// Usar const para variables inmutables
const PI = 3.14159;


// Usar let para variables que cambian
let radius = 5;
let area = PI * radius * radius;
console.log(`Area: ${area}`); // Output: Area: 78.53975


// Mantener el alcance limitado
for (let i = 0; i < 5; i++) {
    console.log(i); // Output: 0, 1, 2, 3, 4
}
// console.log(i); // Error: i is not defined
```

## 3.¿Qué es una función de flecha?

Las funciones de flecha son una forma abreviada de escribir funciones en JavaScript. Se utilizan para funciones anónimas y son especialmente útiles en callbacks y métodos de array. Tienen una sintaxis más concisa y no tienen su propio contexto `this`, `arguments`, `super`, o `new.target`.

Sintaxis
```javascript
(param1, param2, ..., paramN) => {
    // Cuerpo de la función
}
```
- Parámetros: Pueden ser uno o varios, y se enumeran entre paréntesis. Si hay un solo parámetro, los paréntesis son opcionales.

- Cuerpo de la función: Si el cuerpo de la función solo contiene una expresión, las llaves {} y la palabra clave `return` son opcionales. La expresión será evaluada y retornada implícitamente.
  
A continuación, veremos algunos ejemplos de comparaciones y usos de la misma.

### Función Tradicional vs. Función de Flecha

- Función Tradicional
```javascript
function suma(a, b) {
    return a + b;
}
console.log(suma(5, 3)); // Output: 8
```
- Función de Flecha
```javascript
const suma = (a, b) => a + b;
console.log(suma(5, 3)); // Output: 8
```
- Sin Paréntesis para un Solo Parámetro
```javascript
const cuadrado = x => x * x;
console.log(cuadrado(4)); // Output: 16
```

- Cuerpo de Función con Múltiples Líneas
```javascript
const sumaYMultiplica = (a, b) => {
    const suma = a + b;
    return suma * 2;
};
console.log(sumaYMultiplica(2, 3)); // Output: 10
```
### Ventajas de las Funciones de Flecha

Existen varias ventajas al utilizar funciones flecha en JavaScript, las cuales se detallan en la siguiente ilustración:

![Ventajas arrow functions](https://static.javatpoint.com/tutorial/es6/images/es6-arrow-function.png)


#### 1. Reducción del Tamaño del Código

Las funciones flecha permiten reducir el tamaño del código. La sintaxis compacta de estas funciones facilita escribir menos código en comparación con las funciones tradicionales.

#### 2. Declaración de Retorno y Llaves Funcionales Opcionales

En ES6, la declaración de retorno (_return_) y las llaves funcionales son opcionales para funciones de una sola línea. En ES5, era necesario definir la declaración de retorno dentro de las funciones, pero en ES6 no es necesario hacerlo para funciones de una sola línea. Las llaves también pueden omitirse en estos casos.

Ejemplo en ES5:

```javascript
function mostrar(valor) {
  return valor / 2;
}
```
Ejemplo en ES6:

```javascript
const mostrar = valor => valor / 2;
console.log(mostrar(100)); // Salida: 50
```
>Nota: Si no se utilizan llaves en una declaración de una sola línea, no es necesario usar return. Sin embargo, si se utilizan llaves, la palabra clave return debe estar presente. Por ejemplo así:

- Sin la palabra clave return:

```javascript
const mostrar = valor => {
  valor / 2;
};
console.log(mostrar(50)); // Salida: undefined
```
- Con la palabra clave return:

```javascript
const mostrar = valor => {
  return valor / 2;
};
console.log(mostrar(50)); // Salida: 25
```
#### 3. Vinculación Léxica del Contexto

Las funciones flecha vinculan el contexto léxicamente. Esto significa que la referencia a `this` dentro de una función flecha es la misma que fuera de ella. En funciones tradicionales, la palabra clave `this` se refiere al objeto que llamó a la función, que podría ser `window`, un botón, un documento, etc. Con las funciones flecha, `this` siempre se refiere al contexto en el que se definió la función.

Ejemplo en ES5:

```javascript
this.num.forEach(function(num) {
  if (num < 30) {
    this.child.push(num);
  }
}.bind(this));
```
Ejemplo en ES6:

```javascript
this.num.forEach(num => {
  if (num < 30) {
    this.child.push(num);
  }
});
```
Al usar funciones flecha, no es necesario vincular explícitamente `this` con `bind`, ya que las funciones flecha heredan automáticamente el valor de `this` del contexto en el que fueron definidas.


### Características de las Funciones de Flecha

#### Valor de `this`

Como mencionamos anteriormente, la mayor diferencia entre una función flecha y una función regular es que el valor de `this` dentro de una función flecha siempre es igual al `this` de la función externa.

En otras palabras, la función flecha no define su propio contexto de ejecución.

En el siguiente ejemplo, se define una función flecha dentro de un método:

```javascript
const objeto = {
  items: [1, 2],
  metodo() {
    this === objeto; // true
    this.items.forEach(() => {
      this === objeto; // true
    });
  }
};

objeto.metodo();
```
`objeto.metodo()` es una invocación de método. El valor de `this` dentro de la función flecha es igual al this de la función externa, es decir, `objeto`.

En comparación, una función regular tendría un this diferente:

```javascript
const objeto = {
  items: [1, 2],
  metodo() {
    this === objeto; // true
    this.items.forEach(function() {
      this === objeto; // false
      this === window; // true
    });
  }
};

objeto.metodo();
```

#### Objeto arguments

Las funciones flecha no tienen su propio objeto `arguments`, por lo que resuelven `arguments` léxicamente, igual que `this`. Por ejemplo:

```javascript
function regular() {
  const flecha = () => {
    arguments; // ['A', 'B']
  };
  flecha('C');
}

regular('A', 'B');
```
El objeto `arguments` dentro de la función flecha es igual a los argumentos de la invocación de la función regular(): 'A', 'B'.

Para acceder a los argumentos de una función flecha, se debe usar el parámetro rest `...args`:

```javascript
function regular() {
  const flecha = (...args) => {
    args; // ['C']
  };
  flecha('C');
}

regular('A', 'B');
```

#### Acortando la Sintaxis

Las funciones flecha permiten omitir paréntesis y llaves en ciertos casos, simplificando aún más el código.

- Omisión de Paréntesis

Si la función flecha tiene un parámetro, los paréntesis alrededor de este parámetro pueden omitirse:

```javascript
const saludar = quien => {
  return `¡Hola, ${quien}!`;
};
saludar('Eric Cartman'); // '¡Hola, Eric Cartman!'
```
Pero hay que tener en cuenta que los paréntesis no siempre se pueden omitir. Si la función flecha acepta un parámetro rest, desestructura el parámetro o no tiene parámetros, entonces se debe mantener los paréntesis:

```javascript
const saludarObjeto = ({ nombre }) => {
  return `¡Hola, ${nombre}!`;
}

const saludarPersonas = (...args) => {
  return `¡Hola, ${args.join(' y ')}!`;
}

const decirHola = () => {
  return '¡Hola!';
}

saludarObjeto({ nombre: 'Eric' }); // => '¡Hola, Eric!'
saludarPersonas('Eric', 'Stan');   // => '¡Hola, Eric y Stan!'
decirHola();                      // => '¡Hola!'
```
- Omisión de Llaves

Si el cuerpo de la función flecha contiene una sola declaración, se puede omitir las llaves y la palabra clave `return`, entonces la expresión se devolverá implícitamente:

```javascript
(param1, param2, ..., paramN) => { return declaración; }
// puede simplificarse a:
(param1, param2, ..., paramN) => declaración
```
Lo podemos aplicar de la siguiente manera:

```javascript
const saludar = quien => `¡Hola, ${quien}!`;

saludar('Eric Cartman'); // => '¡Hola, Eric Cartman!'
```
- Caso de Literal de Objeto

Omitir las llaves funciona perfectamente la mayoría de las veces, pero con una excepción. Al devolver un literal de objeto, se debe envolver el literal en paréntesis:

```javascript
const saludarObjeto = quien => ({ mensaje: `¡Hola, ${quien}!` });

saludarObjeto('Eric Cartman'); // => { mensaje: `¡Hola, Eric Cartman!` }
```
De lo contrario, JavaScript confunde las llaves del cuerpo de la función con las del literal de objeto y devuelve _undefined_:

```javascript
const saludarObjeto = quien => { mensaje: `¡Hola, ${quien}!` };

saludarObjeto('Eric Cartman'); // => undefined
```
### Lo Que Se Puede y No Se Puede con Funciones Flecha

#### Funciones Asíncronas

Se puede hacer una función flecha asíncrona utilizando la sintaxis `async/await`:

```javascript
const fetchPeliculas = async () => { 
  const respuesta = await fetch('/api/peliculas');
  const peliculas = await respuesta.json();
  return peliculas;
};

fetchPeliculas().then(peliculas => {
  // Películas obtenidas
});
```
#### Métodos y Constructores

Las funciones flecha no son adecuadas para ser métodos ni constructores, ya que no tienen su propio `this`.

Por ejemplo:

```javascript
const coleccion = {
  items: [1, 2, 3],
  estaVacio: () => {
    this === coleccion; // => false
    this === window;     // => true
    return this.items.length === 0;
  }
};

coleccion.estaVacio(); // lanza "TypeError: this.items is undefined"
```
Al realizar una invocación de método _coleccion.estaVacio()_, JavaScript lanza un "TypeError: this.items is undefined", ya que `this` dentro de la función flecha es igual al objeto global, particularmente window, cuando se ejecuta en un navegador.

Así mismo, la función flecha no puede ser utilizada como un constructor:

```javascript
const Usuario = (nombre) => {
  this.nombre = nombre;
};

const usuario = new Usuario('Eric Cartman'); // TypeError: User is not a constructor
```

#### Funciones Generadoras

Las funciones flecha no pueden ser utilizadas como funciones generadoras:

```javascript
const obtenerNumerosFlecha = *() => {
  yield 1;
  yield 2;
};
// SyntaxError: Unexpected token '*'
```
Al usar un asterisco * para marcar una función flecha como generadora, JavaScript lanza un error de sintaxis.


### Buenas Prácticas y Recomendaciones

- Usar Funciones de Flecha para Callbacks: Simplifican la sintaxis y evitan problemas con el contexto `this`.
```javascript
const numeros = [1, 2, 3, 4];
const dobles = numeros.map(n => n * 2);
console.log(dobles); // Output: [2, 4, 6, 8]
```
- Mantener las Funciones de Flecha Cortas: Son ideales para funciones cortas y simples. Si la lógica es compleja, hay que considerar usar una función tradicional para mejorar la legibilidad.
```javascript
// Función de flecha simple
const esPar = num => num % 2 === 0;
```

- No usar Funciones de Flecha como Métodos de Objeto: Debido a su manejo de `this`, no son adecuadas como métodos dentro de objetos.
```javascript
const objeto = {
    valor: 10,
    incrementar: () => {
        this.valor++; // Error: `this` no es el objeto
    }
};
```
- Evitar Usar Funciones de Flecha como Constructores: No funcionan con la palabra clave `new`.
```javascript
const Persona = (nombre) => {
    this.nombre = nombre;
};
// const p = new Persona('Alice'); // Error: Persona no es un constructor
```

Finalmente, teniendo en cuenta las premisas anteriores, veamos un ejemplo que combina diferentes aspectos de secciones anteriores junto a las buenas prácticas:
```javascript
// Uso de funciones de flecha para callbacks y métodos de array
const numeros = [1, 2, 3, 4, 5];


const dobles = numeros.map(n => n * 2);
console.log(dobles); // Output: [2, 4, 6, 8, 10]


const impares = numeros.filter(n => n % 2 !== 0);
console.log(impares); // Output: [1, 3, 5]


// Función de flecha con parámetros rest y cuerpo de función con múltiples líneas
const sumarTodo = (...args) => {
    let suma = 0;
    for (const num of args) {
        suma += num;
    }
    return suma;
};


console.log(sumarTodo(1, 2, 3, 4)); // Output: 10


// Uso de función de flecha con this léxico
function Contador() {
    this.contador = 0;
    setInterval(() => {
        this.contador++;
        console.log(this.contador);
    }, 1000);
}


const contador = new Contador(); // Cada segundo, la consola muestra un incremento en el contador.
```

## 4.¿Qué es la deconstrucción de variables?

La deconstrucción o desestructuración (_destructuring_) es una nueva característica de ES6 para Javascript que nos da la posibilidad de poder tomar los datos de objetos o arrays directamente y de manera múltiple, para extraerlos a variables o constantes. La desestructuración nos permite escribir código de una manera más concisa. Esta característica simplifica el código y mejora su legibilidad al reducir la necesidad de acceder a las propiedades de los objetos o los elementos de los arrays de manera explícita.


Para entender su utilidad, imaginemos que queremos extraer datos de un array. Anteriormente, esto se haría así:
```js
let introduccion = ["Hola", "Yo" , "soy", "Sarah"];
let saludo = introduccion[0];
let nombre = introduccion[3];

console.log(saludo); // "Hola"
console.log(nombre); // "Sarah"
```
Podemos ver que cuando queremos extraer datos de un array, tenemos que hacer lo mismo una y otra vez.
Para simplificar se podría utilizar la desestructuración de ES6, facilitando así la extracción de estos datos. Esto se puede hacer en el lado izquierdo de una asignación para asignar valores a múltiples variables en una sola declaración.

Sintaxis

Para arrays:
```javascript
const [a, b] = [1, 2];
```
Para objetos:
```javascript
const { x, y } = { x: 1, y: 2 };
```

### Array Destructuring (Deconstrucción de Arrays)

Si queremos extraer datos de un array, es bastante sencillo usando la sintaxis de desestructuración.
Tomando como referencia el primer ejemplo. En lugar de pasar por ese proceso repetitivo, haríamos esto:
```js
let introduccion = ["Hola", "Yo" , "soy", "Sarah"];;
let [saludo, pronombre] = introduccion;


console.log(saludo); // "Hola"
console.log(pronombre); // "Yo"
```
También podemos hacer lo siguiente, y conseguir el mismo resultado:
```js
let [saludo, pronombre] = ["Hola", "Yo" , "soy", "Sarah"];


console.log(saludo); // "Hola"
console.log(pronombre); // "Yo"
```
### Declarando Variables antes de la Asignación

Las variables se pueden declarar antes de ser asignadas de esta manera:
```js
let saludo, pronombre;
[saludo, pronombre] = ["Hola", "Yo" , "soy", "Sarah"];

console.log(saludo); // "Hola"
console.log(pronombre); // "Yo"
```
Podemos observar que las variables se establecen de izquierda a derecha. Así que la primera variable obtiene el primer elemento del array, la segunda variable obtiene el segundo elemento, y así sucesivamente.

### Omitiendo elementos en un Array

Si queremos obtener el primer y último elemento de nuestro array en lugar del primero y el segundo, y queremos asignar sólo dos variables, se puede hacer de la siguiente manera:
```js
let [saludo,,,nombre] = ["Hola", "Yo" , "soy", "Sarah"];


console.log(saludo); // "Hola"
console.log(nombre); // "Sarah"
```
En lugar de tener solo una coma, tenemos tres. El separador de coma se utiliza para omitir valores en un array. 
 
Si quisiéramos saltar el primer y tercer elemento de la lista, lo haríamos así:
```js
let [,pronombre,,nombre] = ["Hola", "Yo" , "soy", "Sarah"];


console.log(pronombre); // "Yo"
console.log(nombre); // "Sarah"
```
Entonces, si queremos omitir todos los elementos, simplemente hacemos esto:
```js
let [,,,,] = ["Hola", "Yo" , "soy", "Sarah"];
```
### Asignando el resto de un array

Si queremos asignar parte del array a variables y el resto de elementos de dicho array a otra variable en particular, podemos hacerlo así:
```js
let [saludo, ...introduccion] = ["Hola", "Yo" , "soy", "Sarah"];


console.log(saludo); // "Hola"
console.log(introduccion); // ["Yo", "soy", "Sarah"]
```
Utilizando este patrón, se puede desempacar y asignar la parte restante de un array a una variable.

### Desestructuración con Funciones

También podemos extraer datos de un array devuelto por una función. Digamos que tenemos una función que devuelve un array como el del siguiente ejemplo:
```js
function obtenerArray() {
    return ["Hola", "Yo" , "soy", "Sarah"];
} 


let [saludo, pronombre] = obtenerArray();


console.log(saludo); // "Hola"
console.log(pronombre); // "Yo"
```

### Usando Valores Predeterminados

Los valores predeterminados se pueden asignar a las variables en caso de que el valor extraído del array sea _undefined_:
```js
let [saludo = "hey", nombre = "Sarah"] = ["Hola"];


console.log(saludo); // "Hola"
console.log(nombre); // "Sarah"
```
Por lo tanto, `nombre` se vuelve "Sarah" porque no está definido en el array.

### Intercambiando Valores mediante Desestructuración

Podemos usar la desestructuración para intercambiar los valores de las variables:
```js
let a = 3;
let b = 6;


[a, b] = [b, a];


console.log(a); // 6
console.log(b); // 3
```
Ahora, veamos un ejemplo en el caso de una deconstrucción anidada:
```js
const numeros = [1, [2, 3]];
const [a, [b, c]] = numeros;
console.log(a); // Output: 1
console.log(b); // Output: 2
console.log(c); // Output: 3
```

### Object Destructuring (Deconstrucción de Objetos)

La deconstrucción de objetos permite extraer propiedades de un objeto y asignarlas a variables en una sola expresión. 

Primero, veamos por qué esta es necesaria. Digamos que queremos extraer datos de un objeto y asignarlos a nuevas variables. Antes de ES6, ¿cómo se haría esto?:
```js
let persona = {
    nombre: "Sarah", 
    pais: "Nigeria", 
    trabajo: "Desarrollador"
};


let nombre = persona.nombre;
let pais = persona.pais;
let trabajo = persona.trabajo;


console.log(nombre); // "Sarah"
console.log(pais); // "Nigeria"
console.log(trabajo); // "Desarrollador"
```
Como se ve, tenemos que hacer lo mismo repetidamente. Por suerte, la desestructuración de ES6 provee una solución. Repitamos el ejemplo anterior, pero en lugar de asignar valores uno por uno, podemos usar el objeto de la izquierda para extraer los datos:
```js
let persona = {
    nombre: "Sarah", 
    pais: "Nigeria", 
    trabajo: "Desarrollador"
};

let {nombre, pais, trabajo} = persona;


console.log(nombre); // "Sarah"
console.log(pais); // "Nigeria"
console.log(trabajo); // "Desarrollador"
```
Obtenemos los mismos resultados. También es válido asignar variables a un objeto que no ha sido declarado:
```js
let {nombre, pais, trabajo} = {
    nombre: "Sarah", 
    pais: "Nigeria", 
    trabajo: "Desarrollador"
};


console.log(nombre); // "Sarah"
console.log(pais); // "Nigeria"
console.log(trabajo); // "Desarrollador"
```
### Declarando Variables antes de ser asignadas

Las variables en los objetos se pueden declarar antes de asignarlas con desestructuración. Hay que tener en cuenta de que los paréntesis ( ) alrededor de la asignación es una sintaxis requerida cuando se usa la desestructuración literal de un objeto sin una declaración.  Esto se debe a que {} en el lado izquierdo se considera un bloque y no un objeto literal. Por tanto, sería así:
```js
let persona = {
    nombre: "Sarah", 
    pais: "Nigeria", 
    trabajo: "Desarrollador"
}; 


let nombre, pais, trabajo;


({nombre, pais, trabajo} = persona);


console.log(nombre); // "Sarah"
console.log(trabajo); // "Desarrollador"
```
También es importante tener en cuenta que al usar esta sintaxis, los paréntesis () deben ir precedido de un punto y coma. De lo contrario, podría usarse para ejecutar una función de la línea anterior.

Se puede observar como las variables del objeto en el lado izquierdo deben tener el mismo nombre que una clave de propiedad en el objeto `persona`. Si los nombres son diferentes, obtendremos _undefined_:
```js
let persona = {
    nombre: "Sarah", 
    pais: "Nigeria", 
    trabajo: "Desarrollador"
};


let {nombre, amigos, trabajo} = persona;


console.log(nombre); // "Sarah"
console.log(amigos); // undefined
```

### Usando un nuevo Nombre de Variable

Si queremos asignar valores de un objeto a una nueva variable en lugar de usar el nombre de la propiedad, podemos hacer esto:
```js
let persona = {
    nombre: "Sarah", 
    pais: "Nigeria", 
    trabajo: "Desarrollador"
};


let {nombre: foo, trabajo: bar} = persona;


console.log(foo); // "Sarah"
console.log(bar); // "Desarrollador"
```
Entonces, los valores extraídos son pasados a las nuevas variables `foo` y ` bar`.

### Usando Valores Predeterminados

Los valores predeterminados también se pueden usar en la desestructuración de objetos, en el caso de que una variable del objeto que se quiere extraer datos esté _undefined_:
```js
let persona = {
    nombre: "Sarah", 
    pais: "Nigeria", 
    trabajo: "Desarrollador"
};


let { nombre = "miNombre", amiga = "Annie" } = persona;


console.log(nombre); // "Sarah"
console.log(amiga);  // "Annie"
```
Entonces, si el valor no es indefinido (undefined), la variable almacena el valor extraído del objeto como en el caso de `nombre`. De lo contrario, usará el valor predeterminado como lo hizo con `amiga`.

También podemos establecer valores predeterminados cuando asignamos valores a una nueva variable:
```js
let persona = {
    nombre: "Sarah", 
    pais: "Nigeria", 
    trabajo: "Desarrollador"
};


let {name: foo = "miNombre", amiga: bar = "Annie"} = persona;


console.log(foo); // "Sarah"
console.log(bar); // "Annie"
```
Aquí, `nombre` se extrajo de `persona` y se asignó a una variable diferente, `amiga`, por otro lado, estaba _undefined_ en `persona`, por lo que a la nueva variable `bar`  se le asignó el valor predeterminado.

### Nombre de Propiedad Calculado

El nombre de propiedad calculado es otra funcionalidad de objetos literales que también funciona al desestructurar. Podemos especificar el nombre de una propiedad a través de una expresión si la ponemos entre corchetes:
```js
let prop = "nombre";


let {[prop] : foo} = {
    nombre: "Sarah", 
    pais: "Nigeria", 
    trabajo: "Desarrollador"
};


console.log(foo); // "Sarah"
```
### Combinando Arrays con Objetos

Los arrays también se pueden usar con objetos en la desestructuración de objetos:
```js
let persona = {
    nombre: "Sarah", 
    pais: "Nigeria", 
    amigas: ["Annie", "Becky"],
};


let {nombre: foo, amigas: bar} = persona;


console.log(foo); // "Sarah"
console.log(bar); // ["Annie", "Becky"]
```
### Anidamiento en la Desestructuración de Objetos

Los objetos también se pueden anidar al desestructurar:
```js
let persona = {
    nombre: "Sarah",
    lugar: {
        pais: "Nigeria", 
        ciudad: "Lagos" 
    }, 
    amigas : ["Annie", "Becky"]
};


let {
  nombre: foo,
  lugar: { pais: bar, ciudad: x },
} = persona;


console.log(foo); // "Sarah"
console.log(bar); // "Nigeria"
console.log(x);   // "Lagos"
```
### Resto (...rest) en la Desestructuración de Objetos

La sintaxis de resto también se puede utilizar para recopilar claves de propiedad que aún no han sido asignadas durante la desestructuración. Dichas claves y sus valores se copian en un nuevo objeto:
```js 
let persona = {
  nombre: "Sarah",
  pais: "Nigeria",
  trabajo: "Desarrollador",
  amigas: ["Annie", "Becky"],
};


let { nombre, amigas, ...otras } = persona;


console.log(nombre); // "Sarah"
console.log(amigas); // ["Annie", "Becky"]
console.log(otras); // {pais: "Nigeria", trabajo: "Desarrollador"}
```
Aquí, las propiedades restantes cuyas claves no formaban parte de los nombres de variable enumerados se asignaron a la variable `otras`. La sintaxis de resto (rest) en el ejemplo es _...otras_, el cual se puede cambiar por cualquier otro nombre.

### Desestructuración de Objetos y Funciones

La desestructuración de objetos se puede utilizar para asignar parámetros a funciones:
```js
function persona({ nombre: x, trabajo: y } = {}) {
  console.log(x);
}

persona({ nombre: "Michelle" }); // "Michelle"
persona(); // undefined
```
Como se puede observar, las `{}` en el lado derecho de los parámetros del objeto nos permite llamar a la función sin pasar ningún argumento. Por eso recibimos _undefined_. Si lo eliminamos, obtendremos un mensaje de error.

También podemos asignar valores predeterminados a los parámetros:
```js
function persona({ nombre: x = "Sarah", trabajo: y = "Desarrollador" } = {}) {
  console.log(x);
}

persona({ nombre: "Michelle" }); // "Michelle"
persona(); // "Sarah"
```
### Buenas Prácticas y Recomendaciones

- Usar Deconstrucción para Mejorar la Legibilidad: Al desestructurar, se mejora la legibilidad del código, haciendo más claro qué valores se están extrayendo de los objetos o arrays.
```javascript
// Menos legible
const usuario = { nombre: 'Alice', edad: 25 };
const nombre = usuario.nombre;
const edad = usuario.edad;

// Más legible
const { nombre, edad } = usuario;
```
- Combinar con Valores Predeterminados: Se debe utilizar valores predeterminados para evitar _undefined_ en caso de que una propiedad no exista.
```javascript
const usuario = { nombre: 'Alice' };
const { nombre, edad = 30 } = usuario;
console.log(edad); // Output: 30
```
- Evitar la Desestructuración Demasiado Compleja: En lo posible, hay que mantener la desestructuración simple. La desestructuración excesivamente anidada puede ser difícil de leer y mantener.
```javascript
const usuario = {
    nombre: 'Alice',
    direccion: {
        calle: 'Calle 123',
        ciudad: 'Wonderland'
    }
};
const { direccion: { calle } } = usuario;
console.log(calle); // Output: Calle 123
```
- Usar la Desestructuración en Parámetros de Funciones: Se debe facilitar el acceso a las propiedades de los objetos pasados como argumentos a las funciones.
```javascript
// Sin desestructuración
function mostrarUsuario(usuario) {
    console.log(`Nombre: ${usuario.nombre}, Edad: ${usuario.edad}`);
}


// Con desestructuración
function mostrarUsuario({ nombre, edad }) {
    console.log(`Nombre: ${nombre}, Edad: ${edad}`);
}


const usuario = { nombre: 'Alice', edad: 25 };
mostrarUsuario(usuario); // Output: Nombre: Alice, Edad: 25
```

## 5.¿Qué hace el operador de extensión en JS?


El operador de extensión (_spread operator_) en JavaScript es una sintaxis introducida en ES6 que se denota con tres puntos `...` y se utiliza para expandir elementos de un iterable (como un array o un objeto) en lugares donde se esperan múltiples elementos (por ejemplo, en argumentos de funciones o en listas).

El operador spread es una potente herramienta que proporciona una forma concisa y flexible de trabajar con datos en JavaScript.

Puede utilizarse para concatenar arrays, crear copias superficiales de arrays, convertir cadenas en arrays de caracteres, fusionar o clonar objetos y pasar dinámicamente valores a funciones o constructores, entre otros casos de uso.

El operador spread simplifica las operaciones complejas y permite un código más expresivo y eficiente.

Sintaxis básica 
```javascript
...iterable
```
Veamos algunos ejemplos de uso del operador spread con arrays, cadenas y objetos para ilustrar su sintaxis y uso.

### Convertir una Cadena en Array 
```js
const miNombre = "Oliver";


console.log([...miNombre]);

// La invocación anterior devolverá:
[ "O", "l", "i","v","e","r" ]
```
En el fragmento anterior, hemos utilizado la sintaxis de propagación (...) dentro de un array `([...])` para expandir el valor de la cadena de `miNombre` en elementos individuales.

### Copiar Arrays

El operador de extensión se puede usar para crear una copia superficial de un array.
```javascript


let arrayOriginal = [1, 2, 3];
let copiaArray = [...arrayOriginal];

console.log(copiaArray); // Output: [1, 2, 3]
```
Aquí, `copiaArray` es una nueva instancia que contiene los mismos elementos que `arrayOriginal`. Es una copia superficial, por lo que si los elementos son objetos, solo se copian las referencias a esos objetos.

### Concatenar Arrays

Se pueden concatenar múltiples arrays usando el operador de extensión.
```javascript
let array1 = [1, 2, 3];
let array2 = [4, 5, 6];
let arrayConcatenado = [...array1, ...array2];

console.log(arrayConcatenado); // Output: [1, 2, 3, 4, 5, 6]
```
Aquí, los elementos de `array1` y `array2` se expanden dentro de `arrayConcatenado`, resultando en un array combinado.

### Pasar Argumentos a Funciones

El operador de extensión permite pasar elementos de un array como argumentos separados a una función. Por ejemplo:
```js
const numeros = [1, 3, 5, 7];


function añadirNumeros(a, b, c, d) {
  return a + b + c + d;
}

console.log(añadirNumeros(...numeros));
// La invocación anterior devolverá: 16
```
En el fragmento anterior, hemos utilizado la sintaxis spread para repartir el contenido del array de `numeros` entre los parámetros de `añadirNumeros()`.

Supongamos que el array de `numeros` tiene más de cuatro elementos. En tal caso, sólo se utilizará los cuatro primeros elementos como argumento de `añadirNumeros()` y se ignorará el resto. He aquí un ejemplo:
```js
const numeros = [1, 3, 5, 7, 10, 200, 90, 59];


function añadirNumeros(a, b, c, d) {
  return a + b + c + d;
}

console.log(añadirNumeros(...numeros));
// La invocación anterior devolverá: 16
```
Por otro lado, en otro caso de uso de funciones, a las que se envían parámetros indefinidos, podemos hacerlo usando la librería **Math** y el operador spread. Por ejemplo, imaginemos que tenemos un array de números, pero del cual no conocemos la cantidad de elementos o longitud, y queremos obtener el mínimo, tal vez lo primero que podemos pensar es aplicar la función apply:
```js
var numeros = [14, 6, 10, 89, 45, 24, 87];


console.log(Math.min.apply(Math, numeros)) // Resultado: 6
````
Pero la tarea se hace más fácil con el operador spread de la siguiente forma:
```js
var numeros = [14, 6, 10, 89, 45, 24, 87];


console.log(Math.min(...numeros)) // Resultado: 6
```
### Copiar Objetos

El operador de extensión se puede usar para copiar propiedades de un objeto a otro.
```javascript
let objetoOriginal = { a: 1, b: 2 };
let copiaObjeto = { ...objetoOriginal };


console.log(copiaObjeto); // Output: { a: 1, b: 2 }
```
Aquí,  `copiaObjeto` es una nueva instancia que contiene las mismas propiedades que `objetoOriginal`.

### Fusionar y Clonar Objetos

Se puede utilizar el operador spread para propagar las propiedades de un objeto en otro objeto. Esto es útil para fusionar o clonar objetos, crear un nuevo objeto con algunas propiedades anuladas o extraer propiedades específicas de un objeto.

Por ejemplo:
```js
const obj1 = { a: 1, b: 2 };
const obj2 = { b: 3, c: 4 };


// Merge objects using spread operator
const mergedObj = { ...obj1, ...obj2 };
console.log(mergedObj); // Output: { a: 1, b: 3, c: 4 }


// Clone an object using spread operator
const clonedObj = { ...obj1 };
console.log(clonedObj); // Output: { a: 1, b: 2 }
```
Cuando se usa el operador spread para combinar dos objetos, se crea un nuevo objeto que contiene todas las propiedades de ambos objetos originales. Si hay propiedades con la misma clave en ambos objetos, la propiedad del segundo objeto sobrescribe la del primero. En el ejemplo anterior, la propiedad “b” toma el valor de 3 del segundo objeto.

Por otro lado, si se desea crear una copia independiente de un objeto sin modificar el original, como en el ejemplo, se puede usar dicho operador para clonarlo.

### Comprender el Operador Spread y las Copias Superficiales

Es importante tener en cuenta que el operador spread crea copias superficiales (_Shalow Copy_) de arrays y objetos. Veámoslo en el siguiente ejemplo:
```js
const originalArray = [[1, 2, 3, 4], 12];
const copiedArray = [...originalArray];


copiedArray[0].push(99);


console.log(originalArray); // Output: [[1, 2, 3, 4, 99], 12]
console.log(copiedArray); // Output: [[1, 2, 3, 4, 99], 12]
```
En este código, `originalArray` contiene un array anidado [1, 2, 3, 4] y un número 12. Utilizando el operador spread, creamos un nuevo array `copiedArray` y propagamos en él los elementos de `originalArray`. A continuación, modificamos el primer elemento de `copiedArray` añadiendo 99 con el método `push`.

La salida de `copiedArray` mostrará que se ha añadido 99 al array del primer elemento, pero hay un problema con la copia superficial que hace el operador spread, ya que el cambio en `copiedArray` afecta tambien a `originalArray`.

Esto se debe a que el operador spread no crea copias completamente nuevas de los elementos o propiedades, sino que comparte referencias a los elementos o propiedades originales. Esto puede tener implicaciones de rendimiento cuando se trabaja con arrays u objetos grandes.

Por el contrario, en el caso de las copias profundas (_Deep Copy_), cabe señalar que todos los valores se copian y desconectan de la variable original. Los valores anidados en la copia son completamente independientes de los originales.

Por ejemplo:
```JavaScript


const originalObject = { a: 1, nested: { b: 2 } };
const deepCopy = JSON.parse(JSON.stringify(originalObject));


deepCopy.nested.b = 99; // Modifica el valor anidado

console.log(originalObject); // { a: 1, nested: { b: 2 } }
console.log(deepCopy); // { a: 1, nested: { b: 99 } }
```
Como se puede ver, una copia profunda crea instancias completamente nuevas. Si se necesita independencia total, se debería optar por una copia profunda.

En definitiva, si se trabaja con arrays u objetos grandes, o si se necesita hacer modificaciones profundas en el array u objeto copiado sin afectar al original, quizá se deba considerar otros enfoques, como la mencionada copia profunda o el uso de bibliotecas diseñadas específicamente para manejar estructuras de datos complejas.

### Diferencias entre Operadores Rest y Spread

Aunque los operadores rest y spread utilizan la misma sintaxis de tres puntos (...), tienen propósitos y comportamientos diferentes según el contexto en el que se utilizan.

#### 1. Contexto de Uso

- Spread: Se utiliza para expandir elementos de un iterable en listas de argumentos, arrays, u objetos.

- Rest: Se utiliza para agrupar múltiples elementos en un solo array o objeto, especialmente en definiciones de funciones y desestructuración.

#### 2. Posición en el Código

- Spread: Se encuentra en el lado derecho de la asignación.
```javascript

let copiaArray = [...arrayOriginal];
let nuevaArray = [...array1, ...array2];
let nuevaObjeto = { ...objeto1, ...objeto2 };
```
- Rest: Se encuentra en el lado izquierdo de la asignación o en los parámetros de función.
```javascript

function sumar(...numeros) { /* ... */ }
let [primero, segundo, ...resto] = array;
let { a, b, ...resto } = objeto;
```

Para ilustrar cómo se utilizan ambos operadores en diferentes contextos, aquí tenemos un ejemplo que los combina:
```javascript
// Usando Spread para combinar arrays
let array1 = [1, 2];
let array2 = [3, 4];
let combinado = [...array1, ...array2];
console.log(combinado); // Output: [1, 2, 3, 4]

// Usando Rest en parámetros de función
function sumar(...numeros) {
    return numeros.reduce((a, b) => a + b, 0);
}
console.log(sumar(1, 2, 3, 4)); // Output: 10

// Usando Spread para pasar argumentos
console.log(Math.max(...combinado)); // Output: 4

// Usando Rest en desestructuración de arrays
let [primero, ...resto] = combinado;
console.log(primero); // Output: 1
console.log(resto); // Output: [2, 3, 4]

// Usando Spread para copiar objetos
let objeto1 = { a: 1, b: 2 };
let objeto2 = { c: 3, d: 4 };
let combinadoObj = { ...objeto1, ...objeto2 };
console.log(combinadoObj); // Output: { a: 1, b: 2, c: 3, d: 4 }

// Usando Rest en desestructuración de objetos
let { a, ...restoObj } = combinadoObj;
console.log(a); // Output: 1
console.log(restoObj); // Output: { b: 2, c: 3, d: 4 }
```
### Buenas Prácticas y Recomendaciones

- Usar para copias superficiales: El operador de extensión crea copias superficiales, no profundas. Para objetos o arrays anidados, los elementos internos seguirán compartiendo referencias.

- Evitar duplicados innecesarios: Si hay propiedades duplicadas al combinar objetos, el último objeto en la lista sobrescribirá las propiedades anteriores.

- Utilizar con precaución en objetos grandes: La expansión de objetos muy grandes puede tener un impacto en el rendimiento. Hay que considerar otras técnicas de clonación si se trata de grandes estructuras de datos.
  
- Es preferible el operador de extensión para arrays y objetos: Es más legible y conciso comparado con métodos tradicionales como `Array.prototype.concat` o `Object.assign`.

## 6.¿Qué es la programación orientada a objetos?

La Programación Orientada a Objetos (POO, o en inglés OOP) es un paradigma de programación ampliamente utilizado. Facilita la planificación y preparación del código de programas o aplicaciones al permitir la creación y uso de estructuras de datos que imitan elementos del mundo real. La POO utiliza "objetos" que contienen datos (campos o atributos) y código (procedimientos o métodos), y se basa en principios clave como encapsulación, herencia, polimorfismo y abstracción. (véase Course Checkpoint 6).

### Orientación a objetos

El concepto de orientación a objetos se organiza alrededor de **clases**, que agrupan variables, constantes y funciones. Esto permite una estructura de código que es fácil de entender, modificar y ampliar. Las variables y constantes en una clase se llaman **propiedades** y las funciones se llaman **métodos**.

- Ejemplo Teórico

Consideremos un programa sencillo que muestra información sobre estudiantes y profesores en una escuela. En principio, podríamos empezar así: 

```js
const estudianteUno = {
    nombre: 'Juanito',
    uid: "e-0001",
    intereses: ["Música", "Fútbol"],
    saludar(){
        return `${this.nombre} dice hola!`
    }
}
```
No obstante, esto se complica si tenemos un colegio con 1000 estudiantes y 100 profesores, sería ilógico estar construyendo objetos literales para cada uno de ellos, entonces la POO podría ayudarnos con esta tarea a través de unos pasos básicos.

#### Paso 1 (Plantilla o Clase)

- Objeto "Persona": (que define los datos generales y funcionalidades de una persona)

  - Datos generales (propiedades): nombre, edad, género e intereses
  
  - Funcionalidades (métodos): que sea capaz de saludar.

Esto es conocido como **abstracción** — crear un modelo simple de algo complejo que represente sus aspectos más importantes y que sea fácil de manipular para el propósito de nuestro programa.

![Clase img1](https://bluuweb.github.io/desarrollo-web-bluuweb/img/person-diagram.png)

>TIP
En algunos lenguajes de POO, esta definición de tipo de objeto se la llama _class_ (JavaScript utiliza diferentes mecanismos y terminologías). Esto no es en realidad un objeto, es un modelo (o plantilla) que define las características que un objeto debería tener.

#### Paso 2 (Creando objetos)

Partiendo de nuestra clase, podemos crear instancias de objetos — objetos que contienen los datos y funcionalidades definidas en la clase original. Teniendo a nuestra clase Persona, ahora podemos crear gente con características más específicas:

![objeto img2](https://bluuweb.github.io/desarrollo-web-bluuweb/img/MDN-Graphics-instantiation-2-fixed.png)
>TIP
Cuando una instancia del objeto es creada a partir de una clase, se ejecuta la función constructora. El proceso de crear una instancia del objeto desde una clase se llama **instanciación**.

#### Paso 3 (Clases especializadas - Heredar)

En este caso, nosotros no queremos personas genéricas — queremos docentes y estudiantes, que son los dos tipos más específicos de personas.

![heredar](https://bluuweb.github.io/desarrollo-web-bluuweb/img/MDN-Graphics-inherited-3.png)

En POO, podemos crear nuevas clases basadas en otras clases, estas nuevas clases secundarias se pueden hacer para heredar los datos y código de su clase primaria, de modo que pueden reutilizar la funcionalidad común a todos los tipos de objetos en lugar de tener que duplicarla.

Cuando la funcionalidad difiere entre clases, se puede definir funciones especializadas directamente en ellas según sea necesario. Entonces podemos instanciar varios Profesores o docentes a partir de su clase:

![instanciar](https://bluuweb.github.io/desarrollo-web-bluuweb/img/MDN-Graphics-instantiation-teacher-3.png)

### Uso de POO en JavaScript

Aunque JavaScript no soportaba clases de forma nativa, ECMAScript 2015 introdujo clases simuladas como en otros lenguajes de programación. JavaScript usa funciones constructoras para definir objetos y sus características. Estas funciones permiten crear múltiples objetos de manera efectiva, vinculando la funcionalidad a través de una cadena de referencia llamada cadena de prototipos.

### Clases en JS

Una clase organiza código de forma entendible y simplifica el funcionamiento del programa. Las clases son conceptos abstractos de los que se crean objetos con características concretas.

Por ejemplo:

![clases ejem3](https://lenguajejs.com/javascript/oop/clases/clases-objetos.png)

En primer lugar, tenemos la clase, que es el concepto abstracto de un objeto, mientras que el objeto es el elemento final que se basa en la clase. 

En el primer ejemplo tenemos dos objetos: pato y ratón. Ambos son animales, por lo que son objetos que están basados en la clase Animal. Tanto pato como ratón tienen las características que estarán definidas en la clase Animal: color, sonido que emiten, nombre, etc...

Así mismo, los siguientes ejemplos sobre coches y formas geométricas se representan y funcionan de forma análoga.

### Instanciar una clase

Esta acción la realizamos a través de la palabra clave `new`, seguida del nombre de la clase, la cuál puede tener parámetros, en cuyo caso se controlarían desde un `constructor`, concepto que veremos más adelante.

En Javascript, para instanciar una clase, se utiliza la siguiente sintaxis:
```jS
// Declaración de una clase (de momento, vacía)
class Animal {}


// Crear (instanciar) un objeto basada en una clase
const pato = new Animal();
```
El nombre elegido debería hacer referencia a la información que va a contener dicha clase. Hay que pensar que el objetivo de las clases es almacenar en ella todo lo que tenga relación (en este ejemplo, con los animales). 

Observamos que luego creamos una variable donde hacemos un `new Animal()`. Estamos creando un objeto `pato` que es de tipo `Animal`, y que contendrá todas las características definidas dentro de la clase `Animal`.

>Una norma de estilo en el mundo de la programación es que las clases deben siempre empezar en mayúsculas (nomenclatura llamada PascalCase).

### Miembros de una clase

Una clase tiene diferentes miembros: 

- Las propiedades: Variables dentro de clases
- Los métodos: Funciones dentro de clases

Por ejemplo:
```js
class Animal {
  // Propiedades
  name = "Garfield";
  type = "cat";

  // Métodos
  hablar() {
    return "Odio los lunes."
  }
}
```
### La palabra clave this

Esta es una palabra clave que se utiliza mucho dentro de las clases para hacer referencia al objeto instanciado, no a la clase:
```js
class Animal {
  name;                 // Propiedad (variable de clase sin valor definido)


  constructor(name) {
    this.name = name;   // Hacemos referencia a la propiedad name del objeto instanciado
  }
}
```
Observamos que la palabra clave `this` no se refiere a la clase `Animal` exactamente, sino a la variable que utilizamos al instanciarla. Es decir, si hacemos un `const pato = new Animal()`, se ejecutaría el constructor y la palabra clave `this` haría referencia a `pato`, por lo que `this.name` estaría haciendo referencia a `pato.name`.

Es importante tener mucho cuidado con la palabra clave `this`, ya que en muchas situaciones creemos que devuelve una referencia al elemento padre que la contiene, pero en su lugar, devolverá el objeto `Window`, ya que se encuentra fuera de una clase o dentro de una función con otro contexto.

### Propiedad de Clase

Las clases, siendo estructuras para guardar y almacenar información, tienen unas variables que viven dentro de la clase. Esta información (también llamada estado) se denomina propiedad de clase y para crearla se hace de la siguiente forma:
```js
class Personaje {
  name;                 // Propiedad sin definir (undefined)
  type = "Player";      // Propiedad definida
  lifes = 5;            // Propiedad definida con 5 vidas restantes
  energy = 10;          // Propiedad definida con 10 puntos de energía
}
```
Tradicionalmente en Javascript, las propiedades acostumbraban a definirse a través del constructor, mediante la palabra clave `this`, por lo que es muy probable que también se encuentren declaradas de esta forma, sin necesidad de declararlas fuera del constructor:
```js
class Personaje {
  constructor() {
    this.name;                 // Propiedad sin definir (undefined)
    this.type = "Player";      // Propiedad definida
    this.lifes = 5;            // Propiedad definida con 5 vidas restantes
    this.energy = 10;          // Propiedad definida con 10 puntos de energía
  }
}
```
Puesto que se trata de propiedades de clase y el `constructor()` es un método que se ejecuta cuando se crea el objeto (instancia de clase), ambas son equivalentes, ya que al crear un objeto se ejecutará el `constructor` y se crearán esas propiedades.

A la hora de utilizarlas, simplemente accedemos a ellas de la misma forma que vimos en el último ejemplo, haciendo uso de la palabra clave `this`:
```JS
class Personaje {
  name;                 // Propiedad sin definir (undefined)
  type = "Player";      // Propiedad definida
  lifes = 5;            // Propiedad definida con 5 vidas restantes
  energy = 10;          // Propiedad definida con 10 puntos de energía


  constructor(name) {
    this.name = name;   // Modificamos el valor de la propiedad name
    console.log(`¡Bienvenido/a, ${this.name}!`);  // Accedemos al valor actual de la propiedad name
  }
}


const mario = new Personaje("Mario");   // '¡Bienvenido/a, Mario!'
```

### Visibilidad de propiedades

Las propiedades pueden ser públicas (accesibles desde dentro y fuera de la clase) o privadas (solo accesibles dentro de la clase).

#### Propiedades públicas

Por defecto, las propiedades en las clases son públicas:
```js
class Personaje {
  name;
  energy = 10;


  constructor(name) {
    this.name = name;
  }
}


const mario = new Personaje("Mario");     // { name: "Mario", energy: 10 }
mario.name;                               // "Mario" (se puede acceder desde fuera)
mario.name = "Evil Mario";
mario.name;                               // "Evil Mario" (se ha modificado desde fuera)
```
Vemos que en las últimas líneas, accedemos a la propiedad `name` desde fuera de la clase y la modificamos. Esto ocurre porque es una propiedad pública y es posible hacerlo.

#### Propiedades privadas

Todas las propiedades y métodos son públicos por defecto, sin embargo, si añadimos el carácter `#` justo antes del nombre de la propiedad, se tratará de una propiedad privada:
```JS
class Personaje {
  #name;
  energy = 10;


  constructor(name) {
    this.#name = name;
  }
}


const mario = new Personaje("Mario");     // { name: "Mario", energy: 10 }


// Es incorrecto, el nombre correcto de la propiedad es #name
mario.name; // undefined

// Los dos siguientes dan el mismo error (no se puede acceder a la propiedad privada)
// Uncaught SyntaxError: Private field '#name' must be declared in an enclosing class
mario.#name;
mario.#name = "Evil Mario";

// Lo siguiente funcionará, pero ha creado otra propiedad 'name' que no es la misma que '#name'
mario.name = "Evil Mario";
```
#### Propiedades computadas

Las propiedades computadas son un tipo de propiedad especial que se declara como una función, y que se ejecuta cuando accedemos a la propiedad con dicho nombre. Hay dos tipos de propiedades computadas, los getters y los setters.

- Propiedades get (getters)

Para definirla, simplemente añadimos la palabra clave `get` antes del nombre de la función. De resto, se define exactamente igual que una función:
```JS
class Personaje {
  name;
  energy;


  constructor(name, energy = 10) {
    this.name = name;
    this.energy = energy;
  }


  get status() {
    return '⭐'.repeat(this.energy);
  }
}


const mario = new Personaje("Mario");
mario.energy    // 10
mario.status    // '⭐⭐⭐⭐⭐⭐⭐⭐⭐⭐'
```
Aunque la definimos como una función `status()`, luego accedemos a ella como una propiedad `mario.status`. Por eso se llama propiedad computada. La idea de este tipo de propiedades, es permitir pequeñas modificaciones sobre propiedades ya existentes (en nuestro caso, energy). En lugar de devolver el valor numérico, devolvemos el número de estrellas que representa la vida del personaje.

>Hay que tener cuidado al acceder a la misma propiedad definida desde dentro del get. Si dentro del get status() se accede a _this.status_, se producirá un bucle infinito que podría bloquear el navegador.

- Propiedades set (setters)

De la misma forma que podemos crear un `get` para obtener un valor, podemos utilizar un `set` para establecerlo. La idea es exactamente la misma, pero para modificar el valor. En este caso, vamos a dar la funcionalidad inversa. Si establecemos un número de estrellas a `status`, las cuenta y asigna el número a `energy`:
```JS
class Personaje {
  name;
  energy;


  constructor(name, energy = 10) {
    this.name = name;
    this.energy = energy;
  }


  get status() {
    return '⭐'.repeat(this.energy);
  }


  set status(stars) {
    this.energy = stars.length;
  }
}


const mario = new Personaje("Mario");
mario.energy    // 10
mario.status = '⭐⭐⭐'
mario.energy    // 3
mario.status    // '⭐⭐⭐'
```
Observamos que ahora la "magia" está en el `set status(stars)`. Se comporta como una función, y al asignar tres estrellas a `mario.status`, automáticamente se ha cambiado el valor de `mario.energy`. 

### Métodos en JS

Los métodos son funciones dentro de clases:
```JS
// Forma corta (recomendado)
class Animal {
  hablar() {
    return "Cuak";
  }
}
```
Esto no es más que una forma de incluir la función anterior dentro de nuestra clase `Animal`. Realmente, podríamos también hacerlo de la siguiente forma:
```JS
// Forma larga
class Animal {
  hablar = function() {
    return "Cuak";
  }
}
```
Una vez declarado el método `hablar()` dentro de la clase `Animal`, podemos instanciar el objeto mediante un `new Animal()` y tener ese método disponible. Hay que tener en cuenta que podemos crear varias variables de tipo `Animal` y serán totalmente independientes cada una:
```JS
// Creación de una instancia u objeto (pato)
const pato = new Animal();
pato.hablar(); // 'Cuak'

// Creación de otra instancia u objeto (donald)
const donald = new Animal();
donald.hablar(); // 'Cuak'
```
Aquí,  el método `hablar()` existe tanto en las variables `pato` como `donald` porque ambas son de tipo `Animal`. 

### Constructor de clase

Se le llama constructor a un método de clase especial que se ejecuta automáticamente cuando se hace un `new` de dicha clase (al instanciar el objeto). Una clase solo puede tener un constructor, y en el caso de que no se especifique un constructor a una clase, tendrá uno vacío de forma implícita.

Por ejemplo:
```JS
class Animal {
  constructor() {
    console.log("Ha nacido un pato. 🦆");
  }

  hablar() {
    return "Cuak";
  }
}

// Creación de instancia/objeto
const pato = new Animal();  // 'Ha nacido un pato' (Se ha ejecutado implicitamente el constructor)
pato.hablar();              // 'Cuak' (Se ha ejecutado explícitamente el método hablar)
```
### Métodos Estáticos

En el caso anterior, al utilizar un método como por ejemplo `hablar()`, debemos crear el objeto basado en la clase haciendo un `new Animal()`.

Sin embargo, nos podría interesar crear métodos estáticos en una clase, ya que este tipo de métodos no requieren crear una instancia, sino que se pueden ejecutar directamente sobre la clase:
```JS
class Animal {
  static despedirse() {
    return "Adiós";
  }

  hablar() {
    return "Cuak";
  }
}


Animal.despedirse();        // Método estático (no requiere instancia): 'Adiós'
Animal.hablar();            // Uncaught TypeError: Animal.hablar is not a function


const pato = new Animal();  // Creamos una instancia


pato.despedirse();          // Uncaught TypeError: pato.despedirse is not a function
pato.hablar();              // Método no estático (requiere instancia): 'Cuak'
```
Lo habitual suele ser utilizar métodos normales (no estáticos), ya que normalmente nos suele interesar crear múltiples objetos y guardar información (estado) en cada uno de ellos, y para eso necesitaríamos instanciar un objeto.

Una de las limitaciones de los métodos estáticos es que en su interior sólo podremos hacer referencia a elementos que también sean estáticos. No podremos acceder a propiedades o métodos no estáticos.

Al igual que ocurre con las propiedades de clase, los métodos de una clase tienen una visibilidad específica que por defecto es pública. Esto es, los métodos son accesibles tanto desde fuera de la clase como desde dentro. Lo podemos ver en la siguiente tabla:


| Nombre  | Sintaxis | Descripción | 
| ------- | ------- | ------------ | 
| Método público  | name() o this.name() | Se puede acceder al método desde dentro y fuera de la clase | 
| Método privado | #name() o this.#name() | Se puede acceder al método sólo desde dentro de la clase | 


### La Herencia de Clases

A grandes rasgos, se puede denominar herencia de clases a la característica donde una clase hija obtiene las propiedades y métodos de una clase padre porque se ha establecido una relación entre ambas. Esa relación se establece a través de la palabra clave `extends`, como veremos más adelante.

Por ejemplo, en primer lugar tenemos una clase padre llamada `Forma` que representa una forma geométrica abstracta. Dicha forma geométrica tendrá las características comunes a todos los elementos inferiores (el color, grosor del borde, etc...):

![herencia geo](https://lenguajejs.com/javascript/oop/herencia-clases/herencia.png)

Luego, tenemos varias clases más concretas denominadas clases hijas: `Cuadrado`, `Circulo` y `Triangulo`. Dichas clases tendrán las características propias que necesitará cada una de ellas:

- El Cuadrado tendrá una propiedad que será lado.
- El Círculo tendrá una propiedad radio y otra diametro.
- El Triángulo tendrá una propiedad base y otra altura.

Además, estas clases **heredan** las características **comunes** de su padre, en este caso de la clase `Forma`. 

#### Extender una clase

En Javascript, a partir de ECMAScript ES2015, podemos «extender clases» de forma muy similar a como se hace en otros lenguajes de programación. Vamos a pasar a código el ejemplo anterior, utilizando herencia. Observamos que en la clase hija se utiliza la palabra clave `extends` seguida de la clase padre que va a heredar:
```JS
// Clase padre
class Forma {
  constructor() {
    console.log("Soy una forma geométrica.");
  }
}

// Clase hija
class Cuadrado extends Forma {
  constructor() {
    super();
    console.log("Soy un cuadrado.");
  }
}
```
Aquí, la clase padre `Forma` muestra un mensaje en su constructor. Cada clase hija **extiende** de su clase padre, por lo que la clase `Cuadrado` será una mezcla de lo que tiene la clase `Forma` más lo que tiene la clase `Cuadrado`. Vamos a instanciar los objetos del ejemplo y a comprobarlo:
```JS
const c1 = new Cuadrado();
// Soy una forma geométrica.
// Soy un cuadrado.
```
Así, al crear la instancia `c1` a partir de la clase `Cuadrado`, se ha ejecutado el `constructor` de `Cuadrado`, el cuál tiene una llamada a `super()`. Esta es una función especial que llama al constructor de la clase padre, por lo que antes de continuar, pasa a ejecutarse el `constructor` de `Forma`, donde se muestra el mensaje _Soy una forma geométrica_. Al terminar, se vuelve al `constructor` de la clase `Cuadrado`, y se muestra el texto _Soy un cuadrado_.

Como hemos visto, el método especial `super()` se encarga de llamar al constructor de la clase padre (también denominada superclase, de ahí su nombre), por lo que funcionará en cascada e irá ejecutando primero el constructor del padre, y luego el texto del constructor del hijo.

>Es obligatorio llamar a `super()` en el constructor de la clase hija antes de acceder a una propiedad mediante `this`. De lo contrario, aparecerá el siguiente mensaje: _Uncaught ReferenceError: Must call super constructor in derived class before accessing 'this' or returning from derived constructor_.

En general, la palabra clave `super()` hace referencia a la superclase, es decir, a la clase padre. No obstante, también podemos utilizarlas en métodos para llamar a métodos del padre según nos interese heredar o no:
```JS
class Padre {
  soloPadre() { console.log("Tarea en el padre..."); }
  padreHijo() { console.log("Tarea en el padre..."); }
  sobreHijo() { console.log("Tarea en el padre..."); }
}


class Hijo extends Padre {
  padreHijo() {
    super.padreHijo();
    console.log("Tarea en el hijo...");
  }


  soloHijo() { console.log("Tarea en el hijo..."); }
  sobreHijo() { console.log("Tarea en el hijo..."); }
}
```
Aquí,  la clase `Padre` implementa los métodos `soloPadre()`, `padreHijo()` y `sobreHijo()`. Por otro lado, la clase `Hijo` implementa los métodos `padreHijo()`, `soloHijo()` y `sobreHijo()`.

### Buenas Prácticas y Recomendaciones

- Herencia con Moderación: No abusar de la herencia; se debe considerar la composición sobre la herencia cuando sea posible.

- Uso de `this`: Hay que ser consciente del contexto de `this`, especialmente en funciones de flecha y métodos de objetos.

- Documentación: Hay que documentar las clases y métodos para facilitar la comprensión y el mantenimiento.

- Para tener el código lo más organizado posible, las clases se suelen almacenar en ficheros individuales, de forma que cada clase que creamos, debería estar en un fichero con su mismo nombre:
```JS
// Animal.js

export class Animal {
  /* Contenido de la clase */
}
```
- Es aconsejable que las propiedades de una clase tengan nombre de sustantivos (son elementos, valores, ítems...), mientras que los métodos de una clase deberían tener nombre de verbos (son acciones, operaciones, etc...).

- Es recomendable mantener, siempre que sea posible, un número bajo de líneas de código, y si la clase se está haciendo muy grande, intentar dividirla en varias clases (refactorizarlas).

## 7.¿Qué es una promesa en JS?

Una promesa en JavaScript es un objeto que representa la eventual finalización (o fracaso) de una operación asíncrona y su valor resultante. Las promesas son una parte integral del manejo de operaciones asíncronas en JavaScript, especialmente en el contexto de operaciones como solicitudes de red (AJAX), temporizadores, o cualquier otra operación que requiera esperar a que ocurra algo antes de continuar.

Como su propio nombre indica, una promesa es algo que, en principio pensamos que se cumplirá, pero en el futuro pueden ocurrir varias cosas:

![promesas js](https://lenguajejs.com/javascript/asincronia/promesas/promises.png)

- La promesa se cumple (promesa resuelta)
- La promesa no se cumple (promesa rechazada)
- La promesa se queda en un estado incierto indefinidamente (promesa pendiente)

Así mismo, las promesas nos ayudan a  resolver el problema de asincronía de una forma mucho más elegante y práctica que, por ejemplo, utilizando funciones callbacks directamente. En ese sentido, en este enfoque se tiende a no anidar promesas, evitando así el famoso _Callback Hell_, y haciendo el código mucho más legible.

También debemos tener claro que existen dos partes importantes de las promesas: cómo consumirlas (utilizar promesas) y cómo crearlas (preparar una función para que use promesas y se puedan consumir).

### Estados de una Promesa

Una promesa puede estar en uno de los tres estados:

- Pending (Pendiente): El estado inicial de una promesa. En este estado, la promesa aún no ha completado la operación asíncrona, ni ha sido cumplida ni rechazada.

- Fulfilled (Cumplida): La operación asíncrona se completó con éxito y la promesa tiene un valor resultante.

- Rejected (Rechazada): La operación asíncrona falló y la promesa tiene una razón del fallo (un error).

### Consumir una Promesa

La forma general de consumir una promesa es utilizando el `.then()` con un sólo parámetro, puesto que muchas veces lo único que nos interesa es realizar una acción cuando la promesa se cumpla:
```JS
fetch("/robots.txt").then(function(response) {
  /* Código a realizar cuando se cumpla la promesa */
});
```
Lo que vemos en el ejemplo anterior es el uso de la función `fetch()`, la cuál devuelve una promesa que se cumple cuando obtiene respuesta de la petición realizada. De esta forma, estaríamos preparando (de una forma legible) la forma de actuar de nuestro código a la respuesta de la petición realizada, todo ello de forma asíncrona.

Luego podemos hacer uso del método `.catch()` para actuar cuando se rechaza una promesa:
```JS
fetch("/robots.txt")
  .then(function(response) {
    /* Código a realizar cuando se cumpla la promesa */
  })
  .catch(function(error) {
    /* Código a realizar cuando se rechaza la promesa */
  });
```
Hemos indentado los métodos `.then()` y `.catch()`, ya que se suele hacer así para que sea mucho más legible. Además, se pueden encadenar varios `.then()` si se siguen generando promesas y se devuelven con un _return_:
```JS
fetch("/robots.txt")
  .then(response => {
    return response.text(); // Devuelve una promesa
  })
  .then(data => {
    console.log(data);
  })
  .catch(error => { /* Código a realizar cuando se rechaza la promesa */ });
```
>No hay que olvidar indicar el `return` para poder encadenar las siguientes promesas con `.then()`. Tras un `.catch()` también es posible encadenar `.then()` para continuar procesando promesas.

De hecho, usando arrow functions se puede mejorar aún más la legibilidad de este código, recordando que cuando sólo tenemos una sentencia en el cuerpo de la arrow function hay un `return` implícito:
```JS
fetch("/robots.txt")
  .then(response => response.text())
  .then(data => console.log(data))
  .finally(() => console.log("Terminado."))
  .catch(error => console.error(data));
```
Cabe destacar que hemos añadido el método `.finally()` para añadir una función callback que se ejecutará tanto si la promesa se cumple o se rechaza, lo que nos ahorrará tener que repetir la función en el `.then()` como en el `.catch()`.

Algo muy importante, es que el código que ejecutamos en el interior de un `.then()` es código asíncrono no bloqueante:

- **Asíncrono**: Porque probablemente no se ejecutará de inmediato, sino que tardará en ejecutarse.
- **No bloqueante**: Porque mientras espera ser ejecutado, no bloquea el resto del programa.

Esto significa que cuando llegamos a un `.then()`, el sistema no se bloquea, sino que deja la función «pendiente» hasta que se cumpla la promesa, pero mientras, continúa procesando el resto del programa. Por ejemplo:
```JS
fetch("/robots.txt")
  .then(response => response.text())
  .then(data => {
    console.log("Código asíncrono");
  });

console.log("Código síncrono")
```
Aunque el `console.log("Código asíncrono")` figure unas líneas antes del `console.log("Código síncrono")`, se mostrará más tarde. Esto ocurre porque el `console.log()` del interior del `.then()` no ocurre inmediatamente, y al no ser bloqueante, se continua con el resto del programa hasta que se ejecute.

### Crear Promesas

Para crear una promesa, se utiliza el constructor `Promise`, que acepta una función ejecutora con dos parámetros: `resolve` y `reject`. En ese sentido, `resolve` se llama cuando la operación es exitosa y `reject` se llama cuando la operación falla.
```javascript
let miPromesa = new Promise((resolve, reject) => {
    let exito = true; // Simula una operación asíncrona

    if (exito) {
        resolve("Operación exitosa");
    } else {
        reject("Operación fallida");
    }
});
```
Como se mencionó anteriormente, las promesas se manejan utilizando los métodos then, catch y finally:

```javascript
miPromesa
    .then(resultado => {
        console.log(resultado); // Output: Operación exitosa
    })
    .catch(error => {
        console.log(error); // Solo se ejecuta si la promesa es rechazada
    })
    .finally(() => {
        console.log("Operación completada"); // Siempre se ejecuta
    });
```

#### Ejemplo de Simulación de una Operación Asíncrona con setTimeout
```javascript
function operacionAsincrona() {
    return new Promise((resolve, reject) => {
        setTimeout(() => {
            let exito = true; // Simula el éxito de la operación


            if (exito) {
                resolve("Operación completada después de 2 segundos");
            } else {
                reject("Error en la operación");
            }
        }, 2000);
    });
}


operacionAsincrona()
    .then(mensaje => {
        console.log(mensaje); // Output: Operación completada después de 2 segundos
    })
    .catch(error => {
        console.log(error);
    });
```
#### Ejemplo de Solicitud de Red con fetch
```javascript
fetch('https://api.github.com/users/octocat')
    .then(response => {
        if (!response.ok) {
            throw new Error('Red error');
        }
        return response.json();
    })
    .then(data => {
        console.log(data); // Output: Datos del usuario octocat de GitHub
    })
    .catch(error => {
        console.log('Hubo un problema con la solicitud de red:', error);
    });
```
#### Uso de Promise.all

`Promise.all` es una función muy útil cuando se necesita ejecutar múltiples promesas en paralelo y esperar hasta que todas se completen. Esto es especialmente beneficioso cuando se tiene varias solicitudes de red u otras operaciones asíncronas que pueden ejecutarse simultáneamente, en lugar de esperar a que cada una se complete antes de comenzar la siguiente.

**Sintaxis** 

`Promise.all` toma un iterable de promesas como entrada (por lo general, un array) y devuelve una única promesa que se cumple cuando todas las promesas en el iterable se cumplen, o se rechaza con el motivo de rechazo de la primera promesa que se rechaza.
```javascript
Promise.all([promesa1, promesa2, promesa3])
    .then(resultados => {
        // resultados es un array de los valores resueltos de cada promesa
    })
    .catch(error => {
        // Maneja el primer error que ocurra entre las promesas
    });
```

Supongamos que queremos obtener datos de tres diferentes usuarios de una API. En lugar de hacer una solicitud, esperar su respuesta y luego hacer la siguiente, podemos hacer todas las solicitudes en paralelo y esperar a que todas se completen usando `Promise.all`.
```javascript
// Definimos las URLs de las API de los usuarios
const urls = [
    'https://api.github.com/users/user1',
    'https://api.github.com/users/user2',
    'https://api.github.com/users/user3'
];


// Mapeamos las URLs a promesas fetch
const solicitudes = urls.map(url => fetch(url));


// Utilizamos Promise.all para ejecutar todas las solicitudes en paralelo
Promise.all(solicitudes)
    .then(responses => {
        // responses es un array de los resultados de fetch
        return Promise.all(responses.map(response => {
            if (!response.ok) {
                throw new Error(`Error en la solicitud: ${response.statusText}`);
            }
            return response.json();
        }));
    })
    .then(data => {
        // data es un array con los datos de todos los usuarios
        console.log(data); // Output: Datos de los usuarios de GitHub
    })
    .catch(error => {
        console.error('Hubo un problema con una de las solicitudes:', error);
    });
```
En este ejemplo, todas las solicitudes _fetch_ se inician en paralelo. `Promise.all` espera a que todas se completen y luego procesa sus respuestas. Si alguna solicitud falla, el _catch_ manejará el error.

#### Ejemplo de Operaciones Asíncronas Simultáneas

Supongamos que tenemos tres operaciones asíncronas que simulan tareas diferentes:
```javascript
function tarea1() {
    return new Promise(resolve => {
        setTimeout(() => {
            console.log("Tarea 1 completada");
            resolve("Resultado de tarea 1");
        }, 1000);
    });
}


function tarea2() {
    return new Promise(resolve => {
        setTimeout(() => {
            console.log("Tarea 2 completada");
            resolve("Resultado de tarea 2");
        }, 2000);
    });
}


function tarea3() {
    return new Promise(resolve => {
        setTimeout(() => {
            console.log("Tarea 3 completada");
            resolve("Resultado de tarea 3");
        }, 3000);
    });
}

// Ejecutamos todas las tareas en paralelo usando Promise.all
Promise.all([tarea1(), tarea2(), tarea3()])
    .then(resultados => {
        console.log("Todas las tareas completadas");
        console.log(resultados); // Output: ["Resultado de tarea 1", "Resultado de tarea 2", "Resultado de tarea 3"]
    })
    .catch(error => {
        console.error("Hubo un problema con una de las tareas:", error);
    });
```
En este ejemplo, las tres tareas se ejecutan simultáneamente y `Promise.all` espera a que todas se completen. Los resultados de todas las tareas se devuelven en el orden en que se definieron en el array, independientemente de cuándo se completen realmente.

### Buenas Prácticas y Recomendaciones

- Encadenar Promesas: Para manejar múltiples operaciones asíncronas en secuencia, se debe encadenar las promesas utilizando `then`.

- Manejo de Errores: Siempre se debe manejar los errores con `catch` para evitar que errores no manejados se propaguen.

- Usar `Promise.all` para Mejorar la Eficiencia: Si se tiene múltiples tareas independientes que pueden ejecutarse en paralelo, es mejor usar `Promise.all` para ejecutar todas simultáneamente y reducir el tiempo total de espera.

- Combinar con `Promise.allSettled`: Si se necesita manejar todas las promesas independientemente de si alguna falla, se puede usar `Promise.allSettled`, que espera a que todas las promesas se cumplan o rechacen.

- `Promise.race`: Utilizar `Promise.race` para ejecutar múltiples promesas en paralelo y continuar cuando la primera promesa se complete.

- Evitar Pirámides de la Muerte: Es recomendable utilizar promesas en lugar de callbacks anidados para evitar el "Callback Hell" o "Pirámides de la Muerte".

## 8.¿Qué hacen async y await por nosotros?

`async` y `await` son funcionalidades introducidas en ECMAScript 2017 (ES8) que permiten escribir código asíncrono de una manera más sincrónica y legible. Estas palabras clave facilitan el trabajo con promesas y hacen que el manejo de operaciones asíncronas sea más intuitivo y manejable.

Para comprenderlas mejor, primero recordemos un fragmento de código donde manejamos promesas mediante `.then()`:
```JS
fetch("/robots.txt")
  .then(response => response.text())
  .then(data => console.log(data));


console.log("Código síncrono.");
```
Con `async/await` seguimos manejando promesas, sin embargo, hay ciertos cambios importantes:

- No encadenamos mediante `.then()`, sino que usamos un sistema más tradicional.

- Abandonamos el modelo no bloqueante y pasamos a uno **bloqueante**.

### La palabra clave await

Vamos a modificar el fragmento de código anterior, para manejar la _promise_ que devuelve el `fetch()`, pero en lugar de gestionarla con `.then()`, lo haremos con `await`. Simplemente, a cualquier _promise_ que tengamos, le añadimos la palabra clave `await` antes:
```JS
const response = await fetch("/robots.txt");
const data = await response.text();
console.log(data);


console.log("Código síncrono.");
```
Lo que hace `await` es detener la ejecución y no continuar. Se espera a que se resuelva la promesa, y hasta que no lo haga, no continua. A diferencia del `.then()`, aquí tenemos un **código bloqueante**.

Ahora, vamos a introducir este fragmento de código dentro de una función llamada `request()`. Quedaría de la siguiente forma:
```JS
function request() {
  const response = await fetch("/robots.txt");
  const data = await response.text();
  return data;
}

request();
```
Sin embargo, aquí tenemos un problema. Estamos utilizando `await` (asíncrono) dentro de `request()` (síncrono), por lo que antes de ejecutarla, al intentarla definir, nos aparecerá el siguiente error: _Uncaught SyntaxError: await is only valid in async functions and the top level bodies of modules_

### La palabra clave async

Para resolver el problema anterior y poder utilizar el `await` dentro de nuestra función, sólo tenemos que definir nuestra función como función asíncrona (con `async`) y al llamarla utilizar nuevamente el `await`:
```JS
async function request() {
  const response = await fetch("/robots.txt");
  const data = await response.text();
  return data;
}

await request();
```
Sin embargo, vamos a pararnos un poco a pensar esto desde las bases. Definamos dos funciones básicas exactamente iguales, ambas devuelven lo mismo, pero una es síncrona y otra asíncrona:
```JS
function sincrona() { return 42; }
async function asincrona() { return 42; }


sincrona();   // 42
asincrona();  // Promise <fulfilled>: 42
```
En el caso de la función `sincrona()` devuelve directamente el valor, sin embargo, en el caso de la función `asincrona()` devuelve una promesa que se ha cumplido inmediatamente, con el valor 42.
Si queremos reescribirlas como arrow function, colocaremos el `async` justo antes de los parámetros de la arrow function:
```JS
const sincrona = () => 42;
const asincrona = async () => 42;
```
Ahora veamos un ejemplo combinando `async/await`:
```javascript
async function miFuncion() {
    let promesa = new Promise((resolve, reject) => {
        setTimeout(() => resolve("¡Promesa cumplida!"), 2000);
    });

    let resultado = await promesa; // Espera hasta que la promesa se resuelva
    console.log(resultado); // Output: ¡Promesa cumplida!
}

miFuncion();
```
En este ejemplo, `await` se utiliza para esperar a que la promesa se resuelva antes de continuar con la ejecución de la función.

### Async/await + .then()

En algunos casos, como al usar un `fetch()`, donde tenemos que manejar dos promesas, es posible que nos interese utilizar `.then()` para la primera promesa y `await` para la segunda. De esta forma podemos manejarlo todo directamente, sin tener que guardarlo en constantes o variables temporales que no utilizaremos sino una sola vez:
```JS
async function request() {
  return await fetch("/robots.txt")
      .then(response => response.text());
}

await request();
```
En este caso,  `fetch()` devuelve una primera  _promise_ que es manejada por el `.then()`. La segunda _promise_ , devuelta por el método `response.text()` se devuelve hacia fuera y es manejada por el `await`, que espera a que se cumpla, y una vez cumplida, se devuelve como valor de la función `request()`.

### Top-level await

En principio, el comportamiento de `await` solo permite que se utilice en el interior de funciones declaradas como `async`. Por lo que, si el ejemplo anterior lo ejecutamos en una consola de Javascript, funcionará correctamente (estamos escribiendo comandos de forma asíncrona), pero si lo escribimos en un fichero, probablemente nos aparecerá el siguiente error: _Uncaught SyntaxError: await is only valid in async function_
```JS
await fetch("/robots.txt");
```

Esto ocurre porque, como bien dice el mensaje de error, estamos ejecutando `await` en el contexto global de la aplicación, y debemos ejecutarlo en un contexto de función asíncrona. Muchas veces, para solucionar esto, se hacía es lo siguiente:
```JS
function request() {
    return (async () => await fetch("/robots.txt"))();
}
```
Hemos incluido la función asíncrona con el `await` dentro de un paréntesis que la envuelve y ejecuta `(función)()`, por lo que tenemos una función asíncrona autoejecutable en un contexto síncrono.

Sin embargo, actualmente esto no suele ser necesario, ya que se nos permite utilizar `await` fuera de funciones `async` si se encuentran en el nivel inicial de la aplicación, es decir en el ámbito global, gracias a una característica denominada [top level await](https://caniuse.com/mdn-javascript_operators_await_top_level).

### Uso de async y await con Corrección de Errores

Es importante corregir los errores cuando se utilizan `async` y `await`. Esto se puede hacer usando `try...catch` dentro de una función asíncrona.

Por ejemplo:
```javascript
async function miFuncion() {
    try {
        let promesa = new Promise((resolve, reject) => {
            setTimeout(() => reject("¡Promesa rechazada!"), 2000);
        });


        let resultado = await promesa; // Espera hasta que la promesa se rechace
        console.log(resultado);
    } catch (error) {
        console.log("Error:", error); // Output: Error: ¡Promesa rechazada!
    }
}


miFuncion();
```
A continuación, un ejemplo de uso de `async` y `await` en una solicitud de red:
```javascript
async function obtenerDatosUsuario(usuario) {
    try {
        let respuesta = await fetch(`https://api.github.com/users/${usuario}`);
        if (!respuesta.ok) {
            throw new Error(`Error en la solicitud: ${respuesta.statusText}`);
        }
        let datos = await respuesta.json();
        console.log(datos);
    } catch (error) {
        console.error("Hubo un problema con la solicitud:", error);
    }
}

obtenerDatosUsuario("oliver0709"); // Output: Datos del usuario oliver0709 de GitHub
```
En este ejemplo, `fetch` se utiliza para hacer una solicitud de red. Luego `await` espera a que la solicitud se complete y luego procesa la respuesta. Los errores se gestionan usando `try...catch`.

### Buenas Prácticas y Recomendaciones

- Usar `async` y `await` para Mejorar la Legibilidad: Es preferible usar  `async` y `await` sobre las promesas tradicionales cuando sea posible para que el código sea más fácil de leer y entender.

- Manejo Adecuado de Errores: Si queremos controlar errores o promesas rechazadas con `async/await`, siempre podemos usar bloques `try/catch`.

- No Bloquear el Flujo de Ejecución: Hay que recordar que `await` pausa la ejecución de la función asíncrona. No hay que usar `await` innecesariamente en bucles u otros contextos donde pueda bloquear el flujo de ejecución de manera ineficiente.

- Paralelismo con Promise.all: Es recomendable usar `Promise.all` junto con `async` y `await` para ejecutar múltiples tareas asíncronas en paralelo y esperar a que todas se completen.

Por ejemplo:
```javascript
async function obtenerDatosUsuarios(usuarios) {
    try {
        let promesas = usuarios.map(usuario => fetch(`https://api.github.com/users/${usuario}`));
        let respuestas = await Promise.all(promesas);
        let datos = await Promise.all(respuestas.map(respuesta => {
            if (!respuesta.ok) {
                throw new Error(`Error en la solicitud: ${respuesta.statusText}`);
            }
            return respuesta.json();
        }));
        console.log(datos);
    } catch (error) {
        console.error("Hubo un problema con una de las solicitudes:", error);
    }
}

obtenerDatosUsuarios(["oliver0709", "defunkt", "mojombo"]); // Output: Datos de los usuarios de GitHub
```
Como se puede apreciar, `Promise.all` se usa para ejecutar múltiples solicitudes `fetch` en paralelo, y `await` se usa para esperar a que todas las solicitudes se completen antes de procesar los resultados.
