# Lenguajes y compiladores

Usualmente hablamos de si un lenguaje es compilado o interpretado. Esta disyuntiva es erronea, un lenguaje es un lenguaje, sin importar de que manera ese código despues se ejecuta. El hecho de que un lenguaje sea compilado o interpretado es una cuestión de la implementación: cualquier lenguaje puede ser interpretado o compilado, eso lo determina el programa que luego va a masticar y digerir nuestro lenguaje.

Al igual que en las lenguas, un lenguaje es un conjunto de reglas sintácticas y semánticas que determinan que algo es correcto o no para un lenguaje en particular.

Por ejemplo, si yo escribo 

```
def main():
    print("Hello world!")
```

Para cualquier persona que conoce el lenguaje Python va saber que estoy haciendo un programa que imprime el clásico Hello World. Después como ejecuto ese programa y qué hace ese programa intermedio (el compilador o el intérprete), es una cuestión propia del otro programa, no del lenguaje Python como tal. Es decir, que porque usualmente Python sea interpretado por el programa CPython, el cual es un programa escrito en C que traduce la sintaxis y semántica de Python a C, no significa que alguien el dia de mañana no pueda hacer un compilador de Python, es decir, bajar directamente a código Assembler. 

## ¿Qué es un compilador?

La compilación es emitir código en otro lenguaje. Normalmente asociamos la compilación a pasar de un lenguaje como C, Rust o Go, a código Assembly. Un compilador entonces, es el programa que realiza esta tarea.

## ¿Qué es un intérprete?

Un interpréte, a diferencia de un compilador, si bien pasa por una, valga la redundancia, interpretación intermedia en un lenguaje (otro lenguaje distinto al que queremos interpretar o incluso el mismo lenguaje) no produce código en otro lenguaje, no hay una traducción como tal a otro lenguaje. La única traducción existente es entre lenguaje a interpretar -> lenguaje de implementación, y luego el lenguaje de implementación emite la salida correspondiente a la entrada.

Por ejemplo si yo tuviera un compilador de Python, la función main que imprime el "Hello world!" va a traducirlo a lenguaje Assembler por decir alguno. Pero en cambio un interprete de Python, al ejecutar esa linea y eventualmente invocar a esa función, va a ejecutar el código, y producir la salida que todos esperamos: ver el "Hello world!" en la terminal!

## La montañita

La montañita es el proceso de transformar un programa escrito en un lenguaje en particular. La idea es que el recorrido de la montañita depende exclusivamente de la implementación del intérprete/compilador (o incluso de la arquitectura de la computadora) pero que el resultado final sea siempre el mismo. Obviamente la performance de un intérprete de Scheme implementado en C que de un intérprete de Scheme implementado en Python, pero el resultado es el mismo.

![Montañita](imagenes/montañita.png)

Los nodos de la montañita son los resultados que crean las fases que comparten tanto un intérprete como un compilador. Por ejemplo, el resultado del **scanner** son los _tokens_.

Luego los documentos (los rombos que se ven al inicio de la montaña en altura) a distintos anchos es código escrito que puede ser ejecutado.

Por ejemplo, en un GCC pasa por el scanner, parser, pasa por las optimizaciones y finalmente otorga machine code (va por el camino más largo).

Luego en el caso de Python, pasa por los scanners, parser y optimiza el código, y en vez de generar código máquina, genera ByteCode, que es un especie de código máquina pero que va ser ejecutado por una VM, otorgando directamente el resultado de las expresiones ingresadas, sin otorgar una traducción como tal a otro lenguaje (por lo cual no es un compilador!).

Otro caso de la montañita es la **transpiración**. El ejemplo perfecto es TypeScript, que si bien ejecuta ciertas verificaciones al lenguaje "posta" que sería JavaScript, la abstracción sigue estando al mismo nivel, por lo cual se dice que no está ni compilando ni transpirando el código fuente, lo está _transpirando_. Luego este código JavaScript es el que es ejecutado.

Finalmente el último caso, es el intérprete cotidiano que alguien haría, que vendría a ser un punto intermedio del ejemplo de Python, en el cual no hay una fase de optimización, sino que directamente se ejecuta sobre el lenguaje de implementación. Ejemplos de lenguajes que funcionarían perfectamente para esta aplicación es si queremos hacer un intérprete de Markdown, HTML o LaTex.

## Fases de un intérprete

### Scanning

Consiste en escanear el stream de caracteres que está escrito en el código fuente del lenguaje a interpretar. Consiste en el análisis léxico de las palabras ingresadas, es decir, reconocer las palabras como de qué tipo son => diferenciar palabras claves, de strings, de números, de operadores. Los _tokens_ son las "palabras" que conforman a un programa. Algunos tokens son simplemente un caracter (*, =, >); otros, son conformado por una serie de caracteres (>=, == o un string como "Hello world!").

La gramática lexica es entonces la que determina las reglas cómo los caracteres son agrupados en tokens.

Las cosas que tiene que hacer un scanner son:

- Agrupar los caracteres en **lexemas**: la secuencia más pequeña que pueda signficiar algo
- Agregarle a ese lexema su información relevante: tengo un **token**!
- Descartar los comentarios y espacios
- Encontrar los caracteres inválidos

Un token está formado por su lexema, el tipo de token que es y su literal, en caso de serlo.

Es importante en esta etapa reconocer a los tokens como lo lisa y llanamete son: tokens. Nada tiene que ver el significado que se token va tener luego en mi lenguaje; es decir, sería erroneo decir que un token es de tipo NEG si es un '!', ese significado se le da en otra etapa del intérprete/compilador. 

Para ejemplificar un poco más esto, el lexema vendría a ser el AND o && que luego finalmente el literal va resolver a la operación lógica AND.

Al momento de agrupar en tokens, en muchos casos, es importante saber cual es el caracter siguiente sin consumirlo, para saber realmente cuál es el token al que resuelve mi lexema. Por ejemplo si encuentro un '>' es importante saber si luego tengo un '=', formando realmetne el token '>='.

Los syntax errors son errores propios de la etapa del scanning. Ejemplos de ellos son por ejemplo dejar cadenas sin terminar.

El hecho de si un token es case sensitive es únicamente dependiente del diseño del lenguaje. Idealmente esto debería mantenerse en el caso de los identificadores, para que el diseño sea consistente.

### Parsing

Ya que ya tenemos una lista de tokens que conforman nuestro programa, es importante reconocer cómo se relacionan entre sí, o en otras palabras, cómo se agrupan.

Ahora pasamos del léxico a la sintaxis: agrupar palabras (_tokens_) en oraciones (_palabras_) válidas.

Por ejemplo algo que no es válido es hacer en Scheme algo del estilo (+ 2), siend que necesariamente un + debería tener dos operandos que resuelvan a literales de tipo Number.

Una grámatica formal es agarrar un conjunto de piezas atómicas y la determina su alfabeto.

| **Terminology**          | **Lexical grammar** | **Syntactic grammar** |
|--------------------------|---------------------|-----------------------|
| The "alphabet" is...     | Characters          | Tokens                |
| A "string" is            | Lexeme or token     | Expression            |
| It's implemented by the  | Scanner             | Parser                |

Backus-Naur From es una manera de describir la grámatica (sintáctica) de un lenguaje de programación. Con esta notación vamos a poder formar expresiones válidas para nuestro lenguaje.

```
Expression ->   literal       
                | unary
                | binary
                | grouping;
                
literal  ->  NUMBER | STRING | true | false | nil ;
grouping ->  "(" expression ")" ;
unary    ->  ( "-" | "!" ) expression ;
binary   ->  expression operator expression ;

operator -> "==" | "!=" | "<" | "<=" | ">" | ">=" |
            "+" | "-" | "*" | "/" ;
```

Aclaración acá: los operadores realmente son tokens no los lexemas como están escritos arriba, pero es para una cuestión de claridad al leer las reglas productivas.

Cada una de estas lineas es una regla productiva, y son llamadas así porque producen cadenas en la grámatica.

Cada producción tiene su **head** -su nombre- y un **body** que describe lo que genera. El cuerpo es simplemente una lista de simbolos. Existen dos tipos de simbolos:

- Un **terminal** es una letra del alfabeto gramático. Ellos resuelven directamente, y a groso modo, son los literales, ya que no conducen a más "movimientos" en las reglas productivas.

- Un **nonterminal** Es una referencia a otra regla productiva en la gramática. Significa que tenes que "ejecutar" esa regla productiva anidada e insertar lo que produce en la regla productiva original. De esta forma, la gramática va teniendo el sentido de algo compuesto.

Viendo la naturaleza jerárquica y recursiva utilizamos árboles para guardar las expresiones. Se llaman **AST (Abstract Syntax Tree)**. Necesitamos un tipo de nodo para cada tipo de expresión (unaria, binaria, etc) y después el trabajo del parser va a ser saber qué árbol instanciar y cómo.

Por ejemplo la expresión '1 + 2 * 3 - 4', se transforma al árbol del item A, y se va a ir resolviendo a sí mismo en la que van avanzando los items

![Ejemplo de AST](imagenes/ejemplo-ast.png)

Es importante a la hora de diseñar un intérprete ser específicos con el diseño, para que no haya comportamiento no definido, como podría ser el orden en el que se recorre un diccionario.

### Ejecución

#### Evaluar expresiones

Evaluar una expresión es reducirla al valor que produce. Una expresión literal devuelve el valor que tiene guardado.

Al momento de evaluar expresiones booleanas, va depender de cómo está diseñado el lenguaje al cual le estamos creando un intérprete. En la mayoría de los casos lo que se hace es que los distintos tipos de datos resuelven a un booleano: se habla de si la expresion es _truthy_. Por ejemplo en Python, normalmente los valores default evaluan a False y los que no son los default evaluan a True. Ejemplos:

```
[] -> False
"" -> False
0  -> False
```

En el caso particular de Scheme, lo único que evalua a false es el literal _#f_, luego el resto evaluan a True.

## Estado

Las expresiones son maneras de producir valores. AHora es importante manipular la información que producen.

Los **statements** usan las expresiones para modificar el mundo a su alrededor: guardar el valor de una variable, leer input, controlar el flujo del programa, etc. **En vez de producir valores, producen efectos.**

Hay lugares donde se espera una expresión y lugares donde se espera un statement. Por ejemplo un print en Python siempre espera una expresión, de pasarle un statement va printear None pues un statement no evalua a nada.

Una **función** es algo híbrido: **puede reducirse a un valor** (el valor que devuelve) y **puede producir efectos** (lo que sea que ejecute el cuerpo).

Si llamo a una función y no hago nada con el valor que devuelve, solo me está importando su efecto, _usandolo plenamente como un statement_. En el caso de que asigne a una variable el valor del statement, entonces también me está importando lo que _produce_, el valor al que resuelve.

El estado es un conjunto de **bindings** (asociación entre variables y valores, un diccionario) se guardan en un **entorno**.

Cada vez que nos crucemos una declaración agregamos una entrada a nuestra tabla y cada vez que referenciemos una variables, vamos a buscar su valor.

El **scope** es la región donde residen los bindings, en el código del usuario. Osea, es un **atributo léxico**.

Es con nuestros entronos que vamos a implementar el scoping de nuestro lenguaje.

```
var y = 1;

{
    var x = 1;
    var y = 2;
}

print x; # falla, nunca la defini en este scope
print y; sigue siendo 1 en este scope
```

**Por cada scope que tenga, voy a crear un entorno distinto**. Si intento acceder a una variable afuera de su scope, falla. Y si modifico una varaible dentro de un scope, afuera de él debería manterse igual.

Cada scope tiene que tener **una referencia a quien lo incluyó, su enclosing** (su entorno padre, por decirlo así).

Esto tiene forma de árbol, ya que tengo el scope global una raíz sin padre, y de ahí en adelante cada uno va referenciando para arriba a su enclosing.

Cada vez que entro a un bloque, creo un scope nuevo. Al referenciar una variable, me fijo si existe en mi scope y si no existe, me fijo en el enclosing recursivamente hasta llegar al scope global, la raíz de mi árbol.

## Control de flujo

Hay dos tipos de control de flujo:

- **Condicionales**: decido hacer una cosa u otra
- **Bucles**: ejecutar muchas veces la misma idea.

Los ifs, else, else if son **statements**, producen un efecto, no un valor.

El concepto de **corto circuito** consiste en que si tenemos una operación lógica AND, si la expresión de la izquierda (la primera de ellas) evalua a False, directamente cortamos y no ejecutamos la segunda condición pues ya sabemos que ese AND va a evaluar a False. En el caso del OR, es al contrario, si ya sabemos que la operación de la izquierda es True, ni miramos la condición de la derecha pues eso va a evaluar a True sin importar si lo que sigue es False.

Implementar un while es sencillo, cada vez que la condición evalua a True, ejecutamos el cuerpo del statement.

En el for es medio lo mismo pero hay tres bloques dentro del for como tal, que vendría a ser (inicializacion; condición; incremento)

```
for (int i = 0; i < 10; i++) {
    print i;
}

# es equivalente a 

var x = 0;
while (x < 10) {
    print i;
    x = x + 1;
}
```

## Funciones

Vamos a agregar un par de cosas:

- Statement: **Declaraciones**
- Expresión: **Llamadas** 
- Statement: **Return**

Dentro de las funciones funcionan las variables propias de ella, pero no fuera de ellas. Tiene su propio scope.

Si las funciones son **ciudadanos de primera clase** significa que pueden ser pasadas por argumento, pueden ser devueltas por funciones, pueden ser asignadas a variables.

En la mayoria de los lenguajes el namespace para funciones y variables es compartido, por lo cual no pueden existir funciones y variables que convivan con el mismo nombre. En otros, como en Common Lisp, los namespaces están completamente separados, por lo cual es totalmente válido tener una función con el mismo nombre que una variable, habiendo una distinción de cómo se invoca a cada una de ellas.

```
* (defun three () 3)
* (setf three "TRES")
"TRES"
* (print three)
"TRES"
* (print (three))
3
```

En términos sintácticos, una declaración de función es: el **nombre**, los **parámetros** y el **cuerpo**.

Deberíamos tener un entorno por cada vez que se invoca a la función, no debería ser el entorno parte de la función en sí.

El **closure** es el entorno que encierra la _declaración_ de una función: el scope que la encerró al declararla. **Lo que pase después de la declaración no tiene que afectarle**.

!!! BUG DE CLASE

El bug que vimos en clase basicamente pasaba porque el closure de la función seguía mutando post declaración, porque Fede estaba usando dicts comunes de Python y no un FrozenDict o alguna estructura similar que no siga mutando luego de ser declarado.

**Al llamar a una función se instancia un nuevo entorno**, cuyo enclosing es el closure de la función.

En la grámatica (el parser) estamos en búsqueda de algo seguido de argumentos entre parentesis. Después en la ejecución, tenemos que llamar a ese algo con algunos chequeos:

- Tenemos que asegurarnos de que ese algo sea llamable.
- Tenemos que asegurarnos de que estemos llamando con la aridad correcta (es sumable la verificación que los argumentos se llamen de forma distinta).

**Un scope es un conjunto de bindings**, no un bloque. Cada vez que yo declaro una nueva variable, se arma un nuevo scope a partir de ahí.

```
{
    var a = "A";
    # aca hay un scope: { a: "A" }
    
    var b = "B";
    # acá hay otro! { a: "A", b: "B" }
}
```

### Repaso

El **scanner** tiene de responsabilidad el **léxico**, el vocabulario. 

Después queremos saber cómo se combinan esas partes para generar oraciones válidas.

El **parser** tiene la respondabilidad de la **sintaxis**, encontrar la estructura de nuestro léxico.

Entre el parser y el interpreter tenemos una esfera más: **la semántica**.

Buscar **el significado** de lo que el programador quiso hacer.

Es **acá** donde podemos resolver nuestro scope estático: en el **análisis semántico**.

¿Qué hacemos acá?

- Hacer chequeo de tipos en lenguaje de tipado estático
- Detectar algunos errores que no dependan de la ejecución
    - No usar variables definidas
    - Chequear partes del control flow no ejecutadas
- Optimizaciones en el AST para ejecutarlo de manera más eficiente
- **Resolver el scope estático**: No tiene sentido delegarle al runtime que resuelva 100 veces una variable en el mismo bucle si ya sabemos que siempre resuelve a lo mismo.

Respecto al último punto, nos guardamos a cuantos saltos de "scope" están las variables al momento de llamarlas.

```
{ var x = 3; print x;}
// la variable está a cero saltos -> { x: 0}

{ var y = 3; { print y; } }
// la variable está a un salto -> { y: 1}

var z = 3; print z;
// la variable está en el entorno global, no la resuelvo! -> { }
```

## Caso de Estudio - LISP

El **paradigma declarativo** se propone preocuparse por el qué de las cosas: encontrar una interfaz en donde se hable más del resultado final esperado que del proceso en sí. Un ejemplo clásico es SQL: vos no especifás como se hace cada $JOIN$, directamente pedís el resultado final.

Otros ejemplos son map, reduce, etc.

El uso de un paradigma también depende del problema que se quiere resolver. Hay problemas que se van a resolver más naturalmente con el paradigma declarativo, otros con el paradigma imperativo.

La programación funcional está arraigada en la idea de la pureza: todo se compone de funciones, que no son más que **entrada -> transformación -> salida**.

La misma entrada siempre va a producir la misma salida. **No hay lugar para producir efectos**: no hay lugar para los statements, solo para las expresiones.

En LISP, todo es una S-Expression: una "expresión simbólica".
- Los **átomos**: un valor irreducible.
- Las **listas**: una secuencia reducible.

Todo devuelve un valor!

Las funciones no mutan lo pasado por param, porque justamente:

1. No hay lugar para producir efectos.
2. Para la misma entrada voy a tener la misma salida.

### Code as Data

En casi cualquier lenguaje de programación, el código es algo distinto a la data.

En LISP existe el quote que produce el código.

- (+ 1 1) es 2
- (quote (+ 1 1)) es el código que genera (+ 1 1)

- car obtiene el operador de una lista
- cdr obtiene los operandos de una lista
- cons los vuelve a juntar

Hay un vínculo muy fuernte entre las S-Expressions y el AST (del intérprete): **el código se escribe de la misma manera que se representa internamente** => el AST lo forma el mismo input del usuario.

Los ASTs se resuelven de manera post-order. primero los hijos despues el padre, recursivamente.

#### Metaprogramación

Código que se modifica a sí mismo

## Compilando a Bytecode

Un intérprete suele ser lento por el hecho de que primero se debe compilar/interpretar el programa en sí (el intérprete) y luego encima se interpreta/compila el programa que se quiere compilar o interpretar.

Python lo que hace es transformar el código en Pytohn a ByteCode, que es una representación intermedia. Y luego se ejecuta el Bytecode en una máquina virtual implementada en C (en CPython que es el canónico).

El **bootstraping** consiste en que un propio lenguaje es compilado por el mismo lenguaje. Por ejemplo gcc está programado en C, a grandes rasgos lo que sucede es:

- Se implementa C en Assembly.
- Se programa la v1 de un compilador de C en C.
- Con el compilador de assembly se genera el binario de esa v1.
- Con esa v1 ejecutable, ya se pueden ir compilando las siguientes versiones.

Mientras más lejos de la CPU estoy, más lenta es la implementación.

A diferencia del intérprete, el compilador va emitir código en una representación intermedia. Una IR es el espacio intermedio entre el código del usuario y la ejecución final, siendo la IR lo que el usuario quiere expresar.

Idealmente, está IR no está ni fuertemente acoplado al origen (nuestro código objetivo) ni fuertemente acoplado al destino (el código anfitrión).

Lo único que quiero preservar es lo que el usuario quiso expresar. Si yo encuentro un programa que semánticamente signifique lo mismo que el del usuario, es más rápido, nada me impide usarlo.

En una esquina tenemos nuestros AST (portatil: cualquiera con mi código Python, en el caso de Plox, puede ejecutarlo). En la otra punta tenemos el código máquina (no portatil: depende de la arquitectura de la PC).

Bytecode es parecido a assembly. Es un **conjunto denso de instrucciones binarias**, secuencial. Tiene poco overhead. Es un **instrucction set para una arquitectura de fantasía**. Pero ojo, como esa arquitectura no existe, tambien vamos a tener que implementarle una máquina que la ejecute, **una máquina virtual, para la arquitectura ideal**. Donde sea que corra esa VM, vamos a poder ejecutar nuestro código.

![Compiler pipes](imagenes/compiler-pipes.png)

Ahora no solo tenemos que parsear los tokens para darles estructuras, también tenemos que emitir las instrucciones que generan (responsabilidades del Compiler).

![Compiler vs Interpreter](imagenes/compiler-interpreter-simil.png)

Una instrucción tiene un formato. Como mínimo, tenemos que saber **qué tipo de operación es**. La instrucción comineza con un byte: el OpCode.

Después de eso, solamente quedan los **operandos de la instrucción**. Para no acoplarle tantos bytes encima, todas las constantes las guardamos en un array de constantes. Si tiene operandos, el siguiente byte es el indice del operando sobre el pool de constantes.

Usamos un **chunk** para almacenar una **porción entera de bytecode**: las instrucciones y el pool de constantes. Un chunk no es un programa entero, pero tampoco es solamente una línea de código.

**Es común que una implementación tenga múltiples representaciones intermedias**: hay compiladores que lo hacen en múltiples pasadas, para hacer uso del contexto entero del programa ya parseado y optimizar con eso el código a generar. Van de tokens a AST, analizan el AST y de AST a bytecode.

### Pratt Parser

Se implemente al algoritmo **Vaughan Pratt’s top-down operator precedence parsing**.

Frente a las ideas imperativas de antes, un Pratt parser es más declarativo: se basa en matchear las reglas contra una tabla de funciones.

La idea principal es tener una tabla donde almaceno como cada tipo de token mapea a sus funciones de parseo y las precedencias que utilizan, según el tipo de operador

```
expression     → literal | unary | binary | grouping ;
literal        → NUMBER ;
unary          → "-" expression ;
grouping       → "(" expression ")" ;
binary         → expression operator expression ;
operator       → ( "+"  | "-" | "*" | "/" ) ;

class Precedence(Enum):
   # de menor a mayor precedencia
   PREC_NONE = 0
   PREC_TERM = 1  # +, -
   PREC_FACTOR = 2  # *, /
   PREC_UNARY = 3  # -
   PREC_PRIMARY = 4  # (expr), number
```

La ejecución es lo que venimos haciendo: un while True con un switch gigante

- Tengo un puntero a la instrucción a ejecutar
- La consumo y me fijo que tipo de instrucción es
- Ejecuto la lógica correspondiente
- Continuo el bucle

Básicamente es tener el chunk cargado en memoria, el instruction pointer y el stack, e ir guardando los resultados en el stack para luego ir poppeando para eventualmente volver a consumir eso.

## Optimizaciones

Hay que enfocarse en qué es lo que queremos mejorar (performance, portabilidad, etc). Hay que apuntar siempre a optimizar en donde tengamos un cuello de botella, no vale la pena perderse en lugares de poco impacto.

Y si implementamos optimizaciones, siempre tenemos que ver que los tests sigan pasando.

El mejor lugar donde se puede aplicar una optimización es en nivel de abstracción más alto posible. Una optimización en el AST es más potente que sacar una linea en el bytecode.

También hay que ver que las optimizaciones sean idénticas en runtime al resultado del programa original. Por ejemplo si pasamos de `a/x + b/x` a `(a+b)/x`, el segundo caso podría generar un overflow.

### Optimizaciones típicas

- Constant Folding

Con esta técnica se convierten múltiples constantes en una sola, siempre manteniendo el valor correcto.

Por ejemplo si tengo '0 * X' siempre va a resolver a 0, sin importar lo que valga X, por lo cual si X no lo vuelvo a utilizar no tiene sentido guardar su valor como tal.

- Strength Reduction

Para algunos casos

Por ejemplo 'x+x' es más barato que 'x*2', 'x*x' es más barato que 'x**2'.

Si una función siempre recibe los mismos parametros? se puede hacer algo parecido a estos últimos dos? se puede! se debería notar la diferencia porque es un registro menos que tenes que updatear y demás

tiene sentido esto en interpretes? o solo en compiladores? capaz en interpretes lo único que haces es ver quien ejecuta algo antes, y en suma total de tiempo de ejecución es lo mismo.

- Loop Unrolling

Hay lugares en los que capaz es más costoso los saltos de cada iteración que en el cuerpo en sí. Ejemplo:

```
for (int x = 0; x < 100; x++) {
    printf("%d", x)
}

for (int x = 0; x < 100; x += 5) {
    printf("%d", x)
    printf("%d", x + 1)
    printf("%d", x + 2)
    printf("%d", x + 3)
    printf("%d", x + 4)
}
```

Las optimizaciones en sí se realizan sobre Assembly en el caso de GCC por ejemplo, no es una transpiración hacia sí mismo.

- Code Hoisting

Si tenemos un código constante dentro de un bucle, podemos resolverlo antes del loop y no resolverlo en cada iteración. Ejemplo:

```
for (int i = 0; i < 400; i++) {
    arr[i] = x*y;
}
```

Siendo x*y el resultado de multiplicar dos variables/constantes declaradas previamente, lo lógico es primero calcular el producto de esa multiplicación, y luego asignar ese valor directamente a cada posición del arreglo.

- Function Inlining

Frente a funciones pequeñas, podemos directamente substituir su cuerpo dentro del código donde se llama y ahorramos el overhead de setupear parámetros e instanciar la función.

- Dead Code Elimination

Si hay código muerto en el código simplemente lo quitamos y ya.

### Dudas

aridad que no da: error de parseo

funciones que reciben más menos parametros depende del lenguaje pero son de parseo.

si tengo un 1 + "hola": se quema en runtime, para el parsing como tal es válido.

si tengo operadores distintos puedo quemarlo antes.

reglas productivas las puedo cambiar!
