---
titulo: "El código abierto como bien común"
curso: "Ética y sociedad de la computación"
posicion: "Capítulo 05 de 12"
url: https://aaramirez.github.io/etica-de-la-computacion/05-comunes-digitales.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# El código abierto como bien común

*La app web de Reparto Ejemplo declara 48 dependencias; al instalarlas, el equipo descubre que son 1.240 paquetes, y que 410 de ellos los sostiene una sola persona. Nadie decidió depender de esas personas: ocurrió una instalación tras otra. Este capítulo cuenta tres casos reales en que la infraestructura compartida falló (Heartbleed, left-pad y xz), mira lo que dicen de quién la mantiene y quién la paga, y deja una pregunta incómoda: si usar es gratis, ¿qué se le debe a quien lo sostiene?*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/etica-de-la-computacion/05-comunes-digitales.html.

El material de Computación está en proceso de curado: puede tener errores.

## La tragedia de los comunes y el software

En el capítulo 4 aprendiste bajo qué licencia puedes usar el código de otras personas. Una licencia dice qué *puedes* hacer; no dice qué le *debes* a quien lo escribió. Este capítulo trata de esa segunda pregunta, y empieza con una imagen de 1968.

> **Imagínalo así.** Un pastizal abierto a todo un pueblo. Cada pastor piensa: «una vaca más mía rinde mucho y el daño al pasto se reparte entre todos». Todos razonan igual, el pasto se acaba y nadie lo quiso. El software abierto invierte la escena con un giro: usar una biblioteca **no la gasta** (copiarla no le quita nada a nadie), pero sí gasta algo que no se ve, el tiempo y la atención de quienes la mantienen. Cada empresa piensa «alguien más lo cuidará», y ese alguien suele ser una persona sin sueldo.

El ecólogo Garrett Hardin llamó a esto la **tragedia de los comunes** (*tragedy of the commons*) en un artículo de *Science* de 1968. Un **bien común** (*commons*) es un recurso que muchos pueden usar y que nadie posee del todo. La economía lo describe con dos preguntas: ¿es **rival** (*rival*: si yo lo uso, queda menos para ti)? y ¿es **excluible** (*excludable*: se puede impedir que alguien lo use)? Un pastizal es rival y difícil de excluir; una biblioteca de software abierta no es rival (todos pueden copiarla) ni excluible (su licencia lo prohíbe). Ese tipo de recurso, el **bien público** (*public good*), tiene un problema clásico: el **polizón** (*free rider*), quien se beneficia sin contribuir, porque contribuir es un costo individual y el beneficio es de todos.

Hardin proponía como salidas la privatización o el control del Estado. La economista Elinor Ostrom, Nobel de Economía en 2009, demostró con décadas de estudio de pastos, bosques y sistemas de riego que hay una tercera: comunidades que se organizan con **reglas claras** (quién usa, cuánto y cómo), **vigilancia entre pares**, **sanciones graduadas** y **gestión local**. Muchas comunidades de software abierto funcionan así. Lo que no logran siempre es que quienes usan el código desde fuera de la comunidad, miles de empresas que nunca escriben un mensaje, se sientan parte de ella.

*Diagrama: **El pasto común, en versión digital.** Una biblioteca abierta la usan muchas empresas y personas; cada una gana valor y supone que otra cuidará la biblioteca. Quienes la mantienen son pocos y reciben cada vez más peticiones sin pago. El resultado es desgaste, mantenimiento atrasado y, a veces, una falla grave o un traspaso a manos desconocidas, que vuelve a perjudicar a todos los que usan. Abajo, las tres salidas de Ostrom.* ([ver el diagrama](https://aaramirez.github.io/etica-de-la-computacion/05-comunes-digitales.html#05-diagrama-1))

La app de **Reparto Ejemplo** vive de esos comunes. Su web usa `react` (MIT), `leaflet` (BSD-2-Clause) y `express` (MIT); en el servidor, Apache Kafka, PostgreSQL y `osrm-backend` (rutas); y todo sobre sistemas operativos, compiladores y bibliotecas de cifrado que nadie en la empresa escribió. Tú, que entras como desarrolladora al equipo, haces una pregunta sencilla: «¿de quién depende todo esto?». La respuesta del capítulo es que depende de más personas de las que se imagina, y de menos de las que debería.

### Práctica (en la terminal): Mide cuántos paquetes entran cuando instalas uno solo

Necesitas Node.js con `npm` (comprueba con `node --version`). Crearás una carpeta de prueba, instalarás `express` (una de las dependencias de la app de reparto) y mirarás lo que llegó. Todo es de solo lectura sobre paquetes públicos; borra la carpeta cuando termines.

```
mkdir prueba-dependencias
cd prueba-dependencias
npm init -y
npm install express
npm ls --all
npm fund
npm view express maintainers
```

1. Anota cuántos paquetes dice `npm install` que agregó y compara con el único que pediste.
2. En `npm ls --all` busca un paquete que no conozcas y míralo en `https://www.npmjs.com/package/` seguido de su nombre.
3. Mira cuántos de los paquetes que pide `npm fund` tienen una página de patrocinio y cuántos nombres de mantenedores muestra `npm view`.

**Qué observar:** pediste un paquete y llegaron alrededor de sesenta (el número cambia con la fecha, porque las versiones cambian). Cada uno es una persona o un equipo con licencia, con un historial y con un futuro incierto. `npm fund` muestra que solo una parte de ellos pide dinero de forma visible: es la punta del problema del capítulo, que el lab 05-1 amplía a las 1.240 dependencias de Reparto Ejemplo.

## Heartbleed y OpenSSL (2014): dos personas sosteniendo la seguridad de la web

Casi todo lo que haces en Internet con candado (un banco, un correo, un pedido de comida) usa **TLS** (*Transport Layer Security*, seguridad de la capa de transporte, el protocolo que cifra la conexión). Y gran parte de los servidores lo implementaban con **OpenSSL** (una biblioteca de cifrado de código abierto). El cifrado en sí se explica en [Protección de datos](https://aaramirez.github.io/proteccion-de-datos/03-que-es-cifrar.html); aquí interesa quién mantenía el programa.

En marzo de 2012 se incorporó a OpenSSL (versión 1.0.1) la extensión **Heartbeat** (*latido*): una forma de que cliente y servidor comprobaran que la conexión seguía viva, enviándose un mensaje y su eco. El código que la implementaba tenía un error de memoria: no comprobaba si la longitud que el mensaje *decía* tener coincidía con la que *tenía*. Un cliente podía mandar un mensaje de un byte y declarar que medía 64 KB, y el servidor respondía con 64 KB leídos de su memoria, lo que hubiera allí. Podían ser contraseñas, cookies de sesión o incluso las **claves privadas** del servidor. El error recibió el identificador **CVE-2014-0160** (*Common Vulnerabilities and Exposures*, el catálogo público de vulnerabilidades) y el nombre comercial Heartbleed.

*Diagrama: **Heartbleed: un latido de 1 byte que pide 64 KB.** De arriba abajo corre el tiempo. En el paso ①, el cliente envía un mensaje de latido que trae 1 byte pero declara 64 KB. En el ②, el servidor no comprueba que el largo declarado coincida con el recibido. En el ③, responde con 64 KB: el byte del cliente más lo que hubiera en su memoria. En el ④, el cliente lee contraseñas, cookies de sesión o claves privadas, y puede repetir la petición. Abajo, la corrección de la versión 1.0.1g.* ([ver el diagrama](https://aaramirez.github.io/etica-de-la-computacion/05-comunes-digitales.html#05-diagrama-7))

La cronología es corta. El investigador Neel Mehta, de Google, avisó en privado al proyecto el 1 de abril de 2014, y por su cuenta la firma finlandesa Codenomicon lo había encontrado el 3 de abril. El 7 de abril se hizo público junto con la versión corregida (1.0.1g). Los primeros recuentos estimaron que cerca del 17 % de los servidores web seguros, unos 500.000, eran vulnerables, y miles tardaron semanas en actualizarse.

Lo que importa para este capítulo es lo que se supo después sobre cómo se sostenía el proyecto. Las «dos personas» del título eran dos Steve: Stephen Henson, el único integrante del equipo que trabajaba en OpenSSL a tiempo completo, y Steve Marquess, presidente de la fundación del proyecto, que gestionaba los contratos y pedía públicamente más financiamiento. El resto eran voluntarios con otros empleos. Sus responsables explicaron que las donaciones eran del orden de unos 2.000 USD al año; uno de ellos, Ben Laurie, lo describió como un proyecto «completamente sin financiamiento». El error mismo lo había escrito un voluntario externo, y lo había revisado una sola persona, Henson. Es el cuadro del pastor y su vaca: el mundo entero dependía de esa revisión.

Las reacciones muestran los dos lados. Hubo quien culpó al código (OpenSSL tenía fama de difícil de leer, y de ese descontento nació LibreSSL, la bifurcación del proyecto OpenBSD, y más tarde BoringSSL, de Google). Hubo quien culpó a las empresas que, durante años, usaron OpenSSL sin pagarle. Ambas cosas son ciertas, y la segunda dio lugar a algo nuevo: el 24 de abril de 2014 la Linux Foundation anunció la **Core Infrastructure Initiative** (iniciativa para la infraestructura crítica), un fondo de varias empresas para sostener proyectos así, con OpenSSL como primer candidato. No es un final feliz de forma automática: la pregunta que quedó es por qué hizo falta un desastre para financiar lo que ya era evidente.

> **Un caso real.** **Un error pequeño en un proyecto sin presupuesto.** Heartbleed no fue obra de nadie con mala intención: fue una comprobación de límites que faltó en código que escribió un voluntario y revisó una persona. Lo que lo hizo grave fue la escala (cientos de miles de servidores usaban la biblioteca) y la falta de revisión (el proyecto no tenía quién pudiera dedicarle más). Distintas partes lo cuentan distinto: para unos es un problema de calidad del código en C, para otros de financiamiento, y para los usuarios, de cuánto confiaban sin saberlo. El estudio técnico de cómo se explota y se corrige está en [Seguridad informática](https://aaramirez.github.io/seguridad-informatica/11-cadena-de-suministro.html).

## left-pad (2016): once líneas que rompieron miles de proyectos

Si Heartbleed fue una falla de memoria, el siguiente caso es casi cómico por lo pequeño. **npm** es el registro público donde la comunidad de JavaScript publica sus paquetes; con `npm install` se bajan los que un proyecto declara en su **manifiesto** (*manifest*, el archivo `package.json` que lista las dependencias). Una **dependencia transitiva** (*transitive dependency*) es la dependencia de una dependencia: nadie la eligió, pero llega con las otras.

El 22 de marzo de 2016, Azer Koçulu, un programador independiente, retiró de npm sus 273 paquetes. Había un conflicto de fondo: una empresa de mensajería, Kik, tenía una marca llamada «Kik» y reclamó el nombre de uno de sus paquetes pequeños, también llamado `kik`. Koçulu se negó; npm, que arbitró, le dio el nombre a la empresa. Koçulu, molesto, dijo que ya no quería ser parte de npm y retiró todo, incluido `left-pad`: una función de **once líneas** que rellena un texto a la izquierda con espacios o ceros (alinear números, por ejemplo).

Miles de proyectos que dependían de `left-pad` de forma transitiva dejaron de compilar, entre ellos herramientas muy usadas como Babel y Webpack, de las que dependen a su vez aplicaciones de empresas conocidas. En unas dos horas npm restauró manualmente la versión desde una copia de seguridad, y cambió su política: un paquete ya no se puede retirar pasadas 24 horas si otros dependen de él. Los mantenedores de Babel y de otros proyectos lanzaron correcciones que quitaban la dependencia.

El caso se discutió sobre todo como un debate de diseño: ¿es razonable que haya paquetes de once líneas y que un ecosistema dependa de cientos de ellos? Los críticos dicen que es fragilidad; los defensores, que reutilizar es justo lo que se busca. Pero el debate ético está en otro lado. Koçulu tenía derecho a retirar lo suyo (la licencia se lo permitía), la empresa tenía derecho a defender su marca, npm tenía derecho a arbitrar, y quienes dependían de `left-pad` no habían pactado nada con nadie. **Ninguna de las partes violó una regla escrita, y aun así miles de proyectos fallaron.** Es lo que pasa en los comunes: las reglas están pensadas para cada actor y no para el conjunto.

*Diagrama: **La cadena de dependencias de la app (cifras simuladas).** Arriba la app web; debajo, 48 dependencias directas, las que el equipo escribió en el manifiesto; debajo, los niveles de dependencias transitivas, hasta 1.240 paquetes en total. De ellos, 410 (33 %) tienen un solo mantenedor activo y 31 reciben algún financiamiento. Una falla en un paquete profundo sube por la cadena y llega a la app sin avisar.* ([ver el diagrama](https://aaramirez.github.io/etica-de-la-computacion/05-comunes-digitales.html#05-diagrama-2))

Esa cadena es la de Reparto Ejemplo, y por eso el capítulo la simula. La app web depende directamente de 48 paquetes; con todos los transitivos, de **1.240**. Si un paquete en lo más hondo del árbol desaparece, o cambia de dueño, o publica una versión con algo escondido, nadie del equipo lo verá hasta que la compilación falle, o hasta que no falle y el problema esté dentro. Una nota sobre la ley: lo que un proyecto abierto *no* promete (la mayoría de las licencias dice «tal cual, sin garantía») significa que cuando falla no hay a quién reclamar.

Otro episodio del mismo tipo, más reciente: en enero de 2022, el autor de las bibliotecas `colors` y `faker` publicó versiones con ciclos infinitos o vacías, en protesta, según dijo, porque empresas que las usaban no las financiaban. Aquí el daño no fue un accidente sino una decisión de quien mantenía. Ver caso por caso qué se debe al autor y qué a los usuarios es un buen ejercicio para los cinco marcos.

## Desgaste de los mantenedores y la puerta trasera de xz (2024)

La palabra de esta sección es **desgaste** (*burnout*): cansancio profundo de quien trabaja mucho, sin apoyo ni reconocimiento. En el software abierto, el desgaste tiene una forma típica. Alguien escribe algo útil por gusto; el proyecto crece; llegan miles de reportes, peticiones y exigencias («¿cuándo sale la versión nueva?»); el trabajo se vuelve una obligación sin sueldo y sin descanso. Un dato inquietante lo resume: se llama **factor autobús** (*bus factor*) al número de personas que tendrían que ser atropelladas por un autobús para que un proyecto quede sin quien lo entienda. En muchos proyectos esenciales vale 1.

El caso que lo muestra con más crudeza es **xz**. **XZ Utils** es un programa y una biblioteca (`liblzma`) de compresión de datos, presente en casi todas las distribuciones de Linux. Su mantenedor desde hacía años, Lasse Collin, trabajaba solo. En 2022, desde cuentas nuevas, aparecieron mensajes en la lista de correo exigiendo que publicara más rápido y sumara a otra persona; Collin respondió, públicamente, que su capacidad estaba limitada por problemas de salud mental de largo plazo y que era un proyecto de pasatiempo sin pago. Una cuenta llamada **Jia Tan** llevaba desde octubre de 2021 enviando parches útiles, y en 2022 y 2023 fue ganando permisos hasta publicar versiones por sí misma.

El 24 de febrero y el 9 de marzo de 2024 se publicaron las versiones 5.6.0 y 5.6.1, que escondían una **puerta trasera** (*backdoor*: acceso secreto a un sistema). El código malicioso estaba disfrazado de archivos de prueba y lo activaba el script de compilación, de modo que no aparecía en el código fuente que alguien leyera a simple vista. Al compilarse en ciertas distribuciones, `liblzma` quedaba enlazada con el servidor de acceso remoto `sshd` (SSH, *Secure Shell*), y un atacante que tuviera una clave privada específica podría ejecutar órdenes en la máquina sin contraseña.

Lo descubrió Andres Freund, un ingeniero que trabajaba en el sistema PostgreSQL y que probaba una distribución de desarrollo de Debian: notó que las conexiones por SSH gastaban más procesador y tardaban unos cientos de milisegundos de más. Lo reportó en privado el 28 de marzo y lo publicó el 29 de marzo de 2024. El defecto recibió el identificador **CVE-2024-3094** y la calificación máxima, **CVSS** 10 (*Common Vulnerability Scoring System*, escala de 0 a 10 de gravedad). Casi ninguna distribución estable había alcanzado esas versiones, y por eso no hubo un desastre de escala mundial.

*Diagrama: **Tres casos, tres maneras de fallar un bien común.** Heartbleed (abril de 2014): una falta de comprobación en un proyecto con un solo desarrollador de tiempo completo. left-pad (marzo de 2016): un autor retira 273 paquetes y, con ellos, una pieza de 11 líneas de la que dependían miles de compilaciones. xz (marzo de 2024): una cuenta gana confianza durante unos dos años y deja una puerta trasera. En los tres, quien lo sostenía era una persona o muy pocas.* ([ver el diagrama](https://aaramirez.github.io/etica-de-la-computacion/05-comunes-digitales.html#05-diagrama-3))

La lección técnica y la ética son distintas. Técnicamente, fue una **ingeniería social** (*social engineering*: manipular a personas, no máquinas, para lograr acceso) a largo plazo, paciente y bien planeada. Éticamente, la pregunta es qué había alrededor del mantenedor: un proyecto crítico para millones de sistemas se sostenía en una persona agotada que aceptó ayuda de quien se ofreció a dársela. **No se sabe con certeza quién estaba detrás de Jia Tan**; hay hipótesis, pero ninguna confirmada con una fuente pública, y el curso no las da por hechas. Lo verificable es la cadena de decisiones y los puntos donde pudo detenerse:

*Diagrama: **La cadena del ataque a xz y dónde pudo detenerse.** Un solo mantenedor bajo presión pública; una cuenta nueva que contribuye parches útiles durante más de un año; permisos de mantenedor en 2023; las versiones 5.6.0 y 5.6.1 con código malicioso en archivos de prueba, activado en la compilación; las distribuciones en desarrollo la empaquetan; alguien nota el retraso y avisa. Debajo de cada paso, un punto de control: más mantenedores, revisión de nuevos mantenedores, revisión del script de compilación, compilaciones reproducibles (*reproducible builds*: compilar el mismo código y obtener siempre el mismo programa, byte a byte), esperar antes de adoptar versiones recientes y medir tiempos en las pruebas continuas.* ([ver el diagrama](https://aaramirez.github.io/etica-de-la-computacion/05-comunes-digitales.html#05-diagrama-4))

Para tu trabajo en Reparto Ejemplo, lo práctico no es la culpa de nadie sino la lista de controles: fijar las versiones (y esperar unos días antes de adoptar una recién publicada), registrar de dónde viene cada dependencia, mirar si el proyecto tiene más de un mantenedor y, para los críticos, mirar quién publica y cómo. Cómo se analizan en detalle las cadenas de suministro (la lista de materiales de software o SBOM, *Software Bill of Materials*; las firmas; las compilaciones reproducibles) está en [Seguridad informática](https://aaramirez.github.io/seguridad-informatica/11-cadena-de-suministro.html), y cómo se divulga una falla de este tipo en el capítulo 10, [Seguridad, hacking y divulgación responsable](https://aaramirez.github.io/etica-de-la-computacion/10-seguridad-y-divulgacion.html).

### Práctica (en la terminal): Cuenta cuántas personas sostienen una dependencia

Necesitas `git` (comprueba con `git --version`). Clonarás solo el historial (sin los archivos) de `left-pad`, que es público y chico, y pedirás cuántas personas han hecho commits en el último año y en toda su historia. Cambia la dirección por la de una dependencia que uses de verdad.

```
git clone --filter=blob:none --no-checkout https://github.com/left-pad/left-pad.git left-pad
cd left-pad
git shortlog -sn --since=1.year.ago HEAD
git shortlog -sn HEAD
git log -1 --format=%ad
```

1. La primera lista cuenta commits por persona en el último año; la segunda, en toda la historia.
2. Anota la fecha del último commit.
3. Repite con una dependencia directa de uno de tus proyectos (la dirección está en su `package.json` o en su página de npm).

**Qué observar:** `left-pad` no tiene ningún commit en el último año, y en toda su historia pocas personas pusieron la mayor parte de los cambios. Eso no es un defecto: es un paquete terminado. Pero muestra qué dato mirar (cuánta gente, cuán reciente) y qué *no* dice: un proyecto con una sola persona activa puede estar sano o a punto de cerrar.

## Empresas que usan sin devolver, cambios de licencia y bifurcaciones

Hasta aquí el problema era de pocas personas sin recursos. Hay un segundo, el contrario: **empresas con recursos que construyen un negocio sobre el trabajo de otras**. Y un tercero, cuando la empresa que creó el proyecto siente que otras gigantes se llevan lo que ella sembró.

La reacción de varias empresas fue **cambiar la licencia** de un proyecto que antes era abierto, para impedir que otras lo ofrecieran como servicio. Se ven en casos públicos (cada uno con su versión de lo ocurrido):

- **Elastic** (Elasticsearch y Kibana): en enero de 2021 pasó de la licencia Apache 2.0 a una doble licencia, la SSPL (*Server Side Public License*, que obliga a quien ofrece el programa como servicio a publicar también el código de su plataforma) y la Elastic License, que restringen ofrecer el producto como servicio. Amazon respondió con una **bifurcación** (*fork*, una copia del código que sigue su propio camino) llamada OpenSearch. En 2024 Elastic volvió a ofrecer una opción abierta (la AGPL, *Affero General Public License*).
- **HashiCorp** (Terraform): en agosto de 2023 cambió a la BSL (*Business Source License*, licencia de fuente empresarial), que deja leer y usar el código pero prohíbe ofrecerlo como producto competidor, y pasados unos años (hasta cuatro) se convierte en una licencia abierta; no es abierta según la OSI (*Open Source Initiative*). La respuesta fue la bifurcación **OpenTofu**, bajo la Linux Foundation.
- **Redis**: en marzo de 2024 pasó a las licencias RSALv2 (*Redis Source Available License*, que permite usar y modificar el código pero no venderlo como servicio gestionado) y SSPL, y la comunidad y la Linux Foundation lanzaron la bifurcación **Valkey**. En mayo de 2025 Redis añadió la AGPL a su versión 8.

Se les llama **fuente disponible** (*source-available*): puedes leer el código, pero la licencia limita usos y por eso no cumple la definición de código abierto de la OSI (ver [capítulo 4](https://aaramirez.github.io/etica-de-la-computacion/04-propiedad-intelectual-y-licencias.html)). Las partes tienen argumentos que merecen respeto. La empresa creadora dice: «invertimos años y nos ven como un recurso; las nubes ganan con nuestro trabajo». Las nubes y la comunidad dicen: «ustedes eligieron una licencia abierta y la gente construyó sobre esa promesa». Hay un punto en que ambas coinciden: la licencia sola no resuelve la reciprocidad.

*Diagrama: **Cambio de licencia y bifurcación: el ciclo, con casos reales.** Un proyecto abierto se vuelve popular; otras empresas lo ofrecen como servicio y la creadora siente que no recibe nada; la creadora cambia la licencia; la comunidad bifurca la última versión abierta y la mantiene bajo una fundación; a veces, la creadora regresa a una licencia abierta. Elastic, HashiCorp y Redis recorrieron este camino entre 2021 y 2025.* ([ver el diagrama](https://aaramirez.github.io/etica-de-la-computacion/05-comunes-digitales.html#05-diagrama-5))

Un caso que no tiene que ver con licencias: en diciembre de 2021 la falla Log4Shell en la biblioteca de registros Apache Log4j afectó a millones de sistemas y obligó a un pequeño equipo de voluntarios a trabajar contra el reloj. Otra vez, un uso gigantesco sobre un soporte diminuto.

**¿Se le debe algo a quien mantiene un proyecto abierto?** Con los marcos del capítulo [2, Marcos éticos aplicados](https://aaramirez.github.io/etica-de-la-computacion/02-marcos-eticos.html) se obtienen cinco respuestas que se complementan:

| Marco | Qué dice sobre aportar a lo que se usa |
|---|---|
| Consecuencias | Si cae un paquete crítico, el daño lo sufren los usuarios de la app; aportar es un seguro barato frente a un daño grande. |
| Deberes | Una regla universal «usar sin aportar nunca» destruiría lo que se usa: no puede quererse para todos. Hay un deber de reciprocidad. |
| Virtud | La gratitud y la justicia piden devolver; quien usa sin devolver, aunque no viole nada, no es ejemplo de ninguna. |
| Contrato | Detrás del velo de la ignorancia, nadie sabe si será quien usa o quien mantiene: elegiría una regla que no deje a los mantenedores sin apoyo. |
| Cuidado | Las dependencias son relaciones entre personas: quien depende cuida a quien lo sostiene, sobre todo si es frágil. |

Ninguna de las cinco dice cuánto ni a quién. Eso es una decisión, y es la de la siguiente sección.

## Financiar los comunes: fundaciones, patrocinios y fondos públicos

Hay cuatro caminos, que ninguno resuelve solo el problema:

- **Fundaciones y consorcios**: la Apache Software Foundation, la Linux Foundation, la Python Software Foundation o la Eclipse Foundation reúnen aportes de empresas y personas y dan un gobierno neutral a proyectos. De ese tipo es la Core Infrastructure Initiative de 2014. Su riesgo: las empresas que más aportan pueden pesar más en las decisiones.
- **Patrocinio individual**: plataformas como **GitHub Sponsors** y **Open Collective** permiten pagar a una persona o a un proyecto. Llega directo, pero es poco y desigual: pocos proyectos famosos concentran casi todo.
- **Contratos de soporte**: servicios como Tidelift cobran a las empresas por garantías de mantenimiento y reparten parte a quienes mantienen. Convierte al mantenedor en proveedor, con obligaciones.
- **Fondos públicos**: el **Sovereign Tech Agency** de Alemania (nació como Sovereign Tech Fund en 2022, con fondos del Parlamento) invierte en infraestructura abierta de la que depende la economía: ha financiado, por ejemplo, a OpenSSH (acceso remoto seguro), a PyPI (*Python Package Index*, el registro público de paquetes de Python) y a GNOME y KDE (dos entornos de escritorio de Linux, la interfaz gráfica que se ve en pantalla). En la Unión Europea hay programas de la misma familia, como los fondos NGI (*Next Generation Internet*). Su riesgo es depender de las prioridades políticas de un país.

*Diagrama: **Cuatro maneras de pagar por lo común.** Fundaciones y consorcios (dinero estable, riesgo de que manden las empresas grandes); patrocinio individual (llega directo, pero es poco y desigual); contratos de soporte (ingreso a cambio de un servicio, con obligaciones); fondos públicos (escala y foco en lo crítico, con riesgo político). Los proyectos mejor sostenidos suelen combinar dos o tres.* ([ver el diagrama](https://aaramirez.github.io/etica-de-la-computacion/05-comunes-digitales.html#05-diagrama-6))

Además del dinero existe lo que **no** es dinero y también cuenta: tiempo del equipo para revisar y mantener (ceder horas de trabajo a un proyecto del que se depende), informes de error bien escritos, pruebas y documentación. En 2016 la investigadora Nadia Eghbal publicó para la Fundación Ford *Roads and Bridges* (caminos y puentes), un informe sobre «el trabajo invisible» de la infraestructura digital, que usa la imagen de las carreteras: nadie las valora hasta que se cierran.

Aquí entra tu laboratorio. Adriana Castillo, la directora de tecnología, te pide una propuesta: «tenemos un presupuesto pequeño para sostener lo que usamos; ¿a quién se lo damos?». El lab te deja elegir una estrategia sobre el árbol simulado de la app, ver qué paquetes críticos quedan sin respaldo y mirar cómo juzgaría cada marco tu regla.

> **Laboratorio interactivo: El árbol de dependencias de la app de reparto: mira cuántos paquetes tienen un solo mantenedor y quién los financia**
>
> Cada punto es un paquete de los 1.240 del árbol simulado: rojo si lo sostiene una sola persona, verde si alguien lo financia. Pulsa uno para ver cuántos paquetes quedarían sin mantenimiento si su mantenedor se va. Después fija un presupuesto con el deslizador, elige una estrategia (no patrocinar, los más usados, los frágiles críticos o al azar) y mira a quién afecta, con la lectura de los cinco marcos.
>
> El árbol es simulado (semilla fija): el número de paquetes, de mantenedores únicos y de financiados coincide con las cifras del capítulo, pero ningún paquete real tiene los nombres ni las relaciones de aquí. «Alcance» es la cantidad de paquetes que dependen de él, directa o indirectamente. El dinero no garantiza que una persona agotada siga ni que alguien revise lo que publica: reduce un riesgo, no lo elimina.
>
> Se usa en la página: https://aaramirez.github.io/etica-de-la-computacion/05-comunes-digitales.html#05-lab-1

Al probarlo notarás que **no hay una regla única «correcta»**: «los más usados» es fácil de explicar y deja a los frágiles; «los frágiles críticos» reduce más el riesgo y exige un criterio que alguien debe defender; el azar no juzga a nadie y casi no mueve el riesgo. Y notarás algo más: aun con dinero, un mantenedor agotado sigue agotado. El dinero ayuda a un humano a seguir; no remplaza a un equipo.

### Práctica (en el navegador): Mira cómo se financia un proyecto de la lista de dependencias

Abre en el navegador `https://opencollective.com/express` (una de las dependencias de la app) y, en otra pestaña, `https://scorecard.dev/viewer/?uri=github.com/expressjs/express` (los *OpenSSF Scorecards*, una revisión automática de prácticas de seguridad de un proyecto, entre ellas si está mantenido). No hace falta registro.

1. En Open Collective, busca cuánto dinero ha recibido el proyecto en el último año, cuánto gastó y en qué.
2. En Scorecard, mira la puntuación de «Maintained» y «Contributors».
3. Repite con una dependencia directa de uno de tus proyectos que sea chica.

**Qué observar:** los proyectos grandes y conocidos suelen tener una página de apoyo con ingresos visibles; los chicos, a veces ninguna. Compara el ingreso con la cantidad de proyectos que dependen de ellos. La puntuación de Scorecard es una señal (no una garantía): mira qué comprueba cada punto antes de fiarte de la cifra.

## Wikipedia, OpenStreetMap y los datos abiertos

Los comunes digitales no son solo código. **Wikipedia** (2001) es una enciclopedia escrita por voluntarios bajo la licencia Creative Commons de atribución y compartir igual; la sostiene la Fundación Wikimedia, financiada sobre todo por donaciones de muchas personas pequeñas, con una regla notable: no tiene publicidad. **OpenStreetMap** (OSM, *OpenStreetMap*; fundado en 2004 por Steve Coast) es un mapa del mundo construido por mapeadores voluntarios, con licencia **ODbL** (*Open Database License*, licencia de base de datos abierta), que obliga a citar al proyecto y a compartir con la misma licencia las bases derivadas. Y los **datos abiertos** (*open data*) son los que gobiernos y organismos publican para que cualquiera los reutilice: calendarios, presupuestos, transporte, calidad del aire.

Reparto Ejemplo vive de eso sin que se note. Para calcular una ruta, `osrm-backend` usa datos de OpenStreetMap; los mapas de la app web se dibujan con `leaflet` sobre mapas de la comunidad. Ahí aparece un deber concreto que la licencia sí exige: **la atribución** («© colaboradores de OpenStreetMap»), y las condiciones de la ODbL si la empresa publica una base derivada. Y aparece uno que la licencia no exige pero la ética sí sugiere: la comunidad que corrige los mapas de Ciudad Ejemplo (una calle nueva en El Prado, un sentido mal marcado en San Rafael) es la que hace que las rutas sean correctas. Las políticas de uso de los servidores de la comunidad, además, limitan el uso intensivo: una empresa con 120.000 pedidos al día no puede apoyarse en servidores voluntarios sin acuerdo, y debe alojar los suyos o pagar a un proveedor.

Estos tres ejemplos muestran lo que Ostrom describió: **los comunes funcionan cuando tienen reglas, vigilancia, comunidad y un modelo de sostén**. También muestran su fragilidad: dependen de que muchas personas aporten y pocas se aprovechen, y de que el gobierno del proyecto no quede capturado por unos pocos. El «dato abierto» tiene su propio dilema, que se tratará en el capítulo 6, [Privacidad y vigilancia](https://aaramirez.github.io/etica-de-la-computacion/06-privacidad-y-vigilancia.html): lo que se abre, también puede cruzarse para identificar personas.

> **En la práctica.** **Dónde vive esto hoy.** Para medir la salud de una dependencia se usan los *OpenSSF Scorecards* (`scorecard.dev`), el repositorio del proyecto (contribuidores, actividad, `SECURITY.md`) y el propio registro: `npm fund`, `npm view` y `pip-licenses`. Para sostener proyectos se usan GitHub Sponsors, Open Collective, Tidelift, los fondos de fundaciones y los programas públicos como el Sovereign Tech Agency. Todos son ejemplos públicos del mercado: ninguno es necesario para aplicar la idea, que empieza por mirar el árbol y decidir una regla.

## La idea clave

Una licencia dice lo que puedes hacer; no dice lo que le debes a quien lo sostiene. Heartbleed (un proyecto con un solo desarrollador de tiempo completo), left-pad (once líneas de las que dependían miles de compilaciones) y xz (un mantenedor agotado y una puerta trasera) muestran que la infraestructura compartida falla por quién la mantiene tanto como por cómo está escrita. La tragedia de los comunes no es inevitable (Ostrom), pero pide reglas, vigilancia y un modelo de sostén: fundaciones, patrocinio, contratos y fondos públicos. La infraestructura compartida necesita quien la sostenga: usarla crea una obligación, aunque la licencia no la pida.

## Pruébate

### Pruébate

- **¿Por qué una biblioteca de software abierto es un «bien público» y qué problema clásico produce?**
  Respuesta: No es rival (copiarla no la gasta) ni excluible (la licencia permite usarla), así que cada usuario gana sin pagar y es un polizón en potencia; lo que se desgasta es el tiempo de quien mantiene.
- **La app declara 48 dependencias y al instalarlas aparecen 1.240 paquetes. ¿Cómo se llaman las 1.192 restantes y por qué importan?**
  Respuesta: Son dependencias transitivas, las de las dependencias. Nadie del equipo las eligió, pero su falla o cambio de dueño llega a la app.
- **¿Qué tuvo en común el estado de OpenSSL antes de Heartbleed, left-pad y xz?**
  Respuesta: En los tres, el bien común dependía de una persona o de muy pocas, sin presupuesto ni respaldo; eso convirtió un error, un conflicto o un ataque en un problema para miles.
- **¿Qué es un «código abierto» según la OSI y por qué una licencia como la SSPL o la BSL no lo es?**
  Respuesta: La definición de la OSI exige, entre otras cosas, no discriminar a personas ni usos; las licencias SSPL y BSL restringen usos (por ejemplo, ofrecerlo como servicio), así que son «fuente disponible».
- **Una empresa dice «no violamos ninguna licencia al no aportar nada». ¿Es un buen argumento ético?**
  Respuesta: Es un argumento legal, no ético: la licencia fija lo permitido; la ética pregunta por consecuencias, reciprocidad y cuidado, y los cinco marcos señalan alguna obligación de devolver.
- **Con 6.000 USD al año y patrocinios de 600 USD, ¿a quién eliges, y qué pierdes con tu elección?**
  Respuesta: No hay respuesta única: «los frágiles críticos» reduce más el riesgo pero deja a los poco visibles fuera de tu criterio; «los más usados» es más fácil de defender y puede dejar sin apoyo a un único mantenedor crítico.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué herramientas estiman el factor autobús (*truck factor*) de un repositorio público y qué datos del historial usan para calcularlo?
   Pista: busca «truck factor GitHub repositories».
2. ¿Cómo funcionan las compilaciones reproducibles y cómo habrían ayudado a detectar la puerta trasera de xz?
   Pista: busca «reproducible builds xz backdoor».
3. ¿Qué es una lista de materiales de software (SBOM) y qué formatos existen?
   Pista: busca «SBOM SPDX CycloneDX».
4. Ostrom enunció ocho principios y el capítulo da cuatro ideas. ¿Cuáles son los otros y cuáles se aplican a un proyecto de software?
   Pista: busca «Ostrom eight principles governing the commons».
5. ¿Qué es la Open Source Pledge y a qué se compromete una empresa que la firma?
   Pista: busca «Open Source Pledge per developer».

## Para saber más

### Para saber más

- [Wikipedia, «Heartbleed»](https://en.wikipedia.org/wiki/Heartbleed) · cronología, financiamiento de OpenSSL y la iniciativa que siguió, en inglés
- [Heartbleed.com](https://heartbleed.com/) · la explicación original del error, en inglés
- [npm, «Kik, left-pad, and npm»](https://blog.npmjs.org/post/141577284765/kik-left-pad-and-npm) · la versión de npm sobre el caso left-pad, en inglés
- [Russ Cox, «Timeline of the xz open source attack»](https://research.swtch.com/xz-timeline) · la cronología con las fuentes, en inglés
- [Andres Freund, aviso a Openwall (29 mar. 2024)](https://www.openwall.com/lists/oss-security/2024/03/29/4) · el reporte original de quien descubrió la puerta trasera, en inglés
- [Ford Foundation, «Roads and Bridges»](https://www.fordfoundation.org/work/learning/research-reports/roads-and-bridges-the-unseen-labor-behind-our-digital-infrastructure/) · el trabajo invisible de la infraestructura digital, en inglés
- [Sovereign Tech Agency](https://www.sovereign.tech/) · un fondo público de infraestructura abierta, en inglés
