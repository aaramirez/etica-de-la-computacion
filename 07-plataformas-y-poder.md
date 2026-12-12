---
titulo: "Plataformas, mercados y poder"
curso: "Ética y sociedad de la computación"
posicion: "Capítulo 07 de 12"
url: https://aaramirez.github.io/etica-de-la-computacion/07-plataformas-y-poder.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Plataformas, mercados y poder

*Suscribirse a Reparto Plus toma 2 toques. Cancelarlo, en la versión de la app que hoy se discute en la empresa, toma 9: un enlace gris escondido en Cuenta › Pagos › Gestionar › Más opciones, una pantalla de «¿Seguro? Perderás 23,40 USD», una oferta, una encuesta obligatoria y una pregunta con doble negación. Ningún error de código hizo eso: lo diseñó alguien. Este capítulo mira a las plataformas como lo que son, mercados que alguien administra, y pregunta qué poder les da su tamaño, qué reglas ponen sobre quienes dependen de ellas y qué se les puede exigir.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/etica-de-la-computacion/07-plataformas-y-poder.html.

El material de Computación está en proceso de curado: puede tener errores.

## Efectos de red y por qué el ganador se queda con casi todo

Un teléfono solo no sirve para nada. El segundo teléfono lo vuelve útil para dos personas; el tercero, para tres, y cada línea nueva le agrega valor a todas las anteriores. Lo mismo pasa con una plaza de mercado: donde hay más vendedores llegan más compradores, y donde hay más compradores se instalan más vendedores. Nadie lo decide: el tamaño atrae tamaño.

> **Imagínalo así.** Piensa en dos plazas de mercado en el mismo barrio. Si una tiene un poco más de puestos, los compradores la prefieren; con más compradores, los vendedores la prefieren; con más vendedores, vuelven más compradores. Al cabo de un tiempo la otra plaza queda casi vacía y nadie fue «malo»: cada quien eligió la plaza más útil para sí. Una plataforma de software es esa plaza, con una diferencia: tiene dueño, y el dueño escribe las reglas.

Un **efecto de red** (*network effect*) ocurre cuando el valor de un servicio para cada usuario crece con el número de usuarios. Se distinguen dos tipos. En el **efecto directo** el valor viene de los usuarios del mismo lado: una red social vale más cuantos más amigos tienes en ella. En el **efecto indirecto** o **cruzado** (*cross-side*) viene del otro lado: Reparto Ejemplo vale más para un cliente cuantos más restaurantes tiene, y más para un restaurante cuantos más clientes. Un mercado con dos o más lados que se atraen así es un **mercado de dos lados** (*two-sided market*, o de varios lados), y las plataformas de reparto son de tres: clientes, restaurantes y repartidores.

*Diagrama: **Un mercado de tres lados.** Los clientes (900.000 activos al mes) quieren variedad y rapidez; los 6.500 restaurantes quieren pedidos; los 8.000 repartidores activos al mes quieren pedidos por hora. Cada flecha dice qué gana un lado por el tamaño de otro: más clientes dan más pedidos por local y por hora de reparto; más locales dan más variedad; más repartidores dan entregas más rápidas. Abajo, la diferencia entre efecto directo y cruzado: aquí casi todo es cruzado.* ([ver el diagrama](https://aaramirez.github.io/etica-de-la-computacion/07-plataformas-y-poder.html#07-diagrama-1))

Con efectos de red aparece un fenómeno que parece contradecir la intuición de que la competencia reparte los mercados. Hay una **masa crítica** (*critical mass*), un tamaño mínimo a partir del cual el servicio empieza a crecer solo, y un **punto de quiebre** (*tipping point*), el momento en que un competidor se hace tan grande que los usuarios de los otros se pasan en cadena. El resultado es un mercado en que el ganador se queda con casi todo (*winner-takes-most*). La regla de Metcalfe, que dice que el valor de una red crece con el número de parejas posibles de usuarios, $n(n-1)/2$, es una aproximación famosa y discutida: sirve para intuir el crecimiento cuadrático, no para calcular un valor real (sus críticos sostienen que crece más bien como $n\log n$).

El ciclo se ve en cinco pasos. Más restaurantes dan más variedad; la variedad atrae clientes; más clientes dan más pedidos por hora; con más pedidos por hora los repartidores esperan menos y entran más; con más repartidores las entregas son rápidas, y eso atrae más clientes y más locales.

*Diagrama: **El ciclo que se refuerza solo.** Cinco pasos numerados, de más restaurantes a más repartidores, y una flecha punteada que cierra el ciclo: las entregas rápidas y la variedad vuelven a atraer clientes y locales. Abajo, los tres casos: cuando el ciclo gira hacia adelante, el líder crece más rápido cuanto más grande es; cuando gira hacia atrás, quien pierde un lado pierde los otros dos; y los frenos: usar dos apps, cambiar con poco costo y mercados que son locales por ciudad.* ([ver el diagrama](https://aaramirez.github.io/etica-de-la-computacion/07-plataformas-y-poder.html#07-diagrama-2))

Lo que frena el ciclo es lo que el laboratorio mueve con deslizadores. El **multihoming** (usar dos o más plataformas a la vez) es el principal: un restaurante que está en las dos apps y un repartidor que tiene las dos abiertas no se «pasan» de un lado a otro, así que el efecto no se acumula. El **costo de cambio** (*switching cost*), lo que se pierde al irse (el historial, los contactos, los puntos), lo refuerza. Y el carácter **local** del reparto lo limita: ganar en una ciudad no gana la siguiente.

> **Laboratorio interactivo: Efectos de red: simula dos apps de reparto que compiten y mira cuándo una se queda con todo el mercado**
>
> Reparto Ejemplo (A) y Rápido Ejemplo (B) compiten por clientes y por restaurantes durante 60 semanas. Mueve la fuerza del efecto cruzado, la cuota inicial, el subsidio de B y la proporción de usuarios con las dos apps, o prueba los cuatro escenarios, y mira cuándo una de las dos pasa del 90 %. Cambia la semilla para ver que cerca del punto de quiebre el resultado depende del azar.
>
> Dos apps compiten en Ciudad Ejemplo: Reparto Ejemplo (A) y Rápido Ejemplo (B). Cada semana, una parte de los clientes y de los restaurantes reconsidera dónde estar. Cada lado se mueve hacia donde está el otro lado. Los valores son un modelo con semilla, no datos de mercado.
>
> Se usa en la página: https://aaramirez.github.io/etica-de-la-computacion/07-plataformas-y-poder.html#07-lab-1

¿Es malo que el ganador se quede con casi todo? No por sí mismo: los usuarios eligieron una plataforma más útil. El problema aparece después. Un restaurante de Ciudad Ejemplo que no puede dejar la app dominante tampoco puede negociar su comisión de 25 %; un repartidor sin alternativa acepta las reglas de asignación que le pongan. La eficiencia de la red y el poder sobre quienes dependen de ella vienen juntos, y casi todo lo que sigue en el capítulo trata de ese poder.

### Práctica (en la terminal): Cuenta las conexiones de una red y simula un punto de quiebre

Con Python (el mismo de los demás capítulos) vas a comparar cómo crece el valor de dos redes según la regla de Metcalfe y a simular dos apps que se llevan usuarios según el tamaño de cada una. Guarda el programa como `red.py`; usa solo la biblioteca estándar.

```
import random
for n in (10, 100, 1000, 10000):
    print(n, n * (n - 1) // 2)
random.seed(1)
a, b = 55, 45
for semana in range(60):
    pa = (a / (a + b)) ** 2
    pb = (b / (a + b)) ** 2
    paso = 10 * (pa - pb) / (pa + pb)
    a += paso + random.uniform(-1, 1)
    b -= paso
    a, b = max(a, 1), max(b, 1)
print(round(100 * a / (a + b), 1))
```

```
# Windows (PowerShell)
python red.py

# macOS y Linux
python3 red.py
```

1. Mira cuántas parejas hay entre 10, 100, 1.000 y 10.000 usuarios, y compara cuánto crece el número de usuarios y cuánto el de parejas.
2. Cambia `a, b = 55, 45` por `50, 50` y por `45, 55`, y repite.
3. Cambia `random.seed(1)` por otras semillas y mira si cambia quién gana cuando parten parejos.

**Qué observar:** al multiplicar por 10 los usuarios, las parejas se multiplican casi por 100: el valor se acelera con el tamaño. En la simulación, una ventaja inicial de 10 puntos se vuelve casi el 100 % del mercado, y con 50 y 50 el ganador lo decide el azar. Es el mismo punto de quiebre del laboratorio, escrito en diez líneas.

## La plataforma como intermediario y como competidor

Una plataforma que solo pone en contacto a las partes cobra por ese servicio. Pero la plataforma ve todo: qué platos se piden, a qué hora, en qué barrio, cuánto se demora cada restaurante. Esa información vale mucho. Y ahí está la tentación: usar lo que se aprende de los terceros para competir contra ellos. En Reparto Ejemplo se vería así: Mauricio Quiroga ve que en Mirador las hamburguesas de cierto restaurante se piden más los viernes a las 9 de la noche, y propone abrir una cocina propia («Reparto Cocina») en ese barrio, con el mismo plato y, de paso, mejor posición en la lista.

Dos prácticas hacen concreto el problema. La **autopreferencia** (*self-preferencing*) es poner los productos propios en un lugar privilegiado del ranking. El **uso de datos no públicos de terceros** es lo del ejemplo de Mauricio: ver lo que un socio vende y copiarlo. Ninguna es ilegal de por sí en todas partes, pero ambas cambian la relación: el intermediario deja de ser neutral y se vuelve rival de quien le paga.

> **Un caso real.** La Comisión Europea abrió en julio de 2019 una investigación contra Amazon por el uso de datos no públicos de los vendedores independientes de su tienda para su propio negocio de venta. En noviembre de 2020 le envió un pliego de objeciones y abrió una segunda investigación sobre las reglas de la «Buy Box» (el recuadro de compra destacado) y del programa Prime, que favorecían a su propia oferta y a los vendedores que usaban su logística. En diciembre de 2022 la Comisión aceptó compromisos de Amazon y los hizo vinculantes: no usar los datos no públicos de los vendedores independientes en su negocio de venta, dar el mismo trato a las ofertas en la Buy Box (con una segunda Buy Box) y dejar que los vendedores Prime elijan su transportista. Se cerraron sin multa y sin que la Comisión concluyera que hubiera infracción.

Hay una defensa honesta de la integración: una plataforma que lanza su propio producto a veces mejora el servicio, baja precios o llena un hueco que los terceros no cubrían, y los clientes se benefician. Y una objeción: cuando el árbitro del partido juega, los demás jugadores pueden perder aunque jueguen mejor. Los cinco marcos del [capítulo 2](https://aaramirez.github.io/etica-de-la-computacion/02-marcos-eticos.html) dan lecturas distintas. Las **consecuencias** pesan el beneficio de los clientes frente al daño a los restaurantes y a la competencia futura. Los **deberes** preguntan si la plataforma prometió neutralidad y la rompe. El **contrato** invita al velo: si no supieras si serás el restaurante o la plataforma, ¿qué regla elegirías? La **virtud** pregunta qué haría una empresa honesta con datos que le confiaron para otra cosa, y el **cuidado** mira al restaurante pequeño, que depende de la app y no tiene cómo reclamar.

> **En la práctica.** **La cocina propia.** Mauricio le pidió al equipo de datos una lista de los platos más pedidos por barrio para elegir la ubicación de «Reparto Cocina». Una desarrolladora del equipo preguntó qué restaurantes aparecían en la consulta. Eran socios actuales. La abogada de la empresa propuso tres reglas: la consulta solo usa datos agregados y de la ciudad completa, nunca de un restaurante identificable; la cocina propia aparece en la lista con la etiqueta «Reparto Cocina» y sin ventaja de posición, y los restaurantes se enteran del programa antes de que arranque. Mauricio aceptó las dos primeras y discutió la tercera. Acordaron escribir las tres como regla interna y revisarlas a los seis meses.

La pregunta práctica para quien escribe el código es concreta: ¿esta consulta, este campo de ordenamiento, esta tabla de permisos, hace que los datos de un socio lleguen al equipo que compite con él? Es una decisión de diseño de acceso a los datos, y se resuelve en el código antes que en el reglamento.

## Moderación de contenido: escala, errores y libertad de expresión

Reparto Ejemplo no es una red social, pero tiene contenido de terceros: reseñas de clientes, fotos de platos, comentarios sobre repartidores y descripciones que escriben los restaurantes. Alguien tiene que decidir qué se publica. **Moderar contenido** (*content moderation*) es aplicar reglas sobre lo que los usuarios publican: retirar, ocultar, etiquetar o reducir su alcance.

Moderar a escala obliga a una mezcla de máquina y personas. Un filtro automático (reglas de palabras, un clasificador, comparación por huellas digitales con material ya conocido) revisa todo y decide lo claro; lo dudoso va a una cola de revisión humana; lo que se retira se le informa a la persona, que puede apelar; y la plataforma publica cuántas retiradas hizo. Cada paso introduce errores.

*Diagrama: **Moderar una reseña: de la publicación a la apelación.** Siete pasos: se escribe, un filtro automático puntúa, lo claro se publica o se bloquea, lo dudoso va a una revisión humana, el usuario recibe un aviso con motivo, puede apelar ante otra persona y todo se resume en un informe público. A la izquierda, dónde se rompe: falsos positivos (se borra algo legítimo) y falsos negativos (se publica algo dañino).* ([ver el diagrama](https://aaramirez.github.io/etica-de-la-computacion/07-plataformas-y-poder.html#07-diagrama-3))

El error es inevitable por una razón de escala. Si de 120.000 pedidos al día solo una cuarta parte deja reseña, son 30.000 textos diarios; un filtro con un 99 % de acierto se equivoca en 300 cada día. Y los dos errores no cuestan lo mismo: un **falso positivo** (*false positive*, algo legítimo que se bloquea) silencia a alguien; un **falso negativo** (*false negative*, algo dañino que pasa) deja un daño a la vista. Bajar uno sube el otro: ese equilibrio es una decisión de valores, no solo técnica.

> **Un caso real.** En septiembre de 2016 Facebook retiró de la cuenta de un escritor noruego la fotografía de la niña desnuda que huye de un ataque con napalm en Vietnam, tomada por Nick Ut en 1972 y ganadora de un Pulitzer, porque sus reglas prohibían las imágenes de menores desnudos. El editor del diario noruego Aftenposten publicó una carta abierta dirigida al fundador de la empresa, y el caso creció cuando también se retiró la publicación de la primera ministra de Noruega. Facebook restituyó la imagen y dijo que había reconocido su valor histórico. El caso se cita porque muestra el límite de una regla aplicada sin contexto: la misma imagen puede ser una infracción o un documento histórico, y un filtro, o una persona con segundos para decidir, no lo distingue.

La **libertad de expresión** (*freedom of expression*) entra por dos lados. Por un lado, una plataforma privada no es el Estado: puede fijar reglas sobre su propio espacio, y retirar spam, acoso o fraude también protege la expresión de otros. Por el otro, cuando unas pocas plataformas son el lugar donde se habla, sus reglas pesan casi como las de una plaza pública. Dos respuestas de la práctica merecen conocerse. Los **Principios de Santa Clara** (*Santa Clara Principles*, 2018, de organizaciones de la sociedad civil y expertos) piden tres cosas: cifras de lo que se retira, aviso a cada persona con el motivo y una vía de apelación. Y algunas empresas han creado órganos externos, como el Consejo asesor de contenido de Meta (*Oversight Board*, 2020), que revisan casos y fijan criterio, con una autoridad que sigue en discusión.

Moderar no es solo borrar: se puede reducir el alcance, etiquetar, poner fricción antes de compartir o dejar que decida una comunidad. Ocultar sin avisar (*shadow ban*) evita el conflicto, pero le quita a la persona el derecho a saber y a apelar.

Para quien escribe el código de Reparto Ejemplo hay tres decisiones concretas. Una reseña que nombra a un repartidor, ¿se filtra por datos personales o se deja por interés del cliente? ¿La retirada se le explica a quien reseñó? ¿Quién revisa las apelaciones, y con qué plazo? Cada una es una regla de diseño, y las tres pesan sobre personas.

## Responsabilidad de los intermediarios: la sección 230 y la Ley de Servicios Digitales europea

Si alguien publica una calumnia en una reseña, ¿responde quien la escribió, la plataforma, o los dos? La respuesta de cada país define qué plataformas pueden existir. Dos reglas sirven de contraste, y aquí se explican como ejemplos, sin dar asesoría legal.

En **Estados Unidos**, la **sección 230** (*Section 230*) de la Ley de Decencia en las Comunicaciones (*Communications Decency Act*) de 1996 dice, en su parte (c)(1), que ningún proveedor de un servicio informático interactivo será tratado como editor o emisor de lo que publica otra persona. Nació como respuesta a dos fallos de los años noventa: en uno, un servicio que no moderaba no fue considerado responsable (*Cubby contra CompuServe*, 1991); en el otro, un tribunal de Nueva York trató a un servicio como editor, y por tanto responsable, justamente porque moderaba (*Stratton Oakmont contra Prodigy*, 1995). La ley quiso que moderar no te hiciera responsable de todo: la parte (c)(2) protege la retirada de contenido de buena fe. Un tribunal federal de apelaciones leyó la norma de forma amplia en *Zeran contra America Online* (1997). Tiene excepciones: el derecho penal federal, la propiedad intelectual y, desde 2018 (la ley FOSTA, *Fight Online Sex Trafficking Act*), el tráfico sexual. En 2023 la Corte Suprema, en *Gonzalez contra Google*, tuvo ocasión de precisar su alcance frente a las recomendaciones algorítmicas y resolvió sin pronunciarse sobre ella.

En la **Unión Europea**, la **Ley de Servicios Digitales** (*Digital Services Act*, DSA, Reglamento (UE) 2022/2065) mantiene una exención de responsabilidad, pero condicionada: la plataforma no responde por el contenido ilegal de terceros mientras no tenga conocimiento efectivo de él, y debe actuar con diligencia al saberlo. A cambio impone un proceso: un mecanismo para avisar de contenido ilegal, una explicación de cada retirada («declaración de motivos»), un sistema de apelación interna y informes de transparencia. Las plataformas muy grandes (45 millones o más de usuarios en la Unión) además evalúan riesgos y se someten a auditorías. Entró en vigor en noviembre de 2022 y se aplica a todas las plataformas desde febrero de 2024; las multas llegan al 6 % de la facturación mundial anual.

*Diagrama: **Dos maneras de repartir la responsabilidad.** A la izquierda, la sección 230 de Estados Unidos: no se trata a la plataforma como autora de lo que publican terceros, puede moderar de buena fe y no tiene obligaciones de proceso. A la derecha, la DSA de la Unión Europea: exención condicionada a actuar al saber de un contenido ilegal, con notificación, motivos, apelación, informes, prohibición de ciertos patrones oscuros y obligaciones extra para las muy grandes. Seis filas comparan quién responde, la moderación, el proceso, el diseño, las grandes y las excepciones.* ([ver el diagrama](https://aaramirez.github.io/etica-de-la-computacion/07-plataformas-y-poder.html#07-diagrama-4))

Otros países, como Brasil con su Marco Civil da Internet (2014), eligen caminos propios. Lo que importa no es memorizar artículos, sino ver el patrón: cuanto más dice la ley que una plataforma debe responder por lo que aloja, más incentivo tiene a filtrar de más, y cuanto menos, a filtrar de menos. Ninguna regla elimina el dilema: lo reparte.

### Práctica (en el navegador): Mira cuántas retiradas explican las plataformas en la base de transparencia de la DSA

Abre `https://transparency.dsa.ec.europa.eu/`, un sitio público de la Comisión Europea, sin registro, donde las plataformas publican una «declaración de motivos» por cada decisión de moderación. No descargues nada: solo mira el panel (*Dashboard*) y el buscador.

1. En el panel, anota cuántas declaraciones aparecen en el periodo mostrado y qué porcentaje de las decisiones es «totalmente automatizado».
2. Mira qué categorías de infracción son las más frecuentes y qué tipo de restricción se aplica más (retirar, desactivar el acceso, otras).
3. Entra al buscador y mira los campos que tiene cada declaración (motivo, base legal, si fue automática, si hubo apelación).

**Qué observar:** las cifras son enormes (muchísimas decisiones de moderación acumuladas), con una parte importante tomada por máquinas. Ahí se ve la escala del capítulo: casi nadie revisa a mano. Fíjate también en qué dice cada declaración de la persona afectada: es el mecanismo que la DSA pone para que la persona pueda entender y apelar.

## Patrones oscuros y diseño persuasivo

Una interfaz siempre persuade: pone un botón más grande que otro, ordena una lista, elige qué viene premarcado. Eso no es malo; un **empujón** (*nudge*, la expresión de Thaler y Sunstein) puede ayudarte a ahorrar o a donar órganos. Se vuelve problema cuando la persuasión juega contra el interés de quien la recibe. Un **patrón oscuro** (*dark pattern*, también llamado patrón engañoso o *deceptive pattern*) es un diseño de interfaz que engaña o manipula para que la persona haga algo que no habría elegido. El término lo acuñó Harry Brignull en 2010, y su sitio `deceptive.design` mantiene hoy una taxonomía de 18 tipos. Cass Sunstein usa otro nombre para una de sus formas más comunes: *sludge*, la fricción que se pone para que no hagas algo.

> **Imagínalo así.** Una tienda con una puerta de entrada ancha y una salida que se abre sola, y otra con una entrada ancha y una salida tras tres pasillos con vendedores que te piden que te quedes. Las dos pueden vender lo mismo; solo en la segunda sales con la sensación de que alguien decidió que costara más irse. La interfaz de cancelación hace de pasillo.

Los más comunes aparecen en el flujo de cancelación de la app A, y todos tienen nombre:

- **Difícil de cancelar** (*hard to cancel*, o *roach motel*): entrar es fácil, salir es difícil. El enlace está escondido en «Cuenta › Pagos › Gestionar › Más opciones», en gris y letra pequeña.
- **Presión emocional** (*confirmshaming*): «¿Seguro? Perderás 23,40 USD de ahorro». Informar de lo que se pierde es honesto cuando es exacto; usarlo como amenaza para frenar la decisión es el truco.
- **Interferencia visual** (*visual interference*): el botón «Mantener mis beneficios» es grande y de color; «Continuar con la cancelación» es gris y chico. La interfaz decide por quien se apura.
- **Obstrucción y acción forzada** (*obstruction*, *forced action*): la oferta de «3 meses a 2,49» interrumpe la salida y la encuesta es obligatoria para poder irse.
- **Preselección** (*preselection*): la casilla «Avisarme de ofertas» viene marcada.
- **Palabras que confunden** (*trick wording*): la confirmación «¿No quieres dejar de ahorrar?» con doble negación; para cancelar hay que responder «No».

*Diagrama: **Suscribirse: 2 toques. Cancelar: 9 toques en 9 pantallas.** Arriba, el flujo de suscripción: un aviso y un botón. Abajo, el de cancelación: Cuenta, Pagos, Gestionar, Más opciones (enlace gris escondido), «¿Seguro?» con botones asimétricos, una oferta, una encuesta obligatoria con una casilla premarcada, una confirmación con doble negación y, por fin, el aviso final. Mientras más oscuro el recuadro, más fricción. Debajo, el rediseño justo: cancelar en 2 pasos.* ([ver el diagrama](https://aaramirez.github.io/etica-de-la-computacion/07-plataformas-y-poder.html#07-diagrama-5))

La investigación y los reguladores han medido el fenómeno. Un estudio de 2019 (Mathur y colaboradores) rastreó unos 11.000 sitios de compras y encontró 1.818 casos de patrones oscuros en 1.254 de ellos, cerca del 11 % del total, y también 22 empresas que los venden como herramienta lista. La Unión Europea prohíbe en la DSA que las plataformas en línea diseñen sus interfaces para engañar o manipular, y desde 2026 exige en los contratos a distancia una función clara para desistir. En Estados Unidos, la Comisión Federal de Comercio (*Federal Trade Commission*, FTC) publicó en 2022 un informe sobre estos patrones y aplica la ley de 2010 sobre compras en línea (ROSCA, *Restore Online Shoppers' Confidence Act*).

> **Un caso real.** En junio de 2023 la FTC demandó a Amazon y a tres de sus directivos: según la demanda, la empresa había usado interfaces confusas para inscribir a clientes en Prime sin su consentimiento claro y había hecho muy difícil cancelar la suscripción. La empresa negó haber actuado mal. El juicio empezó en septiembre de 2025 y, a los pocos días, las partes llegaron a un acuerdo: 2.500 millones de dólares, 1.000 millones en una multa civil, que según los informes fue la mayor de la historia en un caso por violar una norma de la FTC, y 1.500 millones en reembolsos a unos 35 millones de clientes, sin que Amazon admitiera la infracción. También debe ofrecer una vía de cancelación comparable a la de inscripción. Una organización de consumidores señaló que el acuerdo no define con claridad qué es una vía «simple». El caso fijó un precio al diseño de salida difícil.

El laboratorio pone el flujo en una maqueta, con los trucos escondidos entre elementos normales, para que los cazes.

> **Laboratorio interactivo: Caza de patrones oscuros: recorre el flujo de cancelación de la suscripción de la app y marca cada truco**
>
> Recorre la maqueta de la app A y cuenta los toques, pasa al modo «Cazar trucos» y marca cada elemento que te parezca un truco (cuidado: hay elementos normales). Al revisar ves los siete trucos, su gravedad, lo que se te escapó y lo que marcaste de más, una estimación de cuánto cuesta la fricción y cómo juzga cada marco del capítulo 2. Después mira el flujo justo, de 2 pasos.
>
> Esta es la pantalla de cancelación de Reparto Plus en la app A (maqueta). Primero navega con el modo «Navegar» y cuenta los toques. Después pasa a «Cazar trucos» y toca cada elemento que te parezca un truco: queda marcado. Puedes quitar la marca tocándolo otra vez.
>
> Se usa en la página: https://aaramirez.github.io/etica-de-la-computacion/07-plataformas-y-poder.html#07-lab-2

Hay una frontera difícil: no todo lo que retiene es oscuro. Una oferta de retención que se puede rechazar con un toque es una práctica comercial normal; una pregunta de motivo opcional es investigación de producto. La línea se traza con tres pruebas que sirven de lista de revisión. La **simetría**: ¿salir cuesta lo mismo que entrar? La **claridad**: ¿una persona apurada entiende qué hace cada botón? El **consentimiento**: ¿lo que se activa es lo que la persona pidió? Un diseño que falla las tres no es persuasión, es manipulación.

> **En la práctica.** **La mejora de retención.** A Mauricio le preocupa que la cancelación de Reparto Plus sea alta, y pidió «mejorar la retención» del flujo. El equipo de producto le llevó una propuesta con los siete elementos del laboratorio: el enlace gris, la pantalla de pérdida, los botones asimétricos, la oferta, la encuesta obligatoria, la casilla premarcada y la confirmación con doble negación. Tú, la desarrolladora nueva, eres quien los programa. Preguntaste cuánto de la retención de hoy vendría de gente que quiere quedarse y cuánto de gente que no encuentra cómo irse. Nadie lo sabía. La abogada de la empresa dijo que en varios países un flujo así puede ser sancionado. Rubén Mejía, el director de operaciones, recordó que cada suscriptor que se queda sin querer es un cliente que después reclama en soporte. El equipo acordó conservar la oferta (rechazable con un toque) y la encuesta (opcional), y quitar el resto.

### Práctica (en el navegador): Cuenta los toques para cancelar un servicio tuyo, sin cancelarlo

Elige una suscripción que ya tengas (música, video, un gimnasio, un servicio en línea). Mide cuántos toques o clics tomaría cancelarla y cuántos tomó suscribirse (búscalo en el sitio, sin pagar nada). **No cancelas nada:** te detienes antes del botón final. Abre además `https://deceptive.design/types` y lee la lista de tipos.

1. Anota cada pantalla desde la inicial hasta el último paso antes de confirmar, y qué texto o botón tiene cada una.
2. Para cada pantalla, pregúntate: ¿qué botón es más grande o más coloreado?, ¿qué casillas vienen marcadas?, ¿hay doble negación?
3. Haz la prueba de simetría: toques para suscribirse contra toques para cancelar.

**Qué observar:** si salir cuesta bastante más que entrar, ya viste el patrón «difícil de cancelar». Compara con los siete trucos del laboratorio: puede que encuentres tres o cuatro. Si el servicio permite cancelar en pocos pasos y con claridad, también es un resultado: un buen ejemplo para citar.

Para quien programa, hay una regla simple: si no te atreverías a explicarle a la persona, de frente, por qué el botón es así, probablemente es un patrón oscuro. La parte de la responsabilidad profesional (qué hacer cuando te piden programarlo) está en el [capítulo 3](https://aaramirez.github.io/etica-de-la-computacion/03-etica-profesional.html); el diseño de interacción que evita estos patrones, en [Interacción humano-computador](https://aaramirez.github.io/interaccion-humano-computador/07-diseno-de-interaccion.html).

## Competencia, interoperabilidad y portabilidad

Si una plataforma tiene el poder del ganador, ¿qué hace falta para que los usuarios y los competidores tengan una salida? Hay dos ideas técnicas. La **portabilidad** (*portability*) es poder llevarte tus datos a otro servicio: un botón «descargar mis datos» en un formato abierto (como JSON, texto estructurado, o CSV, tabla en texto). En la Unión Europea el Reglamento General de Protección de Datos (RGPD) la reconoce como derecho (art. 20) para los datos que la persona entregó, y en la práctica se apoya en iniciativas como Google Takeout y en estándares abiertos. La **interoperabilidad** (*interoperability*) es que servicios distintos se hablen por un protocolo común, de modo que cambiar de proveedor no te deje aislado.

*Diagrama: **Silos contra protocolos comunes.** A la izquierda, tres plataformas cerradas: cada una con sus usuarios y sus reglas, sin puentes; cambiar significa perder los contactos y el historial. A la derecha, servidores que se hablan por un protocolo común (el del correo electrónico, el de las redes federadas) y permiten cambiar de proveedor sin perder a nadie. Debajo, la portabilidad: exportar los datos en un formato abierto, y las obligaciones del RGPD y de la Ley de Mercados Digitales.* ([ver el diagrama](https://aaramirez.github.io/etica-de-la-computacion/07-plataformas-y-poder.html#07-diagrama-6))

El ejemplo clásico es el correo electrónico: puedes tener una dirección en cualquier proveedor y escribirle a alguien de cualquier otro, porque todos hablan SMTP (*Simple Mail Transfer Protocol*, protocolo simple de transferencia de correo). La mensajería instantánea, en cambio, creció en silos: para hablar con alguien hay que estar en su aplicación. En redes sociales, el protocolo **ActivityPub** (*ActivityPub*, recomendación del W3C desde 2018) permite que servidores distintos intercambien publicaciones, y es la base de Mastodon y de otros servicios federados.

La ley ya empieza a pedir esto. La **Ley de Mercados Digitales** (*Digital Markets Act*, DMA, Reglamento (UE) 2022/1925) designa **guardianes de acceso** (*gatekeepers*), plataformas muy grandes que controlan puertas de entrada a los usuarios, y les impone obligaciones, entre ellas la interoperabilidad básica de la mensajería, la posibilidad de instalar aplicaciones de otras tiendas y la prohibición de ciertas autopreferencias. Se aplica desde mayo de 2023, y los primeros guardianes se designaron en septiembre de ese año.

Hay costos que conviene reconocer. La interoperabilidad entre servicios con cifrado de extremo a extremo es técnicamente difícil, y abrir una plataforma a otras puede abrir también puertas a spam y a abuso. La portabilidad de datos sin una buena identidad entre servicios puede exponer información de terceros (tus contactos). Son debates de diseño reales, no excusas: quien construye la plataforma decide, con su arquitectura, cuánta salida deja.

Para Reparto Ejemplo la pregunta es concreta: un restaurante que lleva años construyendo reseñas y un menú, ¿puede exportarlos? Un repartidor con 4,9 de calificación, ¿puede llevar su historial a otra app? En el [capítulo 8](https://aaramirez.github.io/etica-de-la-computacion/08-trabajo-y-automatizacion.html) esta última cuestión vuelve, porque la reputación de quien trabaja es un dato que la plataforma retiene y que el trabajador no puede mover.

## Los algoritmos de recomendación desde la equidad están en IA responsable

Parte del poder de una plataforma está en el orden de lo que muestra: qué restaurante aparece primero, qué oferta se ve, qué se recomienda. Un orden por defecto es una regla de mercado con consecuencias económicas. Un orden pagado debe distinguirse de uno ganado.

Cómo se mide si un sistema de recomendación trata de forma justa a grupos distintos (sesgo, equidad, auditoría) es un tema propio, que desarrolla el curso de IA responsable en [Sesgo y equidad](https://aaramirez.github.io/ia-responsable/02-sesgo-y-equidad.html). Aquí solo se necesita la idea: quien diseña el ranking diseña quién vende.

## La idea clave

Una plataforma es un mercado con dueño. Los efectos de red hacen que tienda a un ganador, y el ganador adquiere poder sobre quienes dependen de él: puede competir con sus socios usando sus datos, decidir qué se dice y qué se calla, fijar un precio de salida con una interfaz y ponerle costo al cambio. Ese poder se puede ejercer con transparencia y simetría, o con trampas. La ley empieza a pedir procesos (la DSA), prohíbe ciertos diseños y obliga a abrir puertas (el DMA). Pero casi todo se decide antes, en el código: en qué consulta se leen los datos, en qué botón se hace grande, en si salir cuesta lo mismo que entrar. Quien diseña la plataforma diseña las reglas para todos los que dependen de ella.

## Pruébate

### Pruébate

- **¿Qué diferencia hay entre un efecto de red directo y uno cruzado, y cuál domina en una app de reparto?**
  Respuesta: El directo viene de usuarios del mismo lado (más amigos en una red social); el cruzado, del otro lado (más restaurantes atraen clientes y viceversa). En una app de reparto domina el cruzado, entre tres lados.
- **En el laboratorio, ¿por qué subir la proporción de usuarios con las dos apps frena el ganador?**
  Respuesta: Porque quien usa las dos no se pasa de una a otra: el efecto de red de cada app se diluye y deja de acumularse sola.
- **¿Por qué una plataforma que ve los datos de sus socios y lanza un producto propio genera un conflicto de intereses?**
  Respuesta: Porque el intermediario pasa a competir con quienes le pagan, con ventaja de información (autopreferencia y uso de datos no públicos). La relación deja de ser neutral.
- **Un filtro automático tiene 99 % de acierto y revisa 30.000 reseñas al día. ¿Cuántas decide mal por día y por qué importa?**
  Respuesta: 300. Importa porque cada error es una persona silenciada o un daño visible, y bajar un tipo de error sube el otro: es una decisión de valores.
- **¿En qué se diferencian la sección 230 y la DSA en cuanto a obligaciones de proceso?**
  Respuesta: La 230 no impone avisos, motivos ni apelación; la DSA exige notificación de contenido ilegal, declaración de motivos, apelación interna, informes de transparencia y obligaciones extra para plataformas muy grandes.
- **Un flujo de cancelación tiene 7 puntos de fricción y cada uno hace desistir al 8 % de quienes quieren irse. ¿Qué porcentaje se queda sin querer?**
  Respuesta: $1 - 0{,}92^7 \approx 44{,}2\,\%$. De cada 1.000 personas, unas 442.
- **¿Qué tres pruebas separan la persuasión de la manipulación en una interfaz?**
  Respuesta: Simetría (salir cuesta como entrar), claridad (una persona apurada entiende cada botón) y consentimiento (lo activado es lo pedido).
- **¿Qué diferencia hay entre portabilidad e interoperabilidad?**
  Respuesta: La portabilidad es llevarte tus datos a otro servicio; la interoperabilidad es que servicios distintos se hablen por un protocolo común y puedas cambiar sin perder a nadie.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el abuso de posición dominante y qué conductas de una plataforma han sancionado las autoridades de competencia?
   Pista: busca «abuse of dominant position Article 102 TFEU platforms».
2. ¿Qué es una cláusula de paridad de precios (*price parity clause*) en una plataforma y por qué la han investigado las autoridades de competencia?
   Pista: busca «most favoured nation clause platforms competition».
3. ¿Qué es el *sideloading* (instalar aplicaciones fuera de la tienda oficial) y qué argumentos de seguridad y de competencia se oponen?
   Pista: busca «sideloading DMA security competition».
4. ¿Qué dice el Marco Civil da Internet de Brasil sobre la responsabilidad de las plataformas por el contenido de terceros?
   Pista: busca «Marco Civil da Internet artigo 19».
5. ¿Qué es un mercado de dos lados (*two-sided market*) y por qué una plataforma subsidia a un lado?
   Pista: busca «Rochet Tirole two-sided markets».

## Para saber más

### Para saber más

- [Mathur et al., «Dark Patterns at Scale»](https://arxiv.org/abs/1907.07032) · el estudio de 11.000 sitios de compras, en inglés
- [Deceptive Patterns (Harry Brignull)](https://deceptive.design/types) · la taxonomía de patrones engañosos, en inglés
- [PBS NewsHour, «Amazon to pay $2.5 billion to settle FTC allegations»](https://www.pbs.org/newshour/economy/amazon-to-pay-2-5-billion-to-settle-ftc-allegations-it-duped-customers-into-enrolling-in-prime) · el acuerdo por la cancelación de Prime, en inglés
- [Comisión Europea, aceptación de los compromisos de Amazon (2022)](https://ec.europa.eu/commission/presscorner/detail/en/ip_22_7777) · el caso de datos de vendedores y Buy Box, en inglés
- [Ley de Servicios Digitales (Reglamento 2022/2065)](https://digital-strategy.ec.europa.eu/en/policies/digital-services-act-package) · la página de la Comisión sobre la DSA
- [Ley de Mercados Digitales (Reglamento 2022/1925)](https://digital-markets-act.ec.europa.eu/) · la página de la Comisión sobre la DMA
- [47 U.S.C. § 230](https://www.law.cornell.edu/uscode/text/47/230) · el texto de la sección 230, en inglés
- [Principios de Santa Clara](https://santaclaraprinciples.org/) · transparencia y apelación en la moderación
- [W3C, ActivityPub](https://www.w3.org/TR/activitypub/) · el protocolo de las redes federadas, en inglés
