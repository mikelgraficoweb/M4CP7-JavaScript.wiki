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

const string4 = new String("Un objeto String");```

Las strings primitivas y los objetos string se pueden usar indistintamente en la mayoría de las situaciones. Consulta "[Primitivas String y objetos String](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Global_Objects/String#primitivas_string_y_objetos_string)" a continuación.

Los cadena literales se pueden especificar usando comillas simples o dobles, que se tratan de manera idéntica, o usando el carácter de comilla invertida `. Esta última forma especifica una [Plantilla literal](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Template_literals): con esta forma puedes interpolar expresiones.


### [Acceder a un caracter](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Global_Objects/String#acceder_a_un_caracter)

Hay dos formas de acceder a un caracter individual en una cadena. La primera es con el método [charAt()](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Global_Objects/String/charAt):

```return "cat".charAt(1); // devuelve "a"```
