---
titulo: "Privacidad y vigilancia"
curso: "Ética y sociedad de la computación"
posicion: "Capítulo 06 de 12"
url: https://aaramirez.github.io/etica-de-la-computacion/06-privacidad-y-vigilancia.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Privacidad y vigilancia

*Pilar Ugarte nunca escribió una palabra en la app de reparto: solo pidió almuerzo en un mes. Sin leer un solo mensaje, quien tenga esa lista de horas y barrios sabe dónde vive, dónde trabaja, que los viernes se queda en casa y que faltó tres días a la oficina. Este capítulo explica por qué importa la privacidad aunque no tengas nada que esconder, qué son los metadatos, qué mostraron las revelaciones de Snowden, cómo funciona el negocio de los perfiles y por qué «una puerta trasera solo para los buenos» es una promesa técnicamente difícil. Las leyes de datos están en otro curso; aquí se razona qué es justo hacer con los datos.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/etica-de-la-computacion/06-privacidad-y-vigilancia.html.

El material de Computación está en proceso de curado: puede tener errores.

## Teorías de la privacidad: el derecho a estar solo y la integridad contextual de Nissenbaum

Si te preguntan qué es la privacidad, quizá respondas «que nadie sepa lo mío». Es una respuesta razonable y, como verás, incompleta. Los juristas y filósofos han dado al menos tres respuestas distintas, cada una nacida de una tecnología de su época.

**1890: estar a solas.** En la *Harvard Law Review*, los abogados Samuel Warren y Louis Brandeis (más tarde juez de la Corte Suprema de Estados Unidos) publicaron «The Right to Privacy». Reaccionaban a la fotografía instantánea y a la prensa de escándalos: ahora alguien podía retratarte y publicarte sin permiso. Su fórmula, «el derecho a que lo dejen a uno en paz» (*the right to be let alone*), es la primera teoría de la privacidad: protege contra la **intrusión** y la exposición.

**1967: control.** El profesor Alan Westin, en *Privacy and Freedom*, la definió como la reclamación de personas, grupos o instituciones de **decidir por sí mismos** cuándo, cómo y hasta qué punto se comunica información sobre ellos a otros. Nace con las bases de datos de las computadoras, y es la idea detrás de muchas leyes: el «consentimiento» y los «derechos» sobre los propios datos.

**2004: contexto.** La filósofa Helen Nissenbaum, en «Privacy as Contextual Integrity» (y después en su libro *Privacy in Context*, 2010), observó que las dos primeras teorías fallan en casos cotidianos. Una persona cuenta su diagnóstico a su médico sin dudar y le horrorizaría que lo supiera su empleador; el dato es el mismo y su flujo es otro. Su propuesta, la **integridad contextual** (*contextual integrity*), dice: la información circula siempre dentro de un **contexto** (la salud, la escuela, el reparto de comida, la amistad), y cada contexto tiene **normas de flujo** que casi todos conocen sin escribirlas. Hay violación cuando un flujo rompe las normas de su contexto.

> **Imagínalo así.** Una carta de recomendación escrita para una universidad: apropiada, esperada, útil. La misma carta, copiada y enviada a tu casero, a tu banco o a tu vecino, es otra cosa, aunque no cambie una palabra. Nadie «descubrió un secreto»; se rompió el camino por el que debía viajar.

*Diagrama: **Tres respuestas a «qué es la privacidad».** 1890, Warren y Brandeis: estar a solas, nacida con la cámara instantánea y la prensa. 1967, Westin: control sobre la información propia, nacida con las bases de datos. 2004, Nissenbaum: integridad contextual, nacida con las redes sociales y el rastreo. Las tres se complementan: la primera explica el daño de la exposición; la segunda, el valor de elegir; la tercera, por qué un dato «público» puede dañar.* ([ver el diagrama](https://aaramirez.github.io/etica-de-la-computacion/06-privacidad-y-vigilancia.html#06-diagrama-2))

Nissenbaum describe cada flujo con **cinco parámetros**: el **sujeto** (de quién habla el dato), el **emisor**, el **receptor**, el **tipo de información** y el **principio de transmisión** (bajo qué condición viaja: con consentimiento, a cambio de un servicio, por una orden, con confidencialidad). Si los cinco coinciden con la norma del contexto, el flujo es apropiado; si uno cambia, hay que preguntar si sigue siéndolo. En la app de reparto, la dirección de Pilar Ugarte viaja de la app (emisor) al repartidor asignado (receptor) para entregar el pedido y solo hasta que la entrega termine (principio). Cambia el receptor a un corredor de datos, o el principio a «guardarla para siempre», y es otro flujo.

*Diagrama: **Un flujo de información y sus cinco parámetros.** Sujeto (Pilar), emisor (la app), receptor (el repartidor), tipo (su dirección) y principio (solo durante la entrega) forman la norma del contexto de reparto. Si cambia un solo parámetro (otro receptor, otro principio, otro emisor, otro tipo de dato), el flujo es otro y puede ser una violación aunque el dato sea el mismo.* ([ver el diagrama](https://aaramirez.github.io/etica-de-la-computacion/06-privacidad-y-vigilancia.html#06-diagrama-1))

Esta mirada tiene una ventaja práctica para quien programa: convierte una intuición («esto se siente invasivo») en preguntas que se pueden hacer a un diseño. ¿Quién recibe? ¿Para qué? ¿Cuánto tiempo? ¿Esperaría el sujeto este uso? Y explica un fenómeno que las otras dos teorías no ven: la **agregación**. Que tu barrio lo sepa el repartidor, tu horario lo sepa tu oficina y tu comida la sepa el restaurante no es grave por separado; juntar las tres piezas en un solo perfil crea algo que ningún contexto autorizó.

> **Laboratorio interactivo: Integridad contextual: el mismo dato en seis flujos distintos; decide cuáles violan las normas del contexto**
>
> Cada tarjeta es un flujo del historial de Pilar: la app a un repartidor, una recomendación, una venta a una aseguradora, un empleado curioso, una orden judicial y un repartidor que guarda su dirección. Decide si cada uno respeta la norma, la viola o depende; el laboratorio marca qué parámetro cambió, dibuja la red de flujos y, si lo pides, muestra qué dice cada marco del capítulo 2 y qué cambia si Pilar aceptó los términos.
>
> Si un flujo está marcado «depende», no hay una respuesta única: la integridad contextual dice qué preguntar (¿qué cambió respecto de la norma del contexto?) y las leyes de cada lugar fijan límites que aquí no se asesoran. Las casillas de consentimiento muestran que aceptar unos términos no vuelve apropiado cualquier flujo.
>
> Se usa en la página: https://aaramirez.github.io/etica-de-la-computacion/06-privacidad-y-vigilancia.html#06-lab-2

En los casos de recomendación y de orden judicial el laboratorio no tiene una respuesta única: la integridad contextual no da un veredicto, dice qué preguntar (¿se puede apagar?, ¿hay control judicial?, ¿se entrega lo mínimo?). Y la casilla del consentimiento muestra que aceptar unos términos tiene el alcance de su propósito, no el de «cualquier cosa». Qué exigen las leyes de datos y cómo se aplican (bases legales, consentimiento, derechos) está en el curso de Protección de datos: [Principios de la protección de datos](https://aaramirez.github.io/proteccion-de-datos/09-principios-de-la-proteccion-de-datos.html), [Tus derechos](https://aaramirez.github.io/proteccion-de-datos/10-tus-derechos.html) y [Leyes en el mundo y la región](https://aaramirez.github.io/proteccion-de-datos/11-leyes-en-el-mundo-y-la-region.html).

## «No tengo nada que esconder» y sus respuestas

La frase más repetida contra la privacidad es: «si no haces nada malo, no tienes nada que esconder». En 2009, en una entrevista televisiva, Eric Schmidt, entonces director ejecutivo de Google, dijo algo cercano: que si hay algo que no quieres que nadie sepa, quizá no deberías hacerlo. Tiene una intuición razonable: la gente honrada suele aceptar controles que le parecen legítimos, como el de un aeropuerto.

El jurista Daniel Solove, en un ensayo de 2007 («“I’ve Got Nothing to Hide” and Other Misunderstandings of Privacy») y en un libro posterior, mostró que el argumento supone una idea demasiado estrecha de la privacidad: la de **esconder algo malo**. Sus respuestas, resumidas:

1. **La privacidad no es solo secreto.** Tienes cosas que no escondes por vergüenza o culpa sino porque no es asunto de todos: tu diagnóstico, tu religión, tu dirección, tu saldo. No las escondes: las **diriges** a quien corresponde.
2. **Sin privacidad se habla y se actúa distinto.** Los estudios de efecto inhibidor (*chilling effect*) muestran que saberse vigilado cambia el comportamiento legal. Un estudio de Jon Penney (2016) halló que, tras las revelaciones de junio de 2013, bajó el número de visitas a artículos de Wikipedia sobre temas asociados al terrorismo: personas que solo querían informarse se autocensuraron.
3. **El daño no es solo la exposición, sino el uso.** Datos correctos pueden usarse en tu contra de formas que no esperabas (precios, empleo, seguros), y datos *incorrectos* (un homónimo, un error) producen decisiones injustas que nadie te explica.
4. **El poder es desigual.** Una empresa o un Estado ve toda tu vida; tú no ves cómo la usa. «Nada que esconder» pide confiar sin poder revisar.
5. **Lo que hoy es inocente mañana no lo será.** Las reglas, los gobiernos y los contextos cambian, y los datos guardados quedan.
6. **Tus datos son de otros también.** Tu lista de contactos, tus fotos y tu ubicación hablan de gente que no aceptó nada.

Ninguno de estos puntos dice que toda vigilancia sea injusta. Una orden judicial para investigar un delito grave es otro flujo de otro contexto (el lab de la sección anterior lo muestra). Lo que los puntos exigen es que quien vigila **justifique** el flujo: ¿para qué?, ¿proporcionado?, ¿con control?, ¿durante cuánto tiempo?

Con los marcos del capítulo 2: las **consecuencias** miran el daño de los usos posibles y el costo de la autocensura; la **deontología** (los deberes) dice que usar a las personas solo como medio para el fin de otros las trata como cosas; la **virtud** habla de discreción y de integridad; el **contrato** pregunta qué regla aceptarías sin saber si serías la persona expuesta (quien más tiene que esconder suele ser quien más necesita proteger: periodistas, disidentes, víctimas de acoso); y el **cuidado** señala la asimetría con quienes dependen de ti.

## Metadatos: lo que dicen sin el contenido

Los **metadatos** (*metadata*) son datos sobre los datos: no *qué* dijiste sino *cuándo*, *con quién*, *desde dónde*, *cuánto tiempo* y *con qué frecuencia*. En una llamada: los números, la hora, la duración. En un correo: remitente, destinatario, fecha y asunto. En una app de reparto: la hora del pedido, el barrio de entrega, el restaurante, el importe. Tienen fama de inofensivos («no se lee lo que escribes») y es una falsa tranquilidad.

Un estudio de la Universidad de Stanford de 2016 (Mayer, Mutchler y Mitchell, en la revista *PNAS*) reunió los registros de llamadas y mensajes de más de 800 voluntarios, unas 250.000 llamadas y 1,2 millones de mensajes, y mostró que con solo los metadatos se podían hacer inferencias muy sensibles: por ejemplo, que una persona que llamó a un cardiólogo, a una farmacia y a la línea de un monitor cardíaco probablemente tenía una arritmia. En un debate público de abril de 2014, el general Michael Hayden, exdirector de la Agencia de Seguridad Nacional (NSA, *National Security Agency*) y de la CIA (*Central Intelligence Agency*), dijo: «matamos personas con base en metadatos», refiriéndose a objetivos en el extranjero y no a los registros telefónicos internos. Léela con su contexto: los propios profesionales de la inteligencia consideran los metadatos **muy informativos**.

*Diagrama: **Sin contenido, un mes de pedidos ya cuenta una vida.** Se guarda, por pedido, la fecha y hora, el barrio de entrega, la categoría del restaurante y las porciones y el importe, sin ningún mensaje. El análisis dibuja la semana, ubica por barrio, busca patrones y rupturas y compara con otras personas. De ahí se infiere dónde vive y trabaja una persona, su horario, cuándo trabaja desde casa, cuándo falta, su dieta probable y si pide para dos. Cada inferencia es una hipótesis y puede estar equivocada.* ([ver el diagrama](https://aaramirez.github.io/etica-de-la-computacion/06-privacidad-y-vigilancia.html#06-diagrama-3))

Aquí entra el mes de Pilar Ugarte, que vive en Los Cedros y trabaja en una oficina de Centro, en Ciudad Ejemplo. El laboratorio simula, con semilla, sus pedidos de noviembre de 2026, sin una sola palabra de contenido, y te deja decidir qué datos se guardan.

> **Laboratorio interactivo: Lo que dicen los metadatos: un mes de pedidos de la app de reparto, sin contenido, y lo que se infiere de una persona**
>
> Elige qué datos guarda la empresa (o cuáles se filtran) en cuatro capas y mira el calendario de Pilar: los puntos son pedidos y su posición es la hora. Pulsa cada inferencia para ver su evidencia. Una barra muestra cuántas personas comparten su patrón, y la lectura dice a quién afecta cada capa; abajo, los cinco marcos del capítulo 2 opinan sobre la capa elegida.
>
> Los pedidos de Pilar son inventados con una semilla fija (mulberry32, 2026): por omisión salen siempre los mismos. Las «personas con el mismo patrón» parten de los 900.000 usuarios activos al mes y aplican fracciones supuestas e independientes: 30 % piden almuerzo en días laborales (270.000); vive en Los Cedros 11 %, trabaja en Centro 30 %, pide en casa los viernes 20 % y tuvo tres días seguidos sin pedido a Centro 0,5 % (9 personas); pide comida de ese tipo 40 % (4) y suele pedir para dos 50 % (2). Es una ilustración, no una medición. Cada inferencia es una hipótesis: puede estar equivocada.
>
> Se usa en la página: https://aaramirez.github.io/etica-de-la-computacion/06-privacidad-y-vigilancia.html#06-lab-1

Hay tres lecciones. La primera: **una inferencia no es un hecho**. Tres días sin pedidos a Centro pueden ser una enfermedad, un viaje o un permiso; si la empresa (o un tercero) la trata como hecho, puede equivocarse y dañar a alguien. La segunda: **quitar el nombre no anonimiza**. Casa más oficina más horario es un patrón casi único: con un solo dato externo (una foto, una dirección conocida) se reidentifica. Otro estudio, de 2013 (De Montjoye y otros, *Scientific Reports*), mostró que cuatro puntos de ubicación con su hora bastaban para identificar de forma única al 95 % de 1,5 millones de personas en un conjunto de datos de móviles. La tercera: **el dato más inocente de un pedido puede ser el más sensible**. La categoría del restaurante abre inferencias sobre dieta, religión o salud sin que nadie las pidiera.

### Práctica (en la terminal): Mira lo que revelan los metadatos de un repositorio público

Cada *commit* de Git (un cambio guardado en el historial de un *repositorio*, la carpeta de un proyecto con todas sus versiones) guarda una hora local y una zona horaria, sin que nadie lo pida. Con el historial de `left-pad` (público y pequeño, del capítulo 5) verás horarios y zonas de sus autores, sin leer una sola línea de código. Necesitas `git` y Python 3. Guarda el programa como `horario.py`.

```
git clone --filter=blob:none --no-checkout https://github.com/left-pad/left-pad.git left-pad-meta
cd left-pad-meta
```

```
import subprocess
from collections import Counter
from datetime import datetime

salida = subprocess.run(["git", "log", "--format=%ad", "--date=iso"], capture_output=True, text=True, encoding="utf-8").stdout
fechas = [datetime.fromisoformat(l[:19]) for l in salida.split("\n") if l]
horas = Counter(f.hour for f in fechas)
dias = Counter("lun mar mié jue vie sáb dom".split()[f.weekday()] for f in fechas)
zonas = Counter(l[-5:] for l in salida.split("\n") if l)
print(len(fechas), "commits")
for h in range(24):
    print(f"{h:02d} h {'#' * horas[h]}")
print("por día:", dict(dias))
print("zonas horarias:", dict(zonas))
```

```
# Windows (PowerShell)
python horario.py

# macOS y Linux
python3 horario.py
```

1. Ejecuta el programa dentro de la carpeta clonada y mira las horas con más commits.
2. Mira las zonas horarias: cuántas hay y qué dicen de dónde vive la gente.
3. Repite con un repositorio propio (uno de tus proyectos), y piensa qué diría de tu rutina.

**Qué observar:** sin leer código, el historial muestra cuándo trabaja cada persona (noches, fines de semana) y en qué zonas horarias, y esto con datos que el propio repositorio publica. Piensa cuántos de esos datos aceptaste publicar sin saberlo. Cada commit es público; el flujo no es el que el autor imaginaba cuando escribió el código.

## Vigilancia estatal: las revelaciones de Snowden (2013)

La vigilancia no es solo cosa de empresas. El 5 de junio de 2013 el diario *The Guardian* publicó una orden secreta de un tribunal estadounidense (el tribunal de la ley FISA, *Foreign Intelligence Surveillance Act*, de vigilancia de inteligencia extranjera) que obligaba a una operadora telefónica, Verizon, a entregar a la Agencia de Seguridad Nacional (NSA) **todos** los registros de llamadas de sus clientes, de forma continua: números, horas y duraciones, no el contenido. Al día siguiente, *The Washington Post* y *The Guardian* informaron sobre otro programa, PRISM (nombre en clave), por el que la agencia recibía comunicaciones de usuarios extranjeros desde servidores de grandes empresas de Internet. La fuente de los documentos era Edward Snowden, entonces contratista de la agencia, que se identificó el 9 de junio.

Lo que se sabe y lo que se discutió merece contarse con las dos caras:

- **La postura del gobierno y de varios exfuncionarios:** los programas estaban autorizados por leyes (la sección 215 de la ley Patriot (*USA PATRIOT Act*, ley antiterrorista de 2001) para los registros telefónicos; la sección 702 de la ley FISA para el extranjero), por un tribunal y por el Congreso, y eran herramientas para prevenir atentados. Snowden, además, fue acusado en junio de 2013 de violar la ley de espionaje y de robar propiedad del gobierno, y vive en Rusia desde entonces.
- **La postura de sus críticos:** el programa de registros telefónicos reunía datos de casi todas las personas, sin sospecha individual, y su interpretación de la ley era secreta. Para ellos Snowden es un denunciante (*whistleblower*) que reveló lo que el público debía saber.
- **Lo que decidieron después otras instancias:** en mayo de 2015 un tribunal de apelaciones federal (en *ACLU contra Clapper*) dijo que la sección 215 no autorizaba la recolección masiva de registros; el 2 de junio de 2015 el Congreso aprobó la ley USA Freedom, que puso fin a la recolección masiva y dejó los registros en poder de las operadoras, consultables caso por caso con autorización judicial. Un informe del Consejo de Supervisión de Privacidad y Libertades Civiles (un organismo federal independiente) concluyó que el programa de registros telefónicos aportó poco valor propio en la lucha antiterrorista.

*Diagrama: **Snowden y los metadatos: de la revelación a la ley.** Hasta 2013, la NSA reúne registros de llamadas en secreto; el 5 de junio de 2013 *The Guardian* publica la primera orden; el 7 de mayo de 2015 un tribunal de apelaciones dice que la sección 215 no autorizaba la recolección masiva; el 2 de junio de 2015 la ley USA Freedom la termina. Un informe posterior halló un valor limitado del programa.* ([ver el diagrama](https://aaramirez.github.io/etica-de-la-computacion/06-privacidad-y-vigilancia.html#06-diagrama-4))

Hay tres cosas que importan para el desarrollo de software. La primera: la vigilancia masiva de metadatos fue posible porque las **empresas ya los tenían**: una operadora no necesita instalar nada para entregar sus registros. Quien guarda un dato queda como posible fuente para otro. La segunda: lo que se supo de PRISM y de otros programas llevó a muchas empresas de Internet a **cifrar de extremo a extremo** lo que antes iba en claro entre sus propios centros de datos y a publicar informes de transparencia sobre las solicitudes de las autoridades. La tercera, ética: el caso Snowden es un caso de **denuncia** con un costo personal enorme, y el curso lo retoma en el capítulo 3, [Ética profesional y códigos de conducta](https://aaramirez.github.io/etica-de-la-computacion/03-etica-profesional.html), donde se discuten los canales y la protección de quien denuncia. No todos los profesionales juzgan igual lo que hizo; todos coinciden en que plantea una pregunta que ninguna ley responde del todo.

## Capitalismo de vigilancia: rastreo, perfiles y publicidad dirigida

El segundo vigilante es privado. La profesora Shoshana Zuboff acuñó en 2015 y desarrolló en su libro *The Age of Surveillance Capitalism* (2019) la expresión **capitalismo de vigilancia** (*surveillance capitalism*) para describir una lógica económica: ciertas empresas ofrecen servicios gratuitos, registran el comportamiento de quienes los usan, y extraen de él más datos de los que el servicio necesita, lo que Zuboff llama **excedente conductual** (*behavioral surplus*). Con ese excedente construyen modelos que **predicen** lo que hará cada persona, y venden esas predicciones, en la práctica atención y probabilidad de compra, a anunciantes.

*Diagrama: **El ciclo del capitalismo de vigilancia (Zuboff).** Uso gratuito de un servicio; excedente conductual (clics, tiempos, lugares); perfil que predice qué hará la persona; subasta de esa atención a anunciantes en milisegundos; y ajuste de lo que se muestra para obtener más tiempo y más datos. El ciclo se repite. Abajo, las dos lecturas: para Zuboff es una nueva lógica económica; los defensores señalan que financia servicios que de otro modo costarían.* ([ver el diagrama](https://aaramirez.github.io/etica-de-la-computacion/06-privacidad-y-vigilancia.html#06-diagrama-5))

Técnicamente, funciona así. Una página o una app incluye **SDK** (*software development kit*, kit de desarrollo: bibliotecas de terceros) de analítica y de publicidad. Cada uno envía a su proveedor identificadores del dispositivo, eventos de uso y, a veces, ubicación. Cuando alguien abre una página con anuncios, se dispara en milisegundos una **subasta en tiempo real** (*real-time bidding*): se envía a decenas de empresas la información del perfil para que ofrezcan por mostrarle un anuncio, y esa información se copia en todas, aunque pierdan. Además existen los **corredores de datos** (*data brokers*): empresas que compran y cruzan datos de muchas fuentes y venden perfiles.

Un caso muy citado es el de **Cambridge Analytica**. Entre 2013 y 2015 un investigador, Aleksandr Kogan, tenía una aplicación de pruebas de personalidad en Facebook; unas 270.000 personas la instalaron y, como la plataforma entonces dejaba que las apps accedieran también a los datos de los *amigos* de quien la instalaba, se recogió información de hasta 87 millones de cuentas (la cifra de Facebook), que luego se entregó a la consultora Cambridge Analytica, contra las reglas de la plataforma, y se usó para publicidad política. Se supo en marzo de 2018 por *The New York Times* y *The Observer*. En julio de 2019 la Comisión Federal de Comercio de Estados Unidos (FTC, *Federal Trade Commission*) impuso a Facebook una multa de 5.000 millones de dólares, la mayor por privacidad hasta entonces. Se discute cuánto influyeron en las elecciones, pero el caso muestra que **quien instala algo decide por sus amigos**, y que el aviso y el consentimiento individual no protegen cuando el dato es colectivo.

Las defensas del modelo tienen peso: la publicidad financia servicios que millones de personas usan sin pagar, y la evidencia sobre cuánto *mejora* la segmentación fina es más discutida de lo que parece. Hay además respuestas técnicas: Apple introdujo en abril de 2021 la transparencia de rastreo en apps (*App Tracking Transparency*), que pide permiso para rastrear entre aplicaciones; los navegadores bloquean las *cookies* de terceros (archivos con que un sitio recuerda a quien lo visita); Google publica una sección de seguridad de datos de cada app. Ninguna es neutral: cada plataforma decide qué se permite (el capítulo 7 lo trata).

### Práctica (en el navegador): Cuenta quién recibe una petición mientras lees una noticia

Abre las herramientas del navegador (tecla F12, o clic derecho y «Inspeccionar») en la pestaña **Red** (*Network*) y recarga un sitio de noticias que leas, con la caché desactivada y esperando unos 20 segundos. No hace falta registro ni instalar nada; solo se mira.

1. Marca «Deshabilitar caché», recarga y deja que termine de cargar.
2. Marca la casilla de **solicitudes de terceros** (*3rd-party requests*) en el filtro, añade la columna **Dominio** (clic derecho en el encabezado de la tabla) y cuenta cuántos dominios distintos recibieron una petición.
3. Elige tres dominios que no conozcas y busca a qué empresa pertenecen (por ejemplo, con una búsqueda del nombre del dominio).

**Qué observar:** en un sitio de noticias típico verás decenas de dominios de terceros (analítica, publicidad, redes sociales, fuentes) mientras lees. Cada uno es un flujo de información con receptor, tipo y principio propios. Pregúntate cuáles esperabas y para cuáles el sitio te pidió algo. El número cambia con el sitio, el país y los bloqueadores que uses; anota los tuyos.

En Reparto Ejemplo, las apps de clientes y de repartidores incluyen SDK de analítica, mapas y mensajería; cada uno es una decisión. Una buena práctica es mantener una **lista de SDK** con qué datos envía cada uno, a quién y por qué.

## Las guerras del cifrado: ¿una puerta trasera solo para los buenos?

El **cifrado** (*encryption*) convierte un mensaje en algo ilegible salvo para quien tiene la llave; en el **cifrado de extremo a extremo** (*end-to-end encryption*, E2EE) solo los dos extremos de la conversación tienen las llaves, y ni siquiera la empresa que lleva los mensajes puede leerlos. Cómo funciona se explica en [Protección de datos](https://aaramirez.github.io/proteccion-de-datos/03-que-es-cifrar.html). Aquí importa el debate que genera, llamado a veces **las guerras del cifrado** (*the crypto wars*).

**Primera ronda, años noventa.** El gobierno de Estados Unidos trató el cifrado fuerte como un arma: limitó su exportación. En 1993 propuso el **chip Clipper**, un dispositivo de cifrado con un **depósito de llaves** (*key escrow*): una copia de cada llave guardada por el gobierno. En 1994 el investigador Matt Blaze encontró una falla en el diseño, y la propuesta se abandonó. Mientras tanto, Phil Zimmermann publicó PGP (*Pretty Good Privacy*), un programa gratuito de cifrado para correo, y los tribunales empezaron a tratar el código como expresión.

**Hoy.** El cifrado de extremo a extremo está en mensajería de uso masivo y en los teléfonos. Tras el atentado de San Bernardino (California) de diciembre de 2015, la policía federal (FBI, *Federal Bureau of Investigation*) obtuvo el 16 de febrero de 2016 una orden judicial que pedía a Apple ayudar a desbloquear el teléfono de uno de los atacantes; Apple se negó, con una carta pública de su director ejecutivo, y el 28 de marzo el gobierno retiró el pedido tras abrir el teléfono con la ayuda de un tercero. Las autoridades hablan de «quedarse a oscuras» (*going dark*) frente a investigaciones de abuso infantil y de terrorismo. Los especialistas en seguridad responden con un argumento técnico: **no se puede construir un acceso que solo use el bueno**.

El argumento tiene respaldo histórico:

- **Dual_EC_DRBG.** Un generador de números aleatorios que el instituto de normas de Estados Unidos (NIST, *National Institute of Standards and Technology*) estandarizó en 2006 tenía constantes que permitían, a quien conociera cierta relación secreta, predecir sus salidas. Documentos de Snowden, publicados en 2013, indicaron que la NSA había influido en el diseño; el estándar se retiró entre 2014 y 2015. Años después, en 2015, la empresa de redes Juniper reveló que algunos de sus cortafuegos usaban ese generador y que un tercero desconocido había alterado las constantes: una puerta pensada para uno la usó otro.
- **Informe «Keys Under Doormats» (2015).** Un grupo de criptógrafos e ingenieros de seguridad (Abelson y otros, del MIT) concluyó que exigir acceso excepcional a las comunicaciones cifradas aumentaría la complejidad, crearía nuevos blancos y no podría limitarse a los «buenos».
- **Salt Typhoon (2024).** En el otoño de 2024 funcionarios de Estados Unidos reconocieron que un grupo de intrusos, al que atribuyen origen chino, había comprometido a varias operadoras, incluidos sistemas usados para atender interceptaciones legales ordenadas por jueces (los de la ley CALEA, *Communications Assistance for Law Enforcement Act*). Es decir, el acceso construido para los buenos fue la puerta de entrada.

*Diagrama: **Una puerta solo para los buenos: ¿existe?** A la izquierda, cifrado de extremo a extremo: solo Ana y Beto tienen las llaves. A la derecha, la misma comunicación con una llave extra de acceso excepcional: la autoridad puede leer con orden, pero esa llave es un objetivo para quien la robe, la filtre o la compre. Abajo, lo que dicen los dos lados.* ([ver el diagrama](https://aaramirez.github.io/etica-de-la-computacion/06-privacidad-y-vigilancia.html#06-diagrama-6))

La discusión se mueve hoy a la **inspección en el dispositivo** (*client-side scanning*): en lugar de abrir el cifrado, el teléfono revisa antes de cifrar si una imagen coincide con una lista de material de abuso infantil. En agosto de 2021 Apple anunció un sistema así para fotos en iCloud; tras críticas de especialistas y de organizaciones de derechos, lo pospuso y en diciembre de 2022 lo abandonó, y anunció cifrado de extremo a extremo para esas fotos. Propuestas similares se debaten en la Unión Europea y en otros países; las leyes cambian rápido y aquí no se asesora. El argumento a favor es proteger a niños; el argumento en contra, que un mecanismo que revisa contenidos en cada teléfono se puede ampliar a otros fines (política, religión, cualquier lista).

**¿Hay consenso?** Hay uno técnico, entre especialistas: no se conoce una forma de dar acceso excepcional solo a los buenos sin debilitar a todos. No hay uno social: cuánto riesgo aceptar para investigar delitos graves, y quién decide, es un debate político legítimo. Lo que sí es tu terreno profesional: **no construir una puerta trasera sin saber quién más podrá usarla**, y decir con claridad lo que la ingeniería puede y no puede garantizar.

## Privacidad desde el diseño en la app de reparto (las leyes y su aplicación están en Protección de datos)

La **privacidad desde el diseño** (*privacy by design*) es la idea de que la protección se construye en el sistema desde el principio, no se añade después. La comisionada de privacidad de Ontario, Ann Cavoukian, la formuló en siete principios: ser proactivo y no reactivo; la privacidad como configuración por defecto; incorporada al diseño; funcionalidad completa (suma positiva, no «privacidad o servicio»); seguridad de extremo a extremo; visibilidad y transparencia; y respeto por la persona usuaria. Cómo se aplica y qué exigen las leyes (por ejemplo, la «protección de datos desde el diseño y por defecto») está en [Privacidad desde el diseño](https://aaramirez.github.io/proteccion-de-datos/12-privacidad-desde-el-diseno.html). Aquí se traduce a decisiones de la app, usando las ideas de este capítulo.

Hoy la app de repartidores envía la ubicación **cada 5 s** mientras el repartidor está conectado, y la de clientes solo al pedir. Con los cinco parámetros, estas son decisiones que puedes proponer como desarrolladora del equipo:

| Decisión | Qué flujo protege | Qué pierde |
|---|---|---|
| Que el repartidor vea la dirección exacta solo mientras el pedido está activo y no después | Principio de transmisión (la dirección no queda en su teléfono) | Poder resolver reclamos sin pedir la dirección otra vez |
| Guardar el barrio y no la dirección exacta para las recomendaciones | Tipo de información (menos específico) | Algo de precisión en recomendaciones |
| Quitar de los eventos de analítica la categoría del restaurante y las porciones | Tipo (las inferencias sensibles) | Un poco de detalle para el equipo de producto |
| Revisar cada SDK y quitar el que envía más de lo necesario | Receptor (terceros) | Alguna métrica que daba el SDK |
| Registro y revisión de cada consulta de soporte al historial de una persona | Emisor y principio (el empleado curioso del lab) | Algo de velocidad en el soporte |
| Un panel donde la persona ve y borra su historial y sus ubicaciones | Control (Westin) | Datos de entrenamiento y de recomendaciones |
| Agregar los pedidos antiguos (por barrio y mes) en lugar de guardarlos uno a uno | Tipo y principio (el perfil individual desaparece) | Historial personal para el soporte |

Cada fila tiene un costo, y por eso una decisión de diseño es una decisión ética: alguien (producto, negocio, tecnología) acepta perder algo para que otra persona (Pilar) no corra un riesgo. El *principio de funcionalidad completa* de Cavoukian pide buscar diseños en que no haya que elegir. Cuando sí hay que elegir, el método del capítulo 2 ayuda: hechos, partes afectadas, opciones, marcos y decisión, y dejar por escrito qué se decidió y por qué. Qué plazos y bases legales aplican a cada dato depende del lugar; para el rastreo de ubicación de repartidores y clientes, el capítulo 12, [Caso integrador](https://aaramirez.github.io/etica-de-la-computacion/12-caso-integrador.html), vuelve con una decisión completa, y la mirada del trabajador (el repartidor cuya ubicación se registra cada 5 s mientras trabaja) está en el capítulo 8, [Trabajo, automatización y economía de plataformas](https://aaramirez.github.io/etica-de-la-computacion/08-trabajo-y-automatizacion.html).

> **En la práctica.** **Dónde vive esto hoy.** Para revisar qué envía una app o una web se usa la pestaña de red de las herramientas del navegador, proxies de inspección como mitmproxy, y listas de bloqueo de rastreadores. Las plataformas móviles exigen declarar los datos recogidos (las «etiquetas de privacidad» de la tienda de Apple y la sección de seguridad de datos de Google Play). Para dar a las personas control sobre sus datos hay paneles de «descarga y borra tu información», y para limitar lo guardado, la agregación y los plazos de retención. La Electronic Frontier Foundation publica guías de autodefensa (`ssd.eff.org`). Son ejemplos públicos; lo importante es preguntar quién recibe qué y para qué.

## La idea clave

La privacidad no es esconder algo malo: es que la información circule por los caminos que su contexto permite. Un dato apropiado en un flujo puede ser una violación en otro, y los metadatos (hora, lugar, frecuencia) cuentan una vida sin leer una palabra; quitar el nombre no anonimiza, y una inferencia no es un hecho. La vigilancia viene del Estado (Snowden, 2013) y de las empresas (el excedente conductual y la subasta de atención), y la promesa de una puerta trasera «solo para los buenos» choca con el consenso técnico de que no se puede garantizar. Diseñar con privacidad es elegir qué se guarda, a quién se envía y por cuánto tiempo, y asumir lo que cada elección cuesta. La privacidad depende del contexto: un dato apropiado en un flujo puede ser una violación en otro.

## Pruébate

### Pruébate

- **¿Qué diferencia hay entre la teoría del control de Westin y la integridad contextual de Nissenbaum?**
  Respuesta: El control pregunta quién decide sobre los datos de una persona; la integridad contextual pregunta si el flujo respeta las normas del contexto en que el dato se dio, con cinco parámetros (sujeto, emisor, receptor, tipo y principio de transmisión).
- **Un amigo dice «yo no tengo nada que esconder». Da dos respuestas que no dependan de que él esconda algo malo.**
  Respuesta: Por ejemplo, el efecto inhibidor (se actúa distinto al saberse vigilado), el poder desigual (otros ven tu vida y tú no ves el uso), los errores en los datos y que tus datos hablan también de otras personas.
- **En el mes de Pilar, tres días laborales sin pedidos a Centro y sopas a casa. ¿Qué infiere un analista y por qué no es un hecho?**
  Respuesta: Que faltó a la oficina, quizá por enfermedad; pero puede ser un viaje, un permiso o un feriado. Una inferencia es una hipótesis y tratarla como hecho puede perjudicar a la persona.
- **¿Por qué quitar el nombre de un historial de pedidos no lo anonimiza?**
  Respuesta: Porque combinaciones como casa y oficina más horario describen un patrón casi único, y con un solo dato externo se reidentifica a la persona.
- **Cambia un parámetro del flujo «el repartidor ve la dirección para entregar» para que viole la norma, y nombra el parámetro.**
  Respuesta: Por ejemplo, el principio: que el repartidor la conserve semanas después; o el receptor: que la reciba una aseguradora.
- **¿Qué consenso técnico existe sobre las «puertas traseras solo para los buenos» y qué sigue siendo una discusión política?**
  Respuesta: El consenso técnico es que no se conoce una forma de dar acceso excepcional que no debilite a todos (Dual_EC_DRBG, Juniper, «Keys Under Doormats», Salt Typhoon); cuánto riesgo aceptar para investigar delitos graves es una decisión social abierta.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la privacidad diferencial y cómo permite publicar estadísticas sin revelar a individuos?
   Pista: busca «differential privacy epsilon Dwork».
2. ¿Qué es k-anonimato y por qué falló en el caso de los datos de búsqueda publicados por AOL en 2006?
   Pista: busca «k-anonymity AOL search data release 2006».
3. ¿Cómo funciona el protocolo Signal y qué es el secreto hacia adelante?
   Pista: busca «Signal protocol double ratchet forward secrecy».
4. ¿Qué es una prueba de conocimiento cero (*zero-knowledge proof*) y cómo permitiría verificar un dato, como ser mayor de edad, sin entregarlo?
   Pista: busca «zero-knowledge proof age verification».
5. ¿Qué campos trae una oferta (*bid request*) del protocolo OpenRTB y cuáles de ellos identifican a la persona?
   Pista: busca «OpenRTB bid request fields device user».
6. ¿Qué es la huella del navegador (*browser fingerprinting*) y en qué se diferencia de las cookies?
   Pista: busca «browser fingerprinting vs cookies».

## Para saber más

### Para saber más

- [Wikipedia, «The Right to Privacy» (Warren y Brandeis, 1890)](https://en.wikipedia.org/wiki/The_Right_to_Privacy_(article%29) · el origen de «estar a solas», en inglés
- [Wikipedia, «Contextual integrity»](https://en.wikipedia.org/wiki/Contextual_integrity) · la teoría de Nissenbaum y sus cinco parámetros, en inglés
- [De Montjoye y otros, «Unique in the Crowd» (Scientific Reports, 2013)](https://www.nature.com/articles/srep01376) · los cuatro puntos que identifican al 95 %, en inglés
- [Mayer, Mutchler y Mitchell, «Evaluating the privacy properties of telephone metadata» (PNAS, 2016)](https://pmc.ncbi.nlm.nih.gov/articles/PMC4878528) · el estudio de Stanford, en inglés
- [The Guardian, «NSA collecting phone records of millions of Verizon customers daily» (6 jun. 2013)](https://www.theguardian.com/world/2013/jun/06/nsa-phone-records-verizon-court-order) · la primera revelación, en inglés
- [Wikipedia, «ACLU v. Clapper»](https://en.wikipedia.org/wiki/ACLU_v._Clapper) · la sentencia de 2015 sobre la recolección masiva, en inglés
- [Abelson y otros, «Keys Under Doormats» (2015)](https://dspace.mit.edu/handle/1721.1/97690) · el informe sobre el acceso excepcional, en inglés
- [Wikipedia, «Surveillance capitalism»](https://en.wikipedia.org/wiki/Surveillance_capitalism) · el concepto de Zuboff y sus críticas, en inglés
- [Electronic Frontier Foundation, Surveillance Self-Defense](https://ssd.eff.org/) · guías prácticas para proteger la privacidad, en inglés
