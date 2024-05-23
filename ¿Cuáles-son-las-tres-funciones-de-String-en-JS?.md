## String — Cadena de caracteres

El objeto String se utiliza para representar y manipular una secuencia de caracteres.

[### **Descripción**](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Global_Objects/String#descripci%C3%B3n)

Las cadenas son útiles para almacenar datos que se pueden representar en forma de texto. Algunas de las operaciones más utilizadas en cadenas son verificar su [length](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Global_Objects/String/length), para construirlas y concatenarlas usando [operadores de cadena + y +=](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Operators/String_Operators), verificando la existencia o ubicación de subcadenas con [indexOf()](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Global_Objects/String/indexOf) o extraer subcadenas con el método [substring()](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Global_Objects/String/substring).

[### Crear cadenas](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Global_Objects/String#crear_cadenas)

Las cadenas se pueden crear como primitivas, a partir de cadena literales o como objetos, usando el constructor [String()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/String):

```
const string1 = "Una cadena primitiva";
const string2 = "También una cadena primitiva";
const string3 = `Otra cadena primitiva más`;

const string4 = new String("Un objeto String");```
