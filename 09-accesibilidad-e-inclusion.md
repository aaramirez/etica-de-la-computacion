---
titulo: "Accesibilidad, inclusión y brecha digital"
curso: "Ética y sociedad de la computación"
posicion: "Capítulo 09 de 12"
url: https://aaramirez.github.io/etica-de-la-computacion/09-accesibilidad-e-inclusion.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Accesibilidad, inclusión y brecha digital

*Una persona ciega quiere pedir una pizza para la cena. Su lector de pantalla (*screen reader*, el programa que lee en voz alta lo que hay en pantalla) llega a la página, lee «imagen, imagen, botón» y no puede avanzar. Nadie en la empresa quiso excluirla: simplemente nadie pensó en ella. Este capítulo mira el software desde el borde, desde quien queda fuera, y pregunta cuándo dejar fuera a alguien es una falla de calidad y cuándo es una injusticia. Recorre la brecha digital, el modelo social de la discapacidad, la curva de la acera, la ley y los casos judiciales, y el momento en que una app deja de ser una comodidad y se vuelve la única puerta. El laboratorio recorre la app de reparto con cuatro pares de ojos y te da un presupuesto que no alcanza para todo.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/etica-de-la-computacion/09-accesibilidad-e-inclusion.html.

El material de Computación está en proceso de curado: puede tener errores.

## La brecha digital: acceso, habilidades y uso

Imagina un edificio con una sola puerta, en el piso 2, a la que se llega por una escalera de caracol. Para la mayoría, entrar es trivial. Para otra parte de la gente es imposible, pero el edificio no se ve «cerrado»: tiene puerta, tiene letrero, está abierto de 8 a 5. Quien nunca ha necesitado una rampa no tiene por qué notar que no hay una.

> **Imagínalo así.** El software que no pensó en todos es ese edificio. Está «abierto al público» y a la vez cerrado para una parte del público. La **brecha digital** (*digital divide*) es la distancia entre quienes pueden aprovechar lo digital y quienes no, y casi nunca es una sola distancia: es una escalera de varios peldaños.

Los estudios del tema, desde el sociólogo Jan van Dijk, distinguen tres peldaños que conviene no confundir:

- **Acceso** (*access*): ¿hay dispositivo, conexión y electricidad? Es el peldaño más visible. Según la Unión Internacional de Telecomunicaciones (UIT, *International Telecommunication Union*), en 2024 unos 5.500 millones de personas usaban Internet (68 % de la población mundial) y unos 2.600 millones no lo hacían; en las zonas urbanas lo usaba el 83 % y en las rurales, el 48 %.
- **Habilidades** (*skills*): tener un teléfono no es saber hacer una transferencia, distinguir un correo de fraude o llenar un formulario con listas desplegables. Incluye leer con fluidez, el idioma y la confianza para equivocarse sin miedo.
- **Uso y resultados** (*usage and outcomes*): quien llega con acceso y habilidades puede *usar* lo digital para estudiar, cobrar o conseguir un trabajo, y quien no, lo usa sobre todo para entretenerse. Dos personas «conectadas» sacan beneficios muy distintos.

*Diagrama: **Tres peldaños de la brecha digital.** De abajo hacia arriba: acceso (dispositivo, conexión, energía), habilidades (leer, el idioma, la confianza) y uso con resultados (qué se logra con lo digital). A la derecha, cada peldaño con la pregunta que lo mide y un ejemplo de la app de reparto. Una persona puede estar arriba en uno y abajo en otro.* ([ver el diagrama](https://aaramirez.github.io/etica-de-la-computacion/09-accesibilidad-e-inclusion.html#09-diagrama-1))

Y hay una cuarta causa que no es de la persona sino del producto: el diseño. Una persona con acceso y habilidades puede quedar fuera igual porque la app no se adapta a cómo ve, oye, se mueve o entiende. De esa cuarta causa trata el resto del capítulo, porque es la que quien escribe software puede cambiar.

**Reparto Ejemplo** es la app de reparto que recorre el curso: 2,4 millones de usuarios registrados y 900.000 activos al mes. Si en esa base se repitiera la proporción de la población mundial con una discapacidad significativa, que la Organización Mundial de la Salud (OMS, *World Health Organization*) estima en unos 1.300 millones de personas, el 16 %, serían del orden de 144.000 personas al mes. Es una cuenta ilustrativa, no una medición de la app, y sirve solo para fijar un orden de magnitud: no son «casos raros». Y además hay quienes no se cuentan en esa cifra: la persona con el brazo enyesado, quien usa el teléfono al sol, quien no lee bien el idioma, quien tiene un teléfono de hace seis años.

## El modelo social de la discapacidad

Hay dos maneras de responder a «¿de quién es el problema?». El **modelo médico** (*medical model*) ve la discapacidad como una característica de la persona: «tiene baja visión», así que se le adapta, se le cura o se le pide que se las arregle. El **modelo social** (*social model of disability*) la ve como un desajuste entre la persona y un entorno diseñado para un solo tipo de cuerpo. La organización británica UPIAS (*Union of the Physically Impaired Against Segregation*, Unión de Impedidos Físicos contra la Segregación) formuló la idea en 1976, y el investigador Mike Oliver le dio el nombre de «modelo social» en 1983. En la Convención sobre los Derechos de las Personas con Discapacidad de la Organización de las Naciones Unidas (ONU), aprobada en 2006, la accesibilidad es un principio y el artículo 9 la hace una obligación de los Estados: acceso al entorno físico, el transporte, la información y las comunicaciones, incluidas las tecnologías.

Una escalera no discapacita a nadie; discapacita la escalera sin rampa. En el software: el botón «Pagar» de 14 px (píxeles, los puntitos de la pantalla; una letra pequeña), blanco sobre naranja claro, no es un problema de la persona con baja visión; es una decisión de color tomada por alguien que tenía buena vista y una pantalla nueva.

*Diagrama: **Dos maneras de mirar el mismo problema.** A la izquierda, el modelo médico: la persona con baja visión es «el problema» y la respuesta es ayudarla a adaptarse (lupas, pedir ayuda a otra persona). A la derecha, el modelo social: la pantalla con el botón de 2,45 a 1 de contraste es el problema y la respuesta es cambiar el diseño (contraste de 5,18 a 1, texto escalable). Cada lado muestra quién cambia, quién paga y cuántas personas se benefician.* ([ver el diagrama](https://aaramirez.github.io/etica-de-la-computacion/09-accesibilidad-e-inclusion.html#09-diagrama-2))

El modelo social tiene límites. No dice que el cuerpo no importe (hay dolor, fatiga y enfermedad reales) ni que todo se arregle con diseño: algunas barreras no desaparecen. Pero cambia la pregunta que se hace el equipo, de «¿cómo ayudamos a estas personas?» a «¿qué hicimos nosotros que las dejó fuera?». La primera pregunta pone la carga en quien ya la lleva; la segunda, en quien decide el diseño.

> **En la práctica.** **Dónde vive esto hoy.** Los equipos de producto recogen esta pregunta en su lista de revisión del diseño, en las pruebas automáticas de accesibilidad dentro de la integración continua (*continuous integration*, el proceso que prueba el código de forma automática cada vez que alguien lo cambia) y en sus normas internas de color y tipografía. Las pautas que usan como medida son las **WCAG** (*Web Content Accessibility Guidelines*, pautas de accesibilidad para el contenido web) del consorcio W3C (*World Wide Web Consortium*), hoy en su versión 2.2, con tres niveles de conformidad (A, AA y AAA); el nivel **AA** es el que suelen pedir las leyes. Cómo se diseñan e implementan está en Interacción humano-computador y en Frontend (al final del capítulo).

## Diseño universal y la curva de la acera

En los años setenta, en Berkeley (California), activistas con discapacidad motriz, entre ellos Ed Roberts, empezaron a exigir rampas en las esquinas de las calles. Las aceras se cortaron en pendiente suave por una razón: que pasaran las sillas de ruedas. Pero esa **curva de la acera** (*curb cut*) la usan hoy también quien empuja un carrito de bebé, quien lleva una maleta con ruedas, el repartidor con su carretilla y la ciclista. A ese fenómeno, la abogada Angela Glover Blackwell le puso nombre en 2017: el **efecto de la curva de la acera** (*curb-cut effect*): una medida pensada para un grupo que termina beneficiando a todos.

El **diseño universal** (*universal design*), expresión que el arquitecto Ron Mace impulsó desde los años ochenta, lleva la idea más lejos: diseñar desde el principio para la mayor variedad posible de personas, sin adaptaciones especiales. Sus siete principios están en el [capítulo 12 de Interacción humano-computador](https://aaramirez.github.io/interaccion-humano-computador/12-accesibilidad-como-diseno.html) y aquí no se repiten. Lo que sí importa en este curso es la lección ética de la curva: **diseñar para los extremos mejora el producto para todos**.

Lo digital tiene muchos ejemplos de curva de la acera:

- Los **subtítulos** (*captions*) nacieron para personas sordas; hoy los usa quien ve un video en el bus sin audífonos o en un idioma que no domina.
- El **modo oscuro** y el texto ajustable ayudan a quien tiene baja visión, a quien tiene migraña y a quien lee de noche.
- Un buen **contraste** es lo que permite leer la pantalla al sol, y una persona con baja visión y otra con el teléfono al mediodía necesitan lo mismo.
- Los **controles por voz** y los botones grandes ayudan a quien tiene el brazo enyesado, a quien lleva un bebé y a quien tiene Parkinson.
- Las **imágenes ligeras** ayudan a quien tiene una conexión lenta, y esa conexión puede ser el plan de datos que se acabó a mitad de mes.

*Diagrama: **El efecto de la curva de la acera en lo digital.** En el centro, tres medidas pensadas para un grupo (subtítulos, contraste alto y controles grandes). Alrededor, círculos concéntricos con quién se beneficia: primero el grupo para el que se pensó, luego quienes están en la misma situación de forma temporal (un brazo enyesado) o situacional (un bus, el sol, un bebé en brazos) y, por último, todas las demás personas.* ([ver el diagrama](https://aaramirez.github.io/etica-de-la-computacion/09-accesibilidad-e-inclusion.html#09-diagrama-3))

Esto contesta una objeción frecuente: «es mucho esfuerzo para muy poca gente». La objeción falla por dos lados. Por un lado, la cuenta de «poca gente» olvida las discapacidades temporales y situacionales y el envejecimiento: casi todas las personas, en algún momento, necesitamos lo que hoy necesitan unas pocas. Por otro, el costo de pensarlo desde el principio es mucho menor que el de repararlo después (como con la rampa: poner una al construir cuesta poco, ponerla después obliga a romper la acera). Pero cuidado: el argumento de los beneficios para todos es *útil* para convencer a una empresa, pero no es *la razón*. Si solo se hiciera accesible lo que beneficia a muchos, quedarían fuera justo las personas con necesidades poco frecuentes. La razón es la del modelo social: nadie debería quedar excluido por una decisión de diseño.

### Práctica (en el navegador): Escucha lo que dice un lector de pantalla y recorre una página solo con el teclado

Los lectores de pantalla ya vienen en el sistema, no hace falta instalar nada. Solo vas a *escuchar*, sin cambiar nada del sitio. Abre un sitio público que visites (por ejemplo, la página de inicio de tu banco o de una tienda).

1. Activa el lector: en Windows, Narrador con Ctrl+Windows+Intro; en macOS, VoiceOver con Cmd+F5; en Android, TalkBack, y en iPhone, VoiceOver en Ajustes. (Se apaga con el mismo atajo.)
2. Cierra los ojos o baja el brillo, y recorre la página con Tab y con las flechas durante dos minutos. Anota cuántos botones o imágenes oyes como «botón» o «imagen» a secas, sin nombre.
3. Apaga el lector, abre las herramientas de desarrollo (F12), la pestaña «Lighthouse», marca solo «Accessibility» y pulsa «Analyze page load». Es una auditoría de solo lectura: apunta la puntuación y dos problemas que señala.

**Qué observar:** si puedes completar con el lector la tarea principal del sitio (buscar, elegir, pagar) y qué te impide hacerlo. Lighthouse detecta solo una parte de los problemas (los automáticos: contraste, nombres que faltan); lo demás se descubre escuchando y con personas reales.

## Idioma, alfabetización, conectividad y dispositivos viejos

La accesibilidad no es solo cuestión de discapacidad. El mismo desajuste entre producto y persona aparece cuando alguien:

- **No lee con soltura** (*low literacy*): por la escuela que tuvo, por una dislexia o porque la app usa palabras como «autenticación» y «slot».
- **No domina el idioma** de la app, o lo domina en la calle pero no en un formulario legal. Una traducción automática de los términos de pago no es lo mismo que entenderlos.
- **Tiene una conexión lenta o con datos limitados** (*low bandwidth*): en barrios con mala cobertura, en el sótano de un edificio o con un plan prepago de pocos megas.
- **Usa un teléfono viejo** con poca memoria y una versión antigua del sistema.

Esto tiene consecuencias de ingeniería, no solo de diseño. Una página que pesa 5,2 MB (megabytes) tarda 41,6 segundos en bajar a 1 Mbit/s (megabits por segundo), mientras que una de 0,9 MB tarda 7,2 segundos; son los números de Reparto Ejemplo en el laboratorio, con 24 fotos sin comprimir frente a imágenes optimizadas y de carga diferida (*lazy loading*, que baja una imagen solo cuando se va a ver). Quien tiene fibra no nota la diferencia; quien tiene una conexión pobre no puede pedir de comer. Muchas decisiones de rendimiento son, en realidad, decisiones de inclusión: no cargar fuentes y *scripts* que nadie necesita, ofrecer una versión ligera, no obligar a actualizar el sistema operativo para usar la app.

### Práctica (en el navegador): Ponte en los zapatos de una conexión lenta y de una vista distinta

Vas a usar las herramientas de desarrollo del navegador (Chrome o Edge) sobre un sitio público, sin cambiar nada de él y sin registrarte. Abre cualquier sitio de noticias o de una tienda que visites, pulsa F12 para abrir las herramientas.

1. En la pestaña «Network» (Red), elige en «No throttling» la opción «Slow 4G» (o «Fast 3G») y recarga la página con Ctrl+Mayús+R. Anota cuántos segundos tarda en cargar y cuántos megabytes transfiere (aparece abajo en la barra de estado).
2. Abre el menú de los tres puntos de las herramientas, «More tools», «Rendering» (Renderizado) y, en «Emulate vision deficiencies», elige «Blurred vision» y después «Achromatopsia». Intenta leer un precio y encontrar un botón.
3. Sin tocar el ratón, intenta llegar hasta el botón principal solo con la tecla Tab.

**Qué observar:** qué parte de la página queda inservible con la conexión lenta (¿las imágenes, la publicidad, el menú?) y si lo importante, el precio o el botón de comprar, se ve y se alcanza con una vista borrosa o sin ratón. Compara con la pregunta del modelo social: ¿el problema es tuyo o de cómo se hizo la página?

### Práctica (en la terminal): Calcula cuánto tarda en cargar una pantalla según la conexión

Con Python (se descarga gratis de python.org) vas a calcular el tiempo de descarga de las pantallas de la app. Guarda el programa en un archivo `descarga.py`; no instala nada.

```
# peso de cada pantalla en MB y velocidades en Mbit/s
pantallas = {"Lista de restaurantes": (5.2, 0.9), "Menú del restaurante": (2.1, 0.5), "Pago": (0.3, 0.3), "Seguimiento con mapa": (1.3, 0.6)}
for velocidad in (1, 5, 20):
    print(f"--- {velocidad} Mbit/s ---")
    for nombre, (antes, despues) in pantallas.items():
        print(f"{nombre}: {antes * 8 / velocidad:.1f} s antes, {despues * 8 / velocidad:.1f} s después")
```

```
# Windows (PowerShell)
python --version
python descarga.py

# macOS y Linux
python3 --version
python3 descarga.py
```

1. Mira la línea de la lista de restaurantes a 1 Mbit/s: debe dar 41,6 s antes y 7,2 s después.
2. Cambia la velocidad a 0.25 y mira qué pasa con el pago, que ya pesaba poco.
3. Define tu propio umbral («más de 8 s frustra, más de 30 s bloquea») y marca qué pantallas lo superan en cada velocidad.

**Qué observar:** a 20 Mbit/s casi nada importa y a 1 Mbit/s la diferencia entre 5,2 y 0,9 MB decide si la persona pide o se rinde. Esa es una decisión de ingeniería que equivale a una decisión de inclusión. Los pesos son los de Reparto Ejemplo en el laboratorio, no mediciones de una app real.

## Accesibilidad como derecho: la ley y los casos judiciales

Durante años, la accesibilidad de un sitio dependió de la buena voluntad de la empresa. Eso empezó a cambiar con las leyes de derechos de las personas con discapacidad. Aquí se citan como ejemplos, sin ser asesoría legal, y cada país tiene la suya:

- **Estados Unidos.** La Ley de Estadounidenses con Discapacidades (*Americans with Disabilities Act*, ADA, 1990) prohíbe discriminar a las personas con discapacidad en los lugares de acceso público. La pregunta de los tribunales ha sido si una página o una app cuenta como un «lugar».
- **Unión Europea.** La Directiva 2016/2102 obliga a los sitios y apps del sector público a ser accesibles. La **Ley Europea de Accesibilidad** (*European Accessibility Act*, Directiva 2019/882) extiende la obligación a productos y servicios privados, como el comercio electrónico y los servicios bancarios para consumidores, y se aplica desde el 28 de junio de 2025.
- **Brasil.** La Ley Brasileña de Inclusión de 2015 (13.146) dice en su artículo 63 que la accesibilidad es obligatoria en los sitios web de empresas con sede o representación comercial en el país y de los órganos de gobierno. Su reglamentación técnica ha sido discutida y pedida por el Ministerio Público.
- **En el mundo.** La Convención de la ONU de 2006 (artículo 9) obliga a los Estados que la ratificaron, y en varios países de la región hay leyes de inclusión que alcanzan lo digital.

Los casos judiciales muestran cómo se aplica. Se cuentan con lo que se sabe y con lo que se discutió:

**Target (2006 a 2008).** La Federación Nacional de Ciegos de Estados Unidos (NFB, *National Federation of the Blind*) demandó a la cadena Target porque su sitio web no se podía usar con un lector de pantalla. En septiembre de 2006 un tribunal federal de California decidió que se podía seguir adelante con la demanda y en agosto de 2008 hubo un acuerdo: Target pagó un fondo de 6 millones de dólares para las personas del grupo, más los honorarios, se comprometió a hacer accesible su sitio y a capacitar a sus desarrolladores, sin admitir culpa.

**Robles contra Domino's (2016 a 2019).** Guillermo Robles, un hombre ciego, demandó en 2016 a Domino's Pizza porque no podía pedir una pizza personalizada ni usar los descuentos exclusivos de la web y la app con su lector de pantalla. Un tribunal de primera instancia desestimó el caso; el 15 de enero de 2019, el Tribunal de Apelaciones del Noveno Circuito decidió que la ADA cubre el sitio y la app de Domino's, por su vínculo con los locales físicos de la cadena, y que la empresa tenía aviso desde hacía años de que debía comunicarse de manera efectiva con clientes con discapacidad. La Corte Suprema se negó a revisar el caso el 7 de octubre de 2019, lo que dejó la decisión en pie, y el caso volvió al tribunal de primera instancia. Domino's alegó que no había una regla técnica clara que seguir y que exigirle una concreta sin darle una violaba su derecho a un trato justo; los abogados discrepan sobre cuánto establece el caso, porque es un precedente de un circuito y no una decisión de fondo de la Corte Suprema.

> **Un caso real.** Una app de pedir comida a domicilio, como la del curso, fue el escenario de uno de los casos más citados. Del caso quedan tres lecciones para quien escribe una app así. **Primera**: «es solo una app» no bastó como defensa: la app de una empresa con locales físicos quedó cubierta en ese circuito; la app es la puerta. **Segunda**: la discusión de la empresa tenía algo de razón (faltaba una regla técnica) y a la vez dejaba sin pizza a un cliente que ya existía. **Tercera**: el costo de los juicios (años, abogados, reputación) supera con facilidad al de hacer la app accesible desde el principio. Es una razón de conveniencia, y se puede discutir cuánto pesa en cada país; la razón ética es la del modelo social.

*Diagrama: **Una línea del tiempo de leyes y casos.** 1990, Ley de Estadounidenses con Discapacidades. 2006, Convención de la ONU (y el caso Target, que se resuelve en 2008). 2015, Ley Brasileña de Inclusión. 2016, Directiva europea de accesibilidad web del sector público. 2016 a 2019, Robles contra Domino's: demanda, fallo de apelación (enero de 2019) y negativa de la Corte Suprema (octubre de 2019). 2019, Ley Europea de Accesibilidad, que se aplica desde junio de 2025.* ([ver el diagrama](https://aaramirez.github.io/etica-de-la-computacion/09-accesibilidad-e-inclusion.html#09-diagrama-4))

## Cuando lo digital es la única puerta: trámites, bancos y salud

Una app de pizza que no funciona para una persona ciega deja a esa persona sin una cena, y puede pedirla por teléfono. Pero cuando lo digital pasa de ser *una* puerta a ser *la única*, el mismo defecto cambia de gravedad. Pasa con los trámites del Estado que solo se hacen en línea, con los bancos que cierran sucursales y mueven las operaciones a una app, con la cita médica que solo se pide por un portal. Entonces la exclusión ya no es una incomodidad: es no poder cobrar una pensión, hacer una transferencia o ver a un médico.

A comienzos de 2022, Carlos San Juan, un médico jubilado de Valencia (España) de 78 años, publicó un video y una petición en línea, «Soy mayor, no idiota», contra la atención de los bancos: cajeros que se ponían en lugar de personas, citas previas por internet, aplicaciones difíciles de usar. Reunió unas 600.000 firmas, que entregó el 8 de febrero de 2022 en el Ministerio de Economía de España. El gobierno prometió un plan y los bancos firmaron un protocolo para reforzar la atención presencial a las personas mayores; el propio San Juan dijo después que el compromiso era voluntario y que faltaba que se cumpliera. El caso muestra dos cosas: que el reclamo no era de «tecnofobia» sino de exclusión que un sistema produce, y que las soluciones voluntarias se desgastan.

Para quien construye el sistema, la regla práctica es esta: **cuanto más única es la puerta, más obligada está a abrir otra**. Un canal alternativo (teléfono, ventanilla, un familiar autorizado) no es un lujo ni una señal de atraso; es parte del diseño responsable, sobre todo en el dinero, la salud y los trámites. En el capítulo 12 se vuelve a esta idea al evaluar el rastreo continuo de Reparto Ejemplo: ¿qué pasa con la persona que no puede o no quiere activarlo?

**Para el laboratorio.** Reparto Ejemplo va a lanzar el viernes una versión nueva. El equipo de producto tiene tiempo para arreglar «8 puntos» de trabajo de un total de 16: te toca decidir *cuáles*. Antes de empezar, la figura muestra el recorrido del pedido visto por cuatro personas: una con baja visión, una que solo usa el teclado, una que usa un lector de pantalla y una con una conexión lenta.

*Diagrama: **El mismo pedido visto por cuatro personas.** En columnas, los cuatro pasos de un pedido (buscar el restaurante, armar el pedido, pagar y seguir al repartidor) y en filas las cuatro personas. En cada cruce, el defecto que la detiene: texto gris de 2,81 a 1 y botón «Pagar» de 2,45 a 1 (baja visión), tarjetas que no se alcanzan con Tab y una propina sin foco (solo teclado), botones sin nombre y un mapa sin texto (lector de pantalla) y 5,2 MB de fotos sin optimizar (conexión lenta).* ([ver el diagrama](https://aaramirez.github.io/etica-de-la-computacion/09-accesibilidad-e-inclusion.html#09-diagrama-5))

> **Laboratorio interactivo: Recorre la app de reparto con cuatro perfiles y decide qué arreglar con un presupuesto limitado**
>
> Elige un perfil (baja visión, solo teclado, lector de pantalla o conexión lenta) y un paso del pedido: la maqueta cambia para mostrarte lo que esa persona vive. Marca qué defectos corriges: cada uno cuesta puntos y tienes 8 para el viernes. La tabla muestra, por perfil y por paso, dónde la persona se queda bloqueada, dónde se frustra y dónde puede seguir. Abajo, cómo ve la decisión cada uno de los cinco marcos del capítulo 2. No hay una única combinación «correcta»: mira qué ganas y qué dejas sin arreglar.
>
> Los pesos de página y los tiempos son de ejemplo (a 1 Mbit/s: más de 8 s frustra, más de 30 s bloquea). La maqueta simula lo que vive cada persona; no reemplaza probar con personas reales que usen esas ayudas.
>
> Se usa en la página: https://aaramirez.github.io/etica-de-la-computacion/09-accesibilidad-e-inclusion.html#09-lab-1

Cuando termines, compara tu decisión con la de los marcos del [capítulo 2, Marcos éticos aplicados](https://aaramirez.github.io/etica-de-la-computacion/02-marcos-eticos.html). Un **consecuencialista** (*consequentialist*, el que mira los resultados) intentará desbloquear al mayor número de combinaciones de perfil y paso. Un **deontólogo** (*deontologist*, el que mira los deberes) dirá que ningún perfil debería quedar sin poder pagar, aunque sean pocas personas, porque se trata de un derecho y no de una suma. La **ética de la virtud** (*virtue ethics*) preguntará qué haría una profesional diligente. El **contractualismo** (*contractualism*) propone el velo de la ignorancia: si no supieras cuál de los cuatro perfiles serías, ¿qué elegirías? Y la **ética del cuidado** (*ethics of care*) preguntaría si hablaste con quienes usan la app de esa manera antes de decidir por ellos.

## Diseñar e implementar la accesibilidad está en Interacción humano-computador y en Páginas web

Este capítulo trata de *por qué* y de *a quién*. El *cómo* tiene sus propios cursos: el diseño inclusivo, la carga cognitiva y las pruebas con personas con discapacidad están en [Interacción humano-computador, capítulo 12](https://aaramirez.github.io/interaccion-humano-computador/12-accesibilidad-como-diseno.html); el código (HTML semántico, ARIA (*Accessible Rich Internet Applications*, aplicaciones de internet ricas y accesibles), el foco del teclado, WCAG) está en [Frontend, capítulo 9](https://aaramirez.github.io/frontend/09-accesibilidad.html) y en [Páginas web](https://aaramirez.github.io/paginas-web/temario.html). Las leyes de datos que tocan a quien no puede dar su consentimiento de la misma manera están en [Protección de datos](https://aaramirez.github.io/proteccion-de-datos/). El sesgo de los algoritmos hacia grupos concretos está en [IA responsable (inteligencia artificial), capítulo 2](https://aaramirez.github.io/ia-responsable/02-sesgo-y-equidad.html). Sobre el poder de quien diseña la plataforma, mira el [capítulo 7](https://aaramirez.github.io/etica-de-la-computacion/07-plataformas-y-poder.html); sobre el trabajo de los repartidores, el [capítulo 8](https://aaramirez.github.io/etica-de-la-computacion/08-trabajo-y-automatizacion.html); y sobre cómo se documenta una decisión que cuida a todas las partes, el [capítulo 12](https://aaramirez.github.io/etica-de-la-computacion/12-caso-integrador.html).

## La idea clave

Diseñar para los extremos mejora el producto para todos. La brecha digital es una escalera con varios peldaños (acceso, habilidades y uso), y sobre ella está el diseño del producto, lo que quien escribe software sí puede cambiar. Con el modelo social, quedar fuera no es defecto de la persona sino de un entorno que alguien decidió. Los tribunales de varios países ya lo tratan como derecho, y cuanto más única es la puerta digital, más obligada está a abrir otra. Excluir casi nunca es una decisión malvada: es una decisión que nadie tomó. Por eso incluir se decide *antes* de que alguien quede fuera, y se documenta.

## Pruébate

### Pruébate

- **¿Cuáles son los tres peldaños de la brecha digital?**
  Respuesta: Acceso (dispositivo, conexión, energía), habilidades (leer, el idioma, la confianza) y uso con resultados (qué se logra con lo digital). Una persona puede estar arriba en uno y abajo en otro.
- **¿Qué cambia entre el modelo médico y el social cuando una persona con baja visión no puede leer un botón?**
  Respuesta: El médico pone el problema en la persona y busca que se adapte; el social lo pone en el diseño (el contraste, el tamaño) y busca cambiarlo. Pasa la carga de quien ya la lleva a quien decide el diseño.
- **¿Por qué el argumento «mejora el producto para todos» es útil pero no es la razón de fondo?**
  Respuesta: Porque convence, pero si fuera la única razón, solo se haría accesible lo que beneficie a muchos y quedarían fuera las personas con necesidades menos frecuentes. La razón de fondo es que nadie debe quedar excluido por una decisión de diseño.
- **¿Qué dijo el Noveno Circuito en Robles contra Domino's y qué limita ese fallo?**
  Respuesta: Dijo, el 15 de enero de 2019, que la ADA cubre el sitio y la app de una empresa que atiende en locales físicos. Es un precedente de un circuito, no una decisión de fondo de la Corte Suprema (que se negó a revisarlo en octubre de 2019).
- **¿Por qué el mismo defecto es más grave en un banco que en una app de pizza?**
  Respuesta: Porque cuando lo digital es la única puerta, la exclusión impide cobrar, pagar o recibir atención médica. Por eso se exige un canal alternativo.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el criterio de éxito «contraste mínimo» de las WCAG y cómo se calcula la relación de 4,5 a 1?
   Pista: busca «WCAG contrast ratio formula relative luminance».
2. ¿Qué es un «lector de pantalla» por dentro y por qué necesita un «árbol de accesibilidad»?
   Pista: busca «accessibility tree browser».
3. ¿Qué cubre la norma europea EN 301 549 y cómo se relaciona con las WCAG?
   Pista: busca «EN 301 549 harmonised standard».
4. ¿Qué es la lengua de señas y por qué no es una traducción del español escrito?
   Pista: busca «sign language is not signed spoken language».
5. ¿Qué fue el caso Gil contra Winn-Dixie (2021) y qué decidió sobre las páginas web y la ADA?
   Pista: busca «Gil v. Winn-Dixie 11th Circuit 2021».

## Para saber más

### Para saber más

- [UIT, «Facts and Figures 2024»](https://www.itu.int/en/mediacentre/Pages/PR-2024-11-27-facts-and-figures.aspx) · las cifras de uso de Internet, urbano y rural, en inglés
- [OMS, «Disability»](https://www.who.int/news-room/fact-sheets/detail/disability-and-health) · cuántas personas viven con una discapacidad, en inglés
- [Naciones Unidas, Convention on the Rights of Persons with Disabilities](https://www.un.org/disabilities/documents/convention/convoptprot-e.pdf) · el texto y el artículo 9
- [W3C WAI, «Introducción a la accesibilidad web»](https://www.w3.org/WAI/fundamentals/accessibility-intro/es) · qué es y por qué importa
- [Stanford Social Innovation Review, «The Curb-Cut Effect»](https://ssir.org/articles/entry/the_curb_cut_effect) · el artículo de Angela Glover Blackwell, en inglés
- [SCOTUSblog, «Domino's Pizza LLC v. Robles»](https://www.scotusblog.com/cases/case-files/dominos-pizza-llc-v-robles/) · el expediente del caso, en inglés
- [RTVC, «La campaña SoyMayorNoIdiota registra 600.000 firmas»](https://rtvc.es/la-campana-soymayornoidiota-registra-600-000-firmas/) · la entrega de firmas, en español
- [Comisión Europea, «European Accessibility Act»](https://commission.europa.eu/strategy-and-policy/policies/justice-and-fundamental-rights/disability/union-equality-strategy-rights-persons-disabilities-2021-2030/european-accessibility-act_en) · qué cubre y desde cuándo
