## String — Cadena de caracteres

El objeto String se utiliza para representar y manipular una secuencia de caracteres.

### [**Descripción**](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Global_Objects/String#descripci%C3%B3n)

Las cadenas son útiles para almacenar datos que se pueden representar en forma de texto. Algunas de las operaciones más utilizadas en cadenas son verificar su [length](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Global_Objects/String/length), para construirlas y concatenarlas usando [operadores de cadena + y +=](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Operators/String_Operators), verificando la existencia o ubicación de subcadenas con [indexOf()](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Global_Objects/String/indexOf) o extraer subcadenas con el método [substring()](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Global_Objects/String/substring).

### [Crear cadenas](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Global_Objects/String#crear_cadenas)

Las cadenas se pueden crear como primitivas, a partir de cadena literales o como objetos, usando el constructor [String()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/String):

```
const string1 = "Una cadena primitiva";
const string2 = "También una cadena primitiva";
const string3 = `Otra cadena primitiva más`;

const string4 = new String("Un objeto String");
```

Las strings primitivas y los objetos string se pueden usar indistintamente en la mayoría de las situaciones. Consulta "[Primitivas String y objetos String](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Global_Objects/String#primitivas_string_y_objetos_string)" a continuación.

Los cadena literales se pueden especificar usando comillas simples o dobles, que se tratan de manera idéntica, o usando el carácter de comilla invertida `. Esta última forma especifica una [Plantilla literal](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Template_literals): con esta forma puedes interpolar expresiones.


### [Acceder a un caracter](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Global_Objects/String#acceder_a_un_caracter)

Hay dos formas de acceder a un caracter individual en una cadena. La primera es con el método [charAt()](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Global_Objects/String/charAt):

```
return "cat".charAt(1); // devuelve "a"
```

La otra forma (introducida en ECMAScript 5) es tratar a la cadena como un objeto similar a un arreglo, donde los caracteres individuales corresponden a un índice numérico:

```
return "cat"[1]; // devuelve "a"
```
Cuando se usa la notación entre corchetes para acceder a los caracteres, no se puede intentar eliminar o asignar un valor a estas propiedades. Las propiedades involucradas no se pueden escribir ni configurar. (Ve [Object.defineProperty()](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Global_Objects/Object/defineProperty) para más información).


### [Comparar cadenas](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Global_Objects/String#comparar_cadenas)

En C, se usa la función strcmp() para comparar cadenas. En JavaScript, solo usas los [operadores menor que y mayor que](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators):
```
let a = "a";
let b = "b";
if (a < b) {
  // true
  console.log(a + " es menor que " + b);
} else if (a > b) {
  console.log(a + " es mayor que " + b);
} else {
  console.log(a + " y " + b + " son iguales.");
}
```

Puedes lograr un resultado similar usando el método [localeCompare()](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Global_Objects/String/localeCompare) heredado por las instancias de String.

Ten en cuenta que a == b compara las cadenas en a y b por ser igual en la forma habitual que distingue entre mayúsculas y minúsculas. Si deseas comparar sin tener en cuenta los caracteres en mayúsculas o minúsculas, usa una función similar a esta:

```
function isEqual(str1, str2) {
  return str1.toUpperCase() === str2.toUpperCase();
} // isEqual
```

En esta función se utilizan mayúsculas en lugar de minúsculas, debido a problemas con ciertas conversiones de caracteres UTF-8.


### [Primitivas String y objetos String](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Global_Objects/String#primitivas_string_y_objetos_string)

Ten en cuenta que JavaScript distingue entre objetos String y valores de [primitivas string](https://developer.mozilla.org/es/docs/Glossary/Primitive). (Lo mismo ocurre con [Booleanos](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Global_Objects/Boolean) y [Números](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Global_Objects/Number)).

Las cadenas literales (denotadas por comillas simples o dobles) y cadenas devueltas de llamadas a String en un contexto que no es de constructor (es decir, llamado sin usar la palabra clave [new](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Operators/new)) son cadenas primitivas. JavaScript automáticamente convierte las primitivas en objetos String, por lo que es posible utilizar métodos del objeto String en cadenas primitivas. En contextos donde se va a invocar a un método en una cadena primitiva o se produce una búsqueda de propiedad, JavaScript ajustará automáticamente la cadena primitiva y llamará al método o realizará la búsqueda de la propiedad.

```
let s_prim = "foo";
let s_obj = new String(s_prim);

console.log(typeof s_prim); // Registra "string"
console.log(typeof s_obj); // Registra "object"
```

Las primitivas de String y los objetos String también dan diferente resultado cuando se usa [eval()](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Global_Objects/eval). Las primitivas pasadas a eval se tratan como código fuente; Los objetos String se tratan como todos los demás objetos, devuelven el objeto. Por ejemplo:

```
let s1 = "2 + 2"; // crea una string primitiva
let s2 = new String("2 + 2"); // crea un objeto String
console.log(eval(s1)); // devuelve el número 4
console.log(eval(s2)); // devuelve la cadena "2 + 2"
```

Por estas razones, el código se puede romper cuando encuentra objetos String y espera una string primitiva en su lugar, aunque generalmente los autores no necesitan preocuparse por la distinción.

Un objeto String siempre se puede convertir a su contraparte primitiva con el método [valueOf()](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Global_Objects/String/valueOf).

```
console.log(eval(s2.valueOf())); // devuelve el número 4
```


### [Notación de escape](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Global_Objects/String#notaci%C3%B3n_de_escape)

Los caracteres especiales se pueden codificar mediante notación de escape:

**Código | Salida**
\XXX (donde XXX es de 1 a 3 dígitos octales; rango de 0-377) | Punto de código Unicode/carácter ISO-8859-1 entre U+0000 y U+00FF
\' | Comilla sencilla
\" | Comilla doble
\\ | Barra inversa
\n | Nueva línea
\r | Retorno de carro
\v | Tabulación vertical
\t | Tabulación
\b | Retroceso
\f | Avance de página
\uXXXX (donde XXXX son 4 dígitos hexadecimales; rango de 0x0000-0xFFFF) | Unidad de código UTF-16/punto de código Unicode entre U+0000 y U+FFFF
\u{X} ... \u{XXXXXX} (donde X…XXXXXX es de 1 a 6 dígitos hexadecimales; rango de 0x0-0x10FFFF) | Unidad de código UTF-32/punto de código Unicode entre U+0000 y U+10FFFF
\xXX (donde XX son 2 dígitos hexadecimales; rango de 0x00-0xFF) | Punto de código Unicode/carácter ISO-8859-1 entre U+0000 y U+00FF


### [Cadenas literales largas](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Global_Objects/String#cadenas_literales_largas)

A veces, tu código incluirá cadenas que son muy largas. En lugar de tener líneas que se prolongan interminablemente o que se ajustan según el capricho de tu editor, es posible que desees dividir específicamente la cadena en varias líneas en el código fuente sin afectar el contenido real de la cadena. hay dos maneras de conseguirlo.

**Método 1**

Puedes usar el operador [+](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Operators/Addition) para agregar varias cadenas juntas, así:

```
let longString =
  "Esta es una cadena muy larga que necesita " +
  "que dividimos en varias líneas porque " +
  "de lo contrario, mi código es ilegible.";
```

**Método 2**

Puedes usar el caracter de barra invertida (\) al final de cada línea para indicar que la cadena continúa en la siguiente línea. Asegúrate de que no haya ningún espacio ni ningún otro carácter después de la barra invertida (a excepción de un salto de línea) o como sangría; de lo contrario, no trabajará.

Esa forma se ve así:

```
let longString =
  "Esta es una cadena muy larga que necesita \
que dividimos en varias líneas porque \
de lo contrario, mi código es ilegible.";
```

Ambos métodos anteriores dan como resultado cadenas idénticas.


### [Constructor](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Global_Objects/String#constructor)

Crea un nuevo objeto String. Realiza la conversión de tipos cuando se llama como función, en lugar de como constructor, lo cual suele ser más útil.


### [Métodos estáticos](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Global_Objects/String#m%C3%A9todos_est%C3%A1ticos)

[```String.fromCharCode(num1 [, ...[, numN]])```](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Global_Objects/String/fromCharCode)

Devuelve una cadena creada utilizando la secuencia de valores Unicode especificada.


[```String.fromCodePoint(num1 [, ...[, numN]])```](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Global_Objects/String/fromCodePoint)

Devuelve una cadena creada utilizando la secuencia de puntos de código especificada.


[```String.raw()```](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Global_Objects/String/raw)

Devuelve una cadena creada a partir de una plantilla literal sin formato.


### [Propiedades de la instancia](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Global_Objects/String#propiedades_de_la_instancia)
[String.prototype.length](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Global_Objects/String/length)
Refleja la length de la cadena. Solo lectura.
