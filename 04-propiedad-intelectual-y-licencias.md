---
titulo: "Propiedad intelectual y licencias de software"
curso: "Ética y sociedad de la computación"
posicion: "Capítulo 04 de 12"
url: https://aaramirez.github.io/etica-de-la-computacion/04-propiedad-intelectual-y-licencias.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Propiedad intelectual y licencias de software

*Antes de una ronda de inversión, Adriana Castillo, la directora de tecnología de Reparto Ejemplo, pide un inventario de lo que la app usa y de bajo qué condiciones. El inventario trae una sorpresa: el generador de recibos en PDF del servidor usa Ghostscript, que se distribuye bajo una licencia de red (la AGPL-3.0, *GNU Affero General Public License*, licencia pública general Affero de GNU), y la app de repartidores incluye una biblioteca de códigos de barras bajo GPL-3.0 (*GNU General Public License*, licencia pública general de GNU). Nadie las eligió pensando en la licencia; alguien las instaló porque funcionaban. Este capítulo explica qué protege la ley sobre el código, por qué se puede compartir y bajo qué condiciones, y cómo leer una licencia antes de depender de ella.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/etica-de-la-computacion/04-propiedad-intelectual-y-licencias.html.

El material de Computación está en proceso de curado: puede tener errores.

## Derechos de autor sobre el código: qué protegen y qué no

El [capítulo 3](https://aaramirez.github.io/etica-de-la-computacion/03-etica-profesional.html) incluyó entre los principios de la ACM (*Association for Computing Machinery*, asociación de maquinaria computacional) el 1.5: respetar el trabajo necesario para producir ideas, programas y obras. Este capítulo es esa idea con un nombre jurídico, la **propiedad intelectual** (*intellectual property*), y sus consecuencias para quien escribe y usa software. Hay cuatro instrumentos, cada uno con su lógica, que el software usa a la vez.

> **Imagínalo así.** Piensa en un libro de cocina. La **receta** (qué se hace y en qué orden) la puede usar cualquiera: nadie es dueño de «dorar la cebolla antes de agregar el arroz». Lo que sí tiene dueño es el **texto** con que esa autora la cuenta, y la fotografía del plato. Cocinar su receta es libre; fotocopiar su libro, no. El software funciona igual: la idea de «dividir una cuenta entre amigos» es de todos; el texto de tu programa que la implementa es tuyo.

Los **derechos de autor** (*copyright*) protegen **obras originales**, y en casi todo el mundo el programa de computador se trata como una **obra literaria**: lo dicen dos tratados posteriores al Convenio de Berna (1886), que es la base de esos derechos pero no menciona el software: el acuerdo ADPIC (*TRIPS*, aspectos de los derechos de propiedad intelectual relacionados con el comercio) de la Organización Mundial del Comercio (artículo 10.1, 1994) y el Tratado sobre Derecho de Autor de la OMPI (*WIPO*, Organización Mundial de la Propiedad Intelectual; artículo 4, 1996) protegen los programas como obras literarias en el sentido de Berna. Tres rasgos importan:

- **Nacen solos.** Al escribir y fijar el código ya tienes los derechos; no hace falta registro ni el símbolo ©. Registrarlos ayuda a probarlos y, en algunos países, a reclamar.
- **Protegen la expresión, no la idea.** La ley de Estados Unidos (17 U.S.C. §102(b)) excluye de la protección «cualquier idea, procedimiento, proceso, sistema, método de operación, concepto o principio». La Directiva europea 2009/24/CE sobre programas de computador dice lo mismo: protege la expresión de un programa en cualquier forma, no las ideas y principios que subyacen a cualquiera de sus elementos. Por eso cualquiera puede escribir otro programa que haga lo mismo, mientras no copie el texto.
- **Duran décadas.** El mínimo de Berna es la vida de la autora más 50 años; Estados Unidos y la Unión Europea usan 70. Para obras hechas por empresas, plazos propios.

Una consecuencia directa: el pago al repartidor de Reparto Ejemplo (1,80 USD base más 0,45 USD por kilómetro) es una **idea** que nadie puede monopolizar con derechos de autor; las 40 líneas que la calculan en el servidor son **expresión**, y copiarlas sin permiso sí infringe. En medio hay zonas grises: cuando una forma de escribir algo es la única razonable (la doctrina de la **fusión**, *merger*) o es la que impone el entorno (*scènes à faire*, en francés, «escenas obligadas»), tampoco se protege.

*Diagrama: **Idea y expresión.** De izquierda a derecha, qué tan protegible es cada cosa por derechos de autor. A la izquierda, lo que nadie puede monopolizar: la idea (dividir una cuenta), el algoritmo, el método de pago al repartidor, los formatos de archivo y los lenguajes de programación (la Corte de Justicia de la Unión Europea lo confirmó en el caso SAS Institute contra World Programming, 2012). Al centro, la zona gris: interfaces y nombres de funciones. A la derecha, lo que sí protege: el texto del código fuente y objeto, la documentación y los elementos gráficos.* ([ver el diagrama](https://aaramirez.github.io/etica-de-la-computacion/04-propiedad-intelectual-y-licencias.html#04-diagrama-1))

La licencia entra ahí. Si el código es tuyo, nadie más puede copiarlo, modificarlo ni distribuirlo sin tu permiso, y el permiso es una **licencia** (*license*): un contrato en que defines qué pueden hacer otros y bajo qué condiciones. Sin licencia, el valor por omisión es «todos los derechos reservados»: GitHub lo dice así en su documentación, sin licencia las leyes de derechos de autor aplican por defecto, es decir, que nadie puede reproducir, distribuir ni crear obras derivadas de tu código. Es el error más común de quien comparte código en internet: creer que «público» quiere decir «libre».

## Patentes de software y el debate sobre su existencia

Una **patente** (*patent*) da a quien la obtiene el derecho exclusivo, por unos 20 años desde la solicitud, de impedir que otros fabriquen, usen o vendan una **invención**. A diferencia del derecho de autor, no nace sola: se solicita, la examina una oficina y se concede si la invención es nueva, implica una actividad inventiva (no obvia) y tiene aplicación industrial. A cambio, la solicitud se publica y la invención queda descrita para todos.

El software pone a prueba esa lógica. ¿Un método de ordenar números es una invención o una operación matemática? Los sistemas jurídicos responden de modos distintos:

- **Estados Unidos** no excluye el software por principio, pero la Corte Suprema ha ido fijando límites: las ideas abstractas no son patentables. En *Alice Corp. contra CLS Bank* (2014), la Corte, por unanimidad, dijo que implementar una idea abstracta (la liquidación con intermediario) en un computador genérico no la vuelve patentable, y fijó una prueba de dos pasos que desde entonces anuló muchas patentes de software.
- **Europa** excluye por texto los «programas de ordenador *como tales*» (Convenio sobre la Patente Europea, artículo 52). En la práctica se conceden patentes de invenciones con efecto técnico que usan software. En 2005, el Parlamento Europeo rechazó una directiva que habría armonizado la patentabilidad de las «invenciones implementadas en ordenador»: 648 votos a favor de rechazarla, 14 en contra y 18 abstenciones.
- **Otros países de la región** tienen reglas propias, a menudo con exclusiones parecidas a las europeas.

El debate es de fondo. Quienes defienden las patentes de software dicen que financian la investigación y protegen a las pequeñas empresas. Quienes se oponen dicen que el software se construye sobre ideas ajenas, que las patentes de «obviedades» sirven a las empresas que solo las usan para demandar, los llamados **troles de patentes** (*patent trolls*), y que el derecho de autor ya protege lo que merece protección. Ambas posiciones tienen argumentos serios; tu empresa debe saber en qué jurisdicción opera.

La práctica para un equipo es sobria: pregunta a la persona abogada de la empresa antes de lanzar algo cuya novedad sea técnica y valiosa, no copies un método descrito en una patente vigente y recuerda que una patente solo vale en el país donde se concedió.

## Secretos comerciales, marcas e ingeniería inversa

Un **secreto comercial** (*trade secret*) es información valiosa precisamente porque no se conoce y que su dueño protege con medidas razonables. No hay registro ni plazo: dura mientras siga secreta. El algoritmo con que Reparto Ejemplo asigna pedidos a repartidores, que ninguna patente cubre y ningún derecho de autor impide reimplementar, vale porque no es público. Su protección es contractual y práctica: confidencialidad y control de acceso. La ley castiga el robo (Directiva 2016/943 en la Unión Europea; Ley de Secretos Comerciales de 2016 en Estados Unidos), pero no impide que otra empresa llegue sola al mismo resultado.

Aquí aparece la **ingeniería inversa** (*reverse engineering*): estudiar un producto terminado, por ejemplo desensamblar un programa, para entender cómo funciona. En general es lícita cuando se obtuvo el producto legítimamente, pero los contratos pueden restringirla y las leyes que protegen las medidas tecnológicas (ver más abajo) añaden límites. Dos reglas lo ilustran. En Estados Unidos, en *Sega contra Accolade* (1992), un tribunal de apelaciones concluyó que desensamblar código para acceder a lo necesario para hacer juegos compatibles puede ser uso justo. En la Unión Europea, la Directiva de programas de computador (artículo 6) permite la **descompilación** (*decompilation*) cuando es indispensable para lograr la **interoperabilidad** (*interoperability*, que dos programas trabajen juntos) con otro programa, y con límites: no para competir copiando.

La **marca** (*trademark*) protege otra cosa: lo que distingue a un producto en el mercado, su nombre, su logo, un eslogan. Su fin no es premiar un esfuerzo creativo sino evitar la confusión de quien compra. Importa al software libre más de lo que parece: el código de Firefox se puede copiar y modificar, pero la marca «Firefox» y su logo tienen política propia, y por eso existen versiones del navegador que cambiaron de nombre al modificarlo. «Reparto Ejemplo» es una marca de la empresa; quien copie su código libre bajo una licencia permisiva no puede por eso llamar a su app igual.

*Diagrama: **Cuatro instrumentos, cuatro lógicas.** Una tabla con una columna por instrumento: derechos de autor, patentes, secretos comerciales y marcas. En las filas: qué protege, cómo se obtiene, cuánto dura y un ejemplo de la app de Reparto Ejemplo. El software suele usar los cuatro a la vez: el código está protegido por derechos de autor; un método técnico, quizá por una patente; el algoritmo de asignación, como secreto; y el nombre, como marca.* ([ver el diagrama](https://aaramirez.github.io/etica-de-la-computacion/04-propiedad-intelectual-y-licencias.html#04-diagrama-2))

## Oracle contra Google (2021): ¿se puede proteger una API?

Una **API** (*Application Programming Interface*, interfaz de programación de aplicaciones) es el conjunto de nombres, formas y reglas con que un programa pide cosas a otro: el nombre de una función, los datos que recibe y lo que devuelve. Cuando la app de repartidores llama a la función que calcula una ruta, usa una API. La pregunta jurídica es si esa **interfaz**, aparte de la **implementación** que hace el trabajo, tiene derechos de autor.

El caso más famoso de la historia del software lo planteó así. Cuando Google construyó Android, quiso que los millones de programadores que conocían el lenguaje Java pudieran escribir aplicaciones sin aprender otra cosa. Para ello copió unas 11.500 líneas de la **declaración** de la API de Java SE, propiedad de Oracle: nombres, firmas y organización de paquetes y clases, no el código que hace el trabajo, que escribió por su cuenta. Oracle demandó en 2010. En 2012 un juez federal consideró que la API no era protegible; en 2014 el tribunal de apelaciones especializado en patentes lo revocó (sí es protegible); en 2016 un jurado concluyó que había uso justo; en 2018 el tribunal de apelaciones lo revocó de nuevo.

*Diagrama: **Once años de litigio.** Una línea de tiempo de 2010 a 2021 con los seis hitos: la demanda de Oracle (2010), la sentencia de primera instancia, a favor de Google (2012), la revocación (2014), el veredicto del jurado, uso justo (2016), la segunda revocación (2018) y el fallo de la Corte Suprema (5 de abril de 2021), que da la razón a Google por seis votos contra dos. Cada flecha lleva quién gana ese tramo.* ([ver el diagrama](https://aaramirez.github.io/etica-de-la-computacion/04-propiedad-intelectual-y-licencias.html#04-diagrama-3))

El 5 de abril de 2021 la Corte Suprema de Estados Unidos resolvió, por seis votos contra dos, que lo hecho por Google fue **uso justo** (*fair use*, la doctrina que permite ciertos usos de obras protegidas sin permiso, juzgados caso por caso). Ponderó que el código copiado era unas 11.500 líneas de unos 2,86 millones de líneas de toda la API (el 0,4 %), que Google lo había reutilizado para que los programadores aplicaran lo que ya sabían, y que el propósito era crear una plataforma nueva. Lo que **no** hizo la Corte fue decidir si las API tienen derechos de autor: lo dio por supuesto «para efectos del argumento» y resolvió por el uso justo. La opinión de la mayoría fue de Breyer; los jueces Thomas y Alito disintieron, y Barrett no participó.

Para quien escribe software, el caso deja tres cosas. La interoperabilidad tiene peso: reimplementar una interfaz para que programas existentes sigan funcionando fue un propósito que la Corte consideró favorable. El resultado fue un fallo sobre **hechos** concretos (cantidad, propósito, efecto en el mercado de Oracle) y no una regla general; lo seguro es que una API pública no es un campo libre para copiar. Y la disputa duró más de diez años: lo que para un equipo pequeño sería un riesgo existencial fue, para dos empresas enormes, un costo de litigio. Nada de lo anterior es asesoría legal; sirve para saber qué preguntar.

## Software libre y código abierto: la FSF, la OSI y sus diferencias

Las licencias que siguen nacen de una experiencia concreta. En los años setenta, el software venía con el código y se compartía entre quienes lo usaban; con la llegada del software propietario, se empezó a vender solo el ejecutable con prohibición de copiarlo. En 1983 Richard Stallman, programador del laboratorio de inteligencia artificial del MIT (*Massachusetts Institute of Technology*), anunció el proyecto **GNU** («GNU no es Unix», un juego de palabras recursivo) para escribir un sistema operativo hecho solo de software que los usuarios pudieran estudiar y compartir, y en 1985 fundó la **FSF** (*Free Software Foundation*, Fundación para el Software Libre). La FSF define el **software libre** (*free software*, libre como en «libertad», no «gratis») por **cuatro libertades**: ejecutarlo para cualquier propósito (libertad 0), estudiar cómo funciona y cambiarlo, lo que exige el código fuente (1), redistribuir copias (2) y distribuir copias de tus versiones modificadas (3).

En 1998, tras la decisión de Netscape de publicar el código de su navegador, un grupo de personas (entre ellas Bruce Perens y Eric Raymond) acuñó el término **código abierto** (*open source*) y fundó la **OSI** (*Open Source Initiative*, Iniciativa por el Código Abierto). Quisieron presentar la idea a las empresas con argumentos prácticos, calidad y colaboración, y no con la bandera ética de la libertad. La OSI mantiene la **Definición de Código Abierto** (*Open Source Definition*, OSD), una lista de diez criterios (redistribución libre, código fuente incluido, obras derivadas permitidas, sin discriminación de personas o de usos, entre otros) y aprueba las licencias que los cumplen.

Las dos definiciones coinciden en casi todas las licencias concretas, y el consenso técnico es que casi todo el software libre es código abierto y viceversa. La diferencia es de énfasis: para la FSF, la libertad del usuario es el valor central y tiene una dimensión moral; para la OSI, el desarrollo abierto es una metodología con ventajas prácticas. Una frase de uso común las junta: **FOSS** o **FLOSS** (*free/libre and open source software*, software libre y de código abierto), útil cuando no importa la diferencia. Lo que ni una ni otra significan es «gratis» ni «sin dueño»: el autor conserva sus derechos de autor y concede por licencia lo que decide conceder.

### Práctica (en el navegador): Compara tres licencias en `choosealicense.com`

Entra en `https://choosealicense.com/appendix/`, que lista las licencias más usadas con sus permisos, condiciones y limitaciones, y abre MIT, Apache-2.0 y GPL-3.0. Luego abre `https://spdx.org/licenses/` y busca el **identificador SPDX** (*Software Package Data Exchange*) de cada una: es el código corto, como `MIT` o `Apache-2.0`, que los repositorios y las herramientas usan para nombrar una licencia sin ambigüedad.

1. Para cada licencia anota qué **permite** (uso comercial, modificar, distribuir, uso de patentes) y qué **exige** (aviso de licencia, divulgar el código fuente, indicar cambios).
2. Busca el identificador SPDX de la AGPL-3.0 y de la licencia BSD (*Berkeley Software Distribution*, distribución de software de Berkeley, la universidad donde nació) de dos cláusulas.
3. Abre el repositorio de una biblioteca que uses y localiza su archivo `LICENSE`: ¿coincide su texto con el identificador SPDX que declara?

**Qué observar:** MIT y Apache-2.0 exigen conservar el aviso, y la segunda añade una concesión explícita de patentes y la obligación de indicar los cambios; la GPL-3.0 añade que, si distribuyes el programa, quienes lo reciban deben poder obtener el código fuente bajo la misma licencia. Los identificadores son `MIT`, `Apache-2.0`, `GPL-3.0-only` (o `GPL-3.0-or-later`), `AGPL-3.0-only` (o `-or-later`) y `BSD-2-Clause`. En el repositorio verás el texto que da nombre a la licencia: es lo que vale, no el nombre que le pone un README.

## Licencias permisivas (MIT, Apache, BSD) y con *copyleft* (GPL, AGPL), y su compatibilidad

Las licencias libres y abiertas se ordenan por lo que **exigen a cambio** de conceder los permisos. Las **permisivas** (*permissive*) piden poco: conservar el aviso de derechos de autor y el texto de la licencia. Las de ***copyleft*** («izquierdo de autor», un juego con *copyright*) usan los derechos de autor para exigir que **las obras derivadas** se compartan con las mismas libertades. El copyleft es un candado puesto al revés: en lugar de impedir que otros usen la obra, impide que otros la vuelvan cerrada.

Esto sucede en la mezcla de código de Reparto Ejemplo. Estas son las dependencias del inventario de Adriana, con su licencia verificada en el repositorio de cada proyecto:

| Dependencia | Para qué se usa | Licencia | Tipo |
|---|---|---|---|
| `react` | La interfaz web (panel de restaurantes y app de clientes) | MIT | Permisiva |
| `leaflet` | Los mapas del seguimiento del pedido | BSD-2-Clause | Permisiva |
| `express` | El servidor de la API en Node.js | MIT | Permisiva |
| Apache Kafka | La mensajería entre servicios | Apache-2.0 | Permisiva, con patentes |
| PostgreSQL | La base de datos de pedidos y pagos | Licencia PostgreSQL | Permisiva |
| `osrm-backend` | El cálculo de rutas | BSD-2-Clause | Permisiva |
| Ghostscript | Genera en el servidor los recibos en PDF | AGPL-3.0 (o licencia comercial de Artifex) | Copyleft de red |
| Una biblioteca de lectura de códigos de barras | Dentro de la app móvil de repartidores | GPL-3.0 | Copyleft fuerte |

Las seis primeras piden conservar avisos, y Kafka, una de las seis, añade tres cosas bajo Apache-2.0. Debes incluir el aviso de licencia y el archivo `NOTICE` (los avisos de atribución que el proyecto pide conservar) e indicar los cambios que hagas. La licencia no te da permiso de usar las marcas del autor. Y recibes una concesión expresa de las **patentes** que el autor tenga sobre lo licenciado. Las dos últimas filas son otra cosa.

*Diagrama: **El espectro de las licencias.** Cuatro familias de izquierda a derecha según lo que exigen: dominio público y permisivas (avisar), de copyleft débil como la LGPL (*Lesser GPL*, GPL menor) y la MPL (*Mozilla Public License*, licencia pública de Mozilla) (compartir los cambios hechos a la biblioteca o al archivo), de copyleft fuerte como la GPL (compartir todo el programa derivado cuando se distribuye) y de copyleft de red como la AGPL (también cuando se ofrece como servicio). Debajo de cada familia, las dependencias de Reparto Ejemplo que le corresponden.* ([ver el diagrama](https://aaramirez.github.io/etica-de-la-computacion/04-propiedad-intelectual-y-licencias.html#04-diagrama-4))

**GPL.** Si distribuyes un programa que la contiene o se une a él formando una obra derivada, debes ofrecer el código fuente de **todo** el programa a quienes lo reciban, bajo la misma licencia, con sus cuatro libertades. «Distribuir» es entregar copias: una app en una tienda lo es, y el choque es conocido: en 2011 el reproductor VLC, bajo GPL, salió de la App Store de Apple tras la queja de uno de sus desarrolladores por el conflicto entre la licencia y las condiciones de la tienda. Por eso la biblioteca de códigos de barras GPL-3.0 dentro de la app de repartidores obliga: o se publica la app bajo GPL-3.0, o se saca esa biblioteca, o se la reemplaza por otra de licencia permisiva, o se pide una licencia comercial al titular, si la ofrece. Ejecutar un programa GPL en tu propio servidor, sin entregarlo a nadie, no obliga a publicar nada: la GPL se activa al distribuir. La GPL-3.0 (2007) añadió, entre otras cosas, una cláusula contra la «tivoización»: quien venda un aparato de consumo con software GPL debe dar los medios para instalar versiones modificadas.

**AGPL (2007).** Es la GPL con una cláusula para el mundo del servicio en red. Su sección 13 dice que, si modificas el programa, tu versión debe ofrecer a **todos los usuarios que interactúan con ella por la red** la oportunidad de obtener el código fuente correspondiente. Un servicio web puede ser usado por millones sin que nadie reciba una copia, y la GPL no se activaría; la AGPL cierra ese hueco para el software que se modifica. Ghostscript, en la ruta de generación de recibos del backend de Reparto Ejemplo, es el caso: ofrecido por Artifex bajo AGPL-3.0 o con una licencia comercial. Si se invoca sin modificar como programa aparte desde el servidor, el resto del código no queda cubierto por la AGPL; si se enlaza como biblioteca dentro del mismo programa, o si se modifica y se ofrece por la red, las obligaciones crecen. La frontera entre «programa aparte» y «parte del mismo programa» la define el uso: es lo que la FSF discute con ejemplos, los tribunales no la han resuelto de manera uniforme, y es el tipo de duda que tu equipo jurídico debería responder y no tu intuición.

La **compatibilidad** es la pregunta de si dos códigos con licencias distintas pueden unirse en un mismo programa y qué licencia lleva el resultado. Las reglas básicas, con la salvedad de que cada caso concreto exige leer las licencias y, si el riesgo es alto, consultar:

- Lo **permisivo** (MIT, BSD, PostgreSQL) cabe dentro de casi todo, y el resultado puede ser propietario, con los avisos.
- **Apache-2.0** cabe dentro de la GPL-3.0 y la AGPL-3.0; la FSF y la Fundación Apache lo dicen así. No cabe en la GPL-2.0-only (una versión anterior): la FSF la considera incompatible por las cláusulas de patentes y de indemnización de Apache.
- **GPL-3.0** y **AGPL-3.0** pueden combinarse entre sí (la sección 13 de cada una lo permite), y el resultado lleva los términos de ambas en la parte que le corresponde.
- Una obra con **GPL o AGPL enlazada** no puede publicarse como propietaria. Tu propio código puede seguir bajo MIT o Apache (son compatibles), pero el conjunto que distribuyes debe ir bajo GPL-3.0 (o AGPL-3.0): así lo exige el copyleft.

*Diagrama: **Quién cabe dentro de quién.** Flechas dirigidas «puede incluirse en» entre las licencias: de MIT y BSD hacia Apache-2.0, de Apache-2.0 a GPL-3.0 y de GPL-3.0 a AGPL-3.0. Un nodo aparte, «Propietaria», recibe flechas solo de las permisivas. GPL-2.0-only queda separada: no recibe a Apache-2.0. La figura se lee de las licencias que menos exigen a las que más.* ([ver el diagrama](https://aaramirez.github.io/etica-de-la-computacion/04-propiedad-intelectual-y-licencias.html#04-diagrama-5))

Una forma práctica de ordenarlo es una secuencia de preguntas: ¿tiene licencia? Si no, no se puede usar. Si la tiene, ¿es permisiva o de copyleft? ¿Lo distribuyes o lo ofreces por la red? ¿Va dentro de tu programa o aparte? Cada respuesta cierra un camino o agrega una obligación.

*Diagrama: **¿Puedo usar este código?** Un árbol de decisión de cuatro preguntas. Sin licencia: no, se pide permiso o se elige otro. Con licencia permisiva: sí, conservando avisos. Con copyleft: depende de si lo distribuyes o lo ofreces como servicio y de si va dentro de tu programa o aparte. Cada hoja termina en una acción: avisar, publicar el conjunto bajo la misma licencia, ofrecer el código modificado, o no obligar a nada.* ([ver el diagrama](https://aaramirez.github.io/etica-de-la-computacion/04-propiedad-intelectual-y-licencias.html#04-diagrama-6))

> **Laboratorio interactivo: Compatibilidad de licencias: combina las dependencias de Reparto Ejemplo**
>
> Marca qué dependencias incluyes, cómo se integran (dentro de tu programa o como programa aparte) y bajo qué licencia quieres publicar el resultado. El laboratorio calcula la licencia mínima que arrastra tu mezcla, te dice si puedes publicar bajo la que elegiste o por qué no, y lista las obligaciones de cada dependencia. Prueba con Ghostscript enlazada, con Ghostscript aparte y con la biblioteca de barras GPL-3.0 en la app y en tu servidor.
>
> Es un modelo simplificado de las reglas generales (distribución, enlace y servicio en red) para razonar, no asesoría legal. Qué cuenta como «programa aparte» depende de cómo se comuniquen los componentes y es discutido; ante la duda, se consulta a una persona abogada o se elige una dependencia permisiva.
>
> Se usa en la página: https://aaramirez.github.io/etica-de-la-computacion/04-propiedad-intelectual-y-licencias.html#04-lab-1

### Práctica (en la terminal): Lista las licencias de las dependencias de un proyecto

Necesitas Node.js y `npm` (para `license-checker`) o Python 3 (para `pip-licenses`). Hazlo en una carpeta de prueba, no en un proyecto con datos sensibles: es solo lectura. Si tienes un proyecto propio, úsalo; si no, crea uno con dos paquetes populares.

```
mkdir prueba-licencias
cd prueba-licencias
npm init -y
npm install express leaflet
npx license-checker --summary
npx license-checker --csv
```

Si trabajas en Python, hazlo dentro de un entorno virtual:

```
# Windows (PowerShell)
python -m venv venv
venv\Scripts\pip install pip-licenses requests
venv\Scripts\pip-licenses --order=license --format=markdown

# macOS y Linux
python3 -m venv venv
venv/bin/pip install pip-licenses requests
venv/bin/pip-licenses --order=license --format=markdown
```

1. Mira el resumen: ¿cuántas licencias distintas hay y cuál domina?
2. Busca en la lista cualquier licencia que no sea MIT, BSD, ISC (*Internet Systems Consortium*, una licencia permisiva muy corta) o Apache.
3. Para cualquier paquete con una licencia que no reconozcas, busca su identificador en `https://spdx.org/licenses/` y lee qué exige.

**Qué observar:** con `express` y `leaflet`, el resumen muestra entre 60 y 70 entradas, casi todas MIT, con unas pocas ISC, BSD-2-Clause y BSD-3-Clause (el número exacto cambia con las versiones). En el entorno de Python con `requests` aparece una de **copyleft débil**: `certifi` bajo **MPL-2.0**, que exige compartir los cambios hechos a *sus* archivos pero no obliga a publicar tu programa. Ninguna lectura rápida del nombre lo revela: por eso se mira la lista antes de depender.

## DRM y el derecho a modificar lo que compraste

Hasta aquí, quien tiene el código está del lado del autor. Pero hay un lado B: cuando compras un producto con software dentro (un teléfono, un tractor, un lector de libros), ¿puedes repararlo, modificarlo o abrirlo? Las **medidas tecnológicas de protección** o **DRM** (*Digital Rights Management*, gestión de derechos digitales) son candados técnicos (cifrado, firmas, bloqueos de región) que limitan lo que puedes hacer con una obra o un dispositivo. En Estados Unidos, la sección 1201 de la ley **DMCA** (*Digital Millennium Copyright Act*, 1998) prohíbe **eludirlos** aunque el fin sea legítimo, y cada tres años la Oficina de Derechos de Autor concede **exenciones** limitadas (por ejemplo, para reparar ciertos aparatos). La Unión Europea tiene una prohibición parecida en su directiva de 2001 sobre derecho de autor en la sociedad de la información, con excepciones propias.

Lo que está en juego es la idea de **propiedad**. Cuando «compras» un libro electrónico, a menudo compras una licencia revocable. En julio de 2009, Amazon borró de los lectores Kindle de sus clientes, de forma remota, copias de *1984* y *Rebelión en la granja* de George Orwell, porque la empresa que las había subido a su tienda no tenía los derechos, y reembolsó el precio. Su fundador y director ejecutivo, Jeff Bezos, pidió disculpas por una solución «estúpida, irreflexiva y dolorosamente alejada de nuestros principios». Una demanda terminó en un acuerdo en el que Amazon prometió no retirar libros de los aparatos de manera unilateral en el futuro. Lo que vale como enseñanza no es la anécdota: es que un candado que el proveedor controla permite que el producto cambie después de comprarlo.

Hay respuestas. El **derecho a reparar** (*right to repair*) es el conjunto de leyes que obligan a los fabricantes a ofrecer piezas, manuales y herramientas, y a no impedir con candados de software que otros reparen. La Directiva (UE) 2024/1799 sobre la reparación de bienes, adoptada en junio de 2024, obliga a los Estados a aplicarla a partir del 31 de julio de 2026 e impone a los fabricantes reparar productos de varias categorías. Las licencias libres son la otra respuesta: la GPL-3.0 incluye la cláusula de instalación que se mencionó, y quien compra un aparato con software GPL puede exigir lo necesario para instalar su propia versión. Para quien construye, la pregunta práctica es una decisión de diseño: ¿el producto se puede reparar, actualizar o dejar funcionando si la empresa desaparece? El [capítulo 11](https://aaramirez.github.io/etica-de-la-computacion/11-sostenibilidad.html) retoma el derecho a reparar desde el costo ambiental, y el [capítulo 5](https://aaramirez.github.io/etica-de-la-computacion/05-comunes-digitales.html) trata de lo que ocurre cuando las licencias cambian.

## Los derechos de autor del entrenamiento de modelos están en IA responsable

La pregunta de si entrenar un modelo con obras protegidas es uso permitido, y quién es autor de lo que genera un modelo, es de otro curso y no se desarrolla aquí. Está en el capítulo [Derechos de autor](https://aaramirez.github.io/ia-responsable/04-derechos-de-autor.html) de IA responsable.

> **Laboratorio interactivo: Permitido o no: ocho usos de un código ajeno**
>
> Para cada uno de ocho usos de un código con licencia, decide si respeta la licencia. Al revisar, el laboratorio muestra qué dice la licencia y por qué. Aquí hay consenso: las licencias son contratos con condiciones claras, y un uso o las cumple o no las cumple.
>
> Cada caso supone que el código viene de un proyecto real con la licencia indicada, en su versión estándar, y que no tienes un acuerdo aparte con el titular. Las licencias son contratos con condiciones claras, y por eso aquí hay respuesta; qué cuenta como «programa aparte» o «obra derivada» en casos de frontera es discutible y no se pregunta.
>
> Se usa en la página: https://aaramirez.github.io/etica-de-la-computacion/04-propiedad-intelectual-y-licencias.html#04-lab-2

> **Un caso real.** **Artifex contra Hancom (2016-2017).** Artifex Software, la empresa que desarrolla Ghostscript, ofrece el programa bajo AGPL o con una licencia comercial de pago. En 2016 demandó en California a Hancom, una empresa surcoreana, por incorporar Ghostscript en su procesador de textos sin comprar la licencia comercial y sin cumplir la AGPL: según la demanda, no avisó a los usuarios ni distribuyó el código fuente. Hancom pidió que se desestimara el caso; en 2017, la magistrada Jacqueline Scott Corley lo rechazó y consideró suficientemente alegado que existía un contrato: quien usa el programa sin obtener una licencia comercial acepta los términos de la AGPL. Las partes llegaron después a un acuerdo confidencial, de modo que no hay una sentencia de fondo; pero el auto se cita desde entonces como señal de que las licencias libres se hacen cumplir ante un tribunal, también como contratos. Lección: la licencia es un compromiso que alguien en la empresa debe conocer antes de enviar el producto.

> **En la práctica.** **Dónde vive esto hoy.** Los equipos llevan un inventario de licencias dentro del proceso de desarrollo. Las herramientas comunes son `license-checker` y `pip-licenses`, escáneres de composición de software (como FOSSA, Black Duck o Snyk, ejemplos del mercado) y la lista de materiales de software o **SBOM** (*Software Bill of Materials*), que usa formatos como SPDX y CycloneDX (de OWASP, *Open Worldwide Application Security Project*). En los repositorios, los archivos llevan la cabecera `SPDX-License-Identifier: MIT`, y la especificación **REUSE** (*reutilizar*) de la Free Software Foundation Europe ayuda a que cada archivo declare su licencia y su autor. Los proyectos que reciben contribuciones piden un **DCO** (*Developer Certificate of Origin*, certificado de origen) o un **CLA** (*Contributor License Agreement*, acuerdo de licencia de contribuyente) para saber de quién es cada línea. Y las empresas que dependen del código abierto tienen una oficina de programas de código abierto (*Open Source Program Office*, OSPO) que fija la política: qué licencias se aceptan, quién aprueba una excepción.

## La idea clave

El derecho de autor protege la expresión del código y no la idea, las patentes son discutidas, el secreto protege lo que no se publica, y la marca protege el nombre. Casi todo el software que se comparte lo hace por licencia: las permisivas piden avisos, el copyleft pide compartir lo derivado, la AGPL lo extiende al servicio en red, y mezclarlas tiene reglas de compatibilidad que se deben verificar, porque el código ajeno no es una piedra sino un contrato. Lo que compras con software dentro depende de tu licencia y de los candados que te pongan. Usar código ajeno es aceptar su licencia: se lee antes de depender de él.

## Pruébate

### Pruébate

- **¿Por qué el método de pago al repartidor (1,80 USD más 0,45 USD por km) no se protege con derechos de autor pero su código sí?**
  Respuesta: Los derechos de autor protegen la expresión (el texto del código), no las ideas, métodos o procesos; cualquiera puede implementar el mismo método con su propio código.
- **Un repositorio público no tiene archivo de licencia. ¿Puedes copiar su código en tu producto?**
  Respuesta: No: sin licencia aplican los derechos de autor por omisión y nadie puede reproducir, distribuir ni crear obras derivadas sin permiso. Se pide permiso o se elige otra biblioteca.
- **¿Qué decidió la Corte Suprema de Estados Unidos en Google contra Oracle (2021)?**
  Respuesta: Que copiar unas 11.500 líneas de declaración de la API de Java fue uso justo, por seis votos contra dos. No decidió si las API tienen derechos de autor: lo dio por supuesto para efectos del argumento.
- **¿Qué obliga la sección 13 de la AGPL-3.0 y en qué se diferencia de la GPL?**
  Respuesta: Si modificas el programa, debes ofrecer el código fuente de tu versión a todos los usuarios que interactúan con ella por la red; la GPL solo se activa al distribuir copias.
- **La app de repartidores incluye una biblioteca GPL-3.0 y se publica en una tienda de aplicaciones. ¿Qué opciones tiene el equipo?**
  Respuesta: Publicar toda la app bajo GPL-3.0 con su código fuente, reemplazar la biblioteca por una de licencia permisiva, sacarla de la app (por ejemplo, mover esa función al servidor), o conseguir una licencia comercial.
- **¿Qué diferencia hay entre software libre y código abierto?**
  Respuesta: Casi ninguna en las licencias que aprueban; es de énfasis: la FSF habla de libertad del usuario (cuatro libertades) y la OSI de una metodología de desarrollo, con la Definición de Código Abierto.
- **¿Por qué se dice que Apache-2.0 es compatible con GPL-3.0 pero no con GPL-2.0-only?**
  Respuesta: La FSF considera que las cláusulas de patentes y de indemnización de Apache son restricciones adicionales que la GPL-2.0 no permite; la GPL-3.0 las acepta.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. La Corte ponderó la cantidad copiada, el propósito y el efecto en el mercado de Oracle. ¿Cuál es el cuarto factor del uso justo y cómo se ponderan entre sí?
   Pista: busca «fair use four factors 17 U.S.C. 107».
2. ¿Qué es la «excepción de classpath» (*classpath exception*) y por qué se añade a la GPL en proyectos como OpenJDK?
   Pista: busca «GPL classpath exception».
3. ¿En qué se diferencian las licencias Creative Commons CC BY y CC BY-SA, y por qué se usan para documentación y datos más que para código?
   Pista: busca «Creative Commons BY vs BY-SA software».
4. En la práctica, ¿qué debe hacer una persona que contribuye a un proyecto con DCO y qué en uno con CLA?
   Pista: busca «DCO Signed-off-by git commit -s» y «CLA assistant».
5. ¿Qué son los «derechos morales» del autor y por qué no se pueden ceder en muchos países de la región?
   Pista: busca «moral rights droit moral Berne artículo 6bis».

## Para saber más

### Para saber más

- [Google LLC v. Oracle America, Inc., 593 U.S. ___ (2021)](https://www.law.cornell.edu/supremecourt/text/18-956) · el texto del fallo de la Corte Suprema, en inglés
- [Alice Corp. v. CLS Bank International (2014)](https://www.law.cornell.edu/supremecourt/text/13-298) · el fallo que fijó la prueba de dos pasos para patentes de software, en inglés
- [Fundación Apache, «Apache License v2.0 and GPL Compatibility»](https://www.apache.org/licenses/GPL-compatibility.html) · por qué Apache-2.0 cabe en GPL-3.0 y no al revés, en inglés
- [choosealicense.com](https://choosealicense.com/) · guía de GitHub para entender y elegir licencias, en inglés
- [SPDX, lista de licencias](https://spdx.org/licenses/) · los identificadores de licencias que usan las herramientas, en inglés
- [Open Source Initiative, la Definición de Código Abierto](https://opensource.org/osd) · los diez criterios, en inglés
- [Ghostscript, licencias](https://ghostscript.com/licensing/) · las opciones AGPL y comercial que ofrece Artifex, en inglés
