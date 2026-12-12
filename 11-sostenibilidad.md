---
titulo: "Sostenibilidad: energía, materiales y residuos"
curso: "Ética y sociedad de la computación"
posicion: "Capítulo 11 de 12"
url: https://aaramirez.github.io/etica-de-la-computacion/11-sostenibilidad.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Sostenibilidad: energía, materiales y residuos

*Cada pedido de Reparto Ejemplo mueve unos 4,8 MB de datos, gasta menos de un watio-hora y emite unos 0,44 gramos de CO2e (en inglés, *CO2 equivalent*: equivalente de CO2, la unidad que reúne varios gases de efecto invernadero en uno solo): casi nada. Multiplicado por 120.000 pedidos al día son 53 kilos diarios y 19 toneladas al año, y eso sin contar el teléfono que se fabricó para usar la app ni el que se tirará cuando deje de recibir actualizaciones. Lo digital parece inmaterial y no lo es. Este capítulo sigue el camino físico del software, de la mina al vertedero, y muestra qué parte de ese camino toca a quien escribe código.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/etica-de-la-computacion/11-sostenibilidad.html.

El material de Computación está en proceso de curado: puede tener errores.

## La nube tiene peso: energía y agua de los centros de datos

Cuando alguien dice «lo subí a la nube», imagina un lugar sin forma. La nube es un edificio: filas de servidores conectados a la red eléctrica, con ventiladores, aire acondicionado y baterías de respaldo, que alguien paga y alguien refrigera.

> **Imagínalo así.** La nube es como el agua del grifo: sale sin ruido y por eso se olvida que hubo una planta de bombeo detrás. Abrir la llave no cuesta nada visible, pero la factura llega, solo que a otra persona y a otro lugar. Quien escribe software abre la llave millones de veces al día.

Un **centro de datos** (*data center*) gasta energía en dos lugares: en los servidores mismos, que es el trabajo útil, y en todo lo demás (enfriar, distribuir la electricidad, iluminar). La proporción se mide con el **PUE** (*Power Usage Effectiveness*, efectividad en el uso de la energía): la energía total de la instalación dividida entre la que llega a los equipos de cómputo. Un PUE de 1,0 sería perfecto; la metodología de Cloud Carbon Footprint usa 1,135 como promedio de un gran proveedor, es decir, por cada 100 unidades que van al cómputo se gastan casi 14 más en lo demás. La refrigeración también usa agua: muchos centros de datos enfrían por evaporación, y su **WUE** (*Water Usage Effectiveness*, litros de agua por kWh de cómputo) depende del clima y del diseño. Algunos usan aire, circuitos cerrados o agua de mar; la elección más razonable depende de si el agua del lugar es abundante o escasa.

¿Cuánto es todo eso? La Agencia Internacional de la Energía (IEA, *International Energy Agency*) estimó en su informe *Energy and AI* (2025) que los centros de datos consumieron unos 415 TWh en 2024, cerca del 1,5 % de la electricidad mundial, y que en su escenario base llegarán a unos 945 TWh en 2030. El impulso viene sobre todo de los servidores para inteligencia artificial, cuyo consumo crece alrededor de un 30 % anual en ese escenario. Son proyecciones con un margen amplio (para 2035 la IEA da de 700 a 1.700 TWh), pero muestran la forma de la curva.

El efecto se concentra en lugares concretos. En Irlanda, la oficina de estadísticas (CSO, *Central Statistics Office*) midió que los centros de datos pasaron del 5 % de la electricidad medida del país en 2015 al 21 % en 2023.

> **Un caso real.** Dublín y el límite a los centros de datos. Irlanda atrajo a muchos operadores por su clima fresco, su ubicación y sus impuestos. Entre 2015 y 2023 la parte de la electricidad del país que consumen pasó del 5 % al 21 %, según el CSO. En 2021 el operador de la red, EirGrid, anunció que no daría nuevas conexiones a centros de datos en el área de Dublín hasta 2028: una moratoria de hecho, no una prohibición legal. Terminó con la decisión de la CRU (*Commission for Regulation of Utilities*, Comisión para la Regulación de los Servicios Públicos) del 12 de diciembre de 2025: los centros de datos nuevos deben cubrir al menos el 80 % de su demanda anual con generación renovable adicional en Irlanda. Las partes la ven distinto. Los operadores y quienes defienden la inversión señalan los empleos, los impuestos y que muchos compran energía renovable; sus críticos y el propio operador de la red dicen que la red local no da abasto y que cada megavatio nuevo compite con hogares, transporte eléctrico y las metas de emisiones del país. Nadie discute la física: si una región tiene una red limitada, el cómputo que se instale allí le quita capacidad a otros usos. Lo que se discute es quién decide cuánto cómputo merece una ciudad.

¿Y el software? Cada petición que atiende tu servicio (una llamada a su **API**, *application programming interface*, interfaz de programación) acaba, tarde o temprano, en un tramo como el de la figura: el teléfono, la red, un servidor, un disco. Ninguno de esos pasos es gratis, y los que menos se ven (copiar, replicar, guardar «por si acaso») son justo los que se multiplican.

*Diagrama: **La ruta de una posición GPS, de la batería al disco.** Seis etapas de izquierda a derecha: el teléfono del repartidor, la red móvil, la API, la cola de mensajes, la base de datos y las copias de seguridad. Cada caja dice qué gasta (batería y radio, unos 600 bytes, unos 2 ms de **CPU** (*central processing unit*, unidad central de procesamiento), escrituras de unos 200 bytes) y debajo está la fórmula de la **SCI** (*Software Carbon Intensity*, intensidad de carbono del software) que el capítulo usa para sumarlo todo, con la cifra de la app: 0,44 g de CO2e por pedido.* ([ver el diagrama](https://aaramirez.github.io/etica-de-la-computacion/11-sostenibilidad.html#11-diagrama-2))

Este capítulo no pide dejar de usar la nube: pide verla como lo que es, un recurso físico compartido. Así lo hace con los demás capítulos de ética. La decisión «guardamos todas las posiciones dos años» se evalúa en privacidad en el [capítulo 6](https://aaramirez.github.io/etica-de-la-computacion/06-privacidad-y-vigilancia.html), y aquí se anota su costo: discos, copias y energía. Para el costo de operar en la nube como tema de ingeniería, ver [DevOps: la nube](https://aaramirez.github.io/devops/08-la-nube.html).

## Minerales, cadenas de suministro y condiciones de trabajo

Un teléfono de repartidor lleva decenas de elementos: cobre en los circuitos, oro en los contactos, estaño en la soldadura, litio y cobalto en la batería, tierras raras en los imanes de los altavoces y los motores de vibración. Esos materiales no salen de un laboratorio: se extraen, se refinan y se transportan por varios países hasta una fábrica, y de la fábrica a las manos de Wilson Arteaga, que trabaja unas 45 horas a la semana con su teléfono como herramienta.

> **Imagínalo así.** Una **cadena de suministro** (*supply chain*) es como el menú de un restaurante visto desde la cocina: tú lees «sopa del día», pero detrás hay un cultivador, un transportista, un mercado y un cocinero. Si preguntas de dónde vino la zanahoria, casi nadie en la cocina lo sabe: cada eslabón conoce solo al anterior. Con los minerales pasa igual, con más eslabones y más lejos.

El problema ético no es que se mine, porque sin minería no hay baterías ni cables. Es lo que ocurre en algunos eslabones. En la República Democrática del Congo, que según el Servicio Geológico de Estados Unidos (USGS, *United States Geological Survey*) produce la mayor parte del cobalto minero del mundo, parte del cobalto sale de **minería artesanal** (*artisanal mining*), con trabajo manual, a veces de niños, con pocas medidas de seguridad. Otros minerales, como el estaño, el tantalio, el tungsteno y el oro (los llamados «3TG»), se han asociado a la financiación de grupos armados en zonas de conflicto. Es un tema donde conviene separar lo documentado de lo que se repite sin fuente: los informes de organizaciones internacionales y de periodistas describen casos concretos, y la proporción exacta de cada eslabón es difícil de saber, justo porque la cadena es opaca.

Las leyes han empezado a pedir transparencia. En Estados Unidos, la sección 1502 de la ley Dodd-Frank (2010) obliga a ciertas empresas a informar si usan minerales de conflicto de la región del Congo. En la Unión Europea, un reglamento sobre minerales de conflicto, en vigor desde 2021, exige a los importadores comprobar su origen para estaño, tantalio, tungsteno y oro. El cobalto, la materia que más se asocia a las baterías, no está en esas listas, lo que muestra lo lento que es regular.

¿Qué tiene que ver esto con quien escribe software? Tres cosas, de menor a mayor control:

- **Con tus compras.** Si el equipo de la empresa compra teléfonos, portátiles o servidores, puede pedir a los proveedores sus informes de debida diligencia y preferir a quienes los publican. Es una decisión de compras, pero a veces la empuja alguien técnico.
- **Con la vida útil que le exiges al hardware.** Cada equipo que dura un año más evita fabricar otro, con toda su carga de minerales. Es la decisión de la sección 4.
- **Con tu voz.** El [capítulo 3](https://aaramirez.github.io/etica-de-la-computacion/03-etica-profesional.html) dice que la obligación con el público está por encima de la obligación con el empleador cuando hay riesgo de daño: preguntar por el origen de lo que compras es un acto profesional, no un gesto político.

*Diagrama: **De la mina al vertedero.** Cuatro etapas: la mina (cobalto, litio, cobre, oro, estaño, tierras raras), la fábrica (chips, pantallas, baterías; en un teléfono nuevo, la mayor parte de su huella de carbono ocurre aquí), el uso (electricidad del teléfono, de la red y del centro de datos) y el residuo (62 millones de toneladas de residuos electrónicos en 2022, de los que solo el 22,3 % se recogió y recicló de forma documentada). Una flecha punteada vuelve del residuo hacia atrás: reparar, reutilizar, reciclar. Debajo de cada etapa, lo que decide el software.* ([ver el diagrama](https://aaramirez.github.io/etica-de-la-computacion/11-sostenibilidad.html#11-diagrama-1))

## Residuos electrónicos y a dónde van

Un **residuo electrónico** (*e-waste*) es cualquier aparato con enchufe o batería que ya nadie quiere: teléfonos, portátiles, televisores, cargadores, routers, baterías. El *Global E-waste Monitor 2024*, de la UIT (la Unión Internacional de Telecomunicaciones) y UNITAR (*United Nations Institute for Training and Research*, Instituto de las Naciones Unidas para la Formación y la Investigación), calculó que el mundo generó 62 millones de toneladas en 2022, un 82 % más que en 2010, y proyecta 82 millones para 2030. De ese total, solo un 22,3 % se recogió y recicló de una manera documentada y segura para el ambiente. El resto, en su mayoría, o fue a un vertedero, o se quemó, o se procesó de maneras que no quedan registradas.

Un aparato desechado tiene valor y tiene veneno a la vez. Las placas de los teléfonos tienen concentraciones de oro y de cobre mayores que las de muchos minerales de mina, y a la vez plomo, mercurio, retardantes de llama y cadmio que contaminan suelo y agua cuando se queman o se disuelven en ácido sin control. Quienes desmontan aparatos de forma informal, muchas veces personas pobres y niños, se exponen sin protección. Un nombre se volvió el símbolo del problema, el basurero de Agbogbloshie en Accra (Ghana); estudios posteriores discuten qué parte de lo que allí se procesa viene de exportaciones y qué parte del consumo local, lo que recuerda que la historia simple («los países ricos tiran su basura en los pobres») es cierta en parte y falsa como regla.

El marco legal tiene dos piezas que vale conocer por su nombre. El **Convenio de Basilea** (1989), un tratado de Naciones Unidas, regula el movimiento transfronterizo de desechos peligrosos y exige consentimiento previo; su enmienda de prohibición, en vigor desde 2019, veda exportar desechos peligrosos de los países de la OCDE (Organización para la Cooperación y el Desarrollo Económicos) y la Unión Europea a los demás. La **responsabilidad extendida del productor** (*extended producer responsibility*), recogida en leyes como la directiva europea de residuos de aparatos eléctricos y electrónicos, hace que quien fabrica o vende el aparato responda por su recogida y reciclaje. Ambas se discuten en términos de aplicación: cuánto se cumple y cómo se comprueba.

Una app de reparto, ¿en qué toca esto? En dos lugares: los teléfonos de 8.000 repartidores, que son su herramienta de trabajo y que ellos pagan, y los teléfonos de 900.000 clientes activos. Cada vez que la empresa decide dejar de soportar una versión de Android, empuja a algunos de ellos a comprar otro aparato, con la carga de minerales de la sección anterior y el residuo de esta.

## Obsolescencia programada y el derecho a reparar

La **obsolescencia programada** (*planned obsolescence*) es la práctica de diseñar un producto para que deje de servir antes de lo necesario. La palabra tiene mala fama y conviene precisarla: hay obsolescencia *técnica* (el hardware se degrada o ya no aguanta el software nuevo), *de software* (el fabricante deja de dar actualizaciones de seguridad, o una actualización hace que el equipo vaya lento) y *psicológica* (se compra otro por moda). La primera es física; las otras dos son decisiones, y muchas veces las toma un equipo de software.

> **Imagínalo así.** Es como una casa cuya cerradura el fabricante deja de fabricar: la puerta está perfecta y las paredes también, pero el día que la llave se rompe, hay que tirar la casa entera. Un teléfono sin actualizaciones de seguridad es una casa con una cerradura sin repuesto: sigue en pie, pero ya no se puede usar con tranquilidad.

Un caso concreto muestra cómo se discute. En 2017 se supo que iOS 10.2.1 y 11.2 reducían el rendimiento de algunos iPhone con baterías envejecidas, para evitar apagados inesperados. La explicación técnica es razonable: una batería vieja no entrega la corriente que el procesador pide en un pico, y el aparato se apaga. El problema, según la autoridad francesa de consumo (DGCCRF, *Direction générale de la concurrence, de la consommation et de la répression des fraudes*), no fue la medida sino que Apple no avisó: en febrero de 2020 aceptó una multa de 25 millones de euros, en una transacción, por «práctica comercial engañosa por omisión». Importa lo que la autoridad *no* concluyó: no calificó el caso de obsolescencia programada. La compañía defendió que la medida buscaba proteger al usuario. Los dos hechos conviven: una decisión técnica defendible, tomada sin decir nada a quien más la sufría.

Frente a esto aparece el **derecho a reparar** (*right to repair*): que quien compra un aparato pueda repararlo, o pagar a quien lo repare, con piezas, manuales y herramientas disponibles, y sin que el software lo impida. El software importa más de lo que parece: hay teléfonos en los que cambiar la pantalla por una pieza original de otro aparato hace que el sistema muestre una advertencia o desactive funciones, porque la pieza no está «emparejada» por número de serie. En la Unión Europea, la directiva 2024/1799 sobre reparación de bienes, que los Estados miembros debían aplicar desde el 31 de julio de 2026, obliga a los fabricantes a reparar fuera de la garantía ciertos productos y suma un año de garantía a quien elige reparar en vez de reemplazar. En varios países de la región y de Estados Unidos hay leyes o proyectos parecidos, con alcances distintos. El tema enlaza con el [capítulo 4](https://aaramirez.github.io/etica-de-la-computacion/04-propiedad-intelectual-y-licencias.html): el DRM (*Digital Rights Management*, gestión de derechos digitales) y las licencias sobre el software de un aparato son a menudo lo que impide modificarlo o repararlo.

Reparto Ejemplo tiene un dilema propio y pequeño. Mauricio Quiroga propone dejar de dar soporte a las versiones de Android de hace más de seis años: el equipo ahorraría trabajo de pruebas y podría usar bibliotecas nuevas. Adriana Castillo responde que algunos repartidores usan teléfonos de segunda mano, y que obligarlos a cambiar es un costo que pagan ellos, no la empresa. Mirado con los marcos del [capítulo 2](https://aaramirez.github.io/etica-de-la-computacion/02-marcos-eticos.html):

- **Consecuencias**: se ahorra trabajo a unas decenas de ingenieros y se le cuesta dinero a miles de repartidores, justo los que menos ganan, además de fabricar más teléfonos.
- **Deberes**: la empresa le debe a quien trabaja con su app un aviso razonable y una forma de seguir trabajando.
- **Virtud**: la proporcionalidad: ¿cuánto trabajo evita realmente el corte, y de quién es ese trabajo?
- **Contrato**: sin saber si serías ingeniero o repartidor con teléfono viejo, ¿aceptarías la regla?
- **Cuidado**: ¿se les preguntó a los afectados, o solo se les informó?

No hay una única respuesta correcta. Pero una buena decisión sale de mirar a las dos partes y de plantear caminos intermedios: soporte de seguridad más largo que el de funciones nuevas, una versión «ligera» de la app, un plazo de dos años con aviso, o un programa de reemplazo. El [capítulo 9](https://aaramirez.github.io/etica-de-la-computacion/09-accesibilidad-e-inclusion.html) ve el mismo problema desde la brecha digital.

## Software eficiente: el costo de cada consulta, cada imagen y cada actualización

El software eficiente no es el que se escribe con trucos de optimización: es el que no hace trabajo que nadie necesita. La Green Software Foundation (una organización de la Linux Foundation) reúne el criterio en tres ideas: **eficiencia energética** (*energy efficiency*, usar la menor cantidad de energía para el mismo resultado), **eficiencia del hardware** (*hardware efficiency*, usar la menor cantidad de equipos y que duren más) y **conciencia del carbono** (*carbon awareness*, hacer el trabajo cuando y donde la electricidad es más limpia). Con ellas se puede ordenar el camino en una escalera:

*Diagrama: **La escalera de la huella.** De mayor a menor efecto: no hacerlo (el dato, la función o el mensaje que nadie necesita), hacerlo con menos (imágenes ligeras, caché, un índice), hacerlo cuándo y dónde la electricidad es limpia, hacerlo en equipos que duran, y medir para saber si funcionó. Cada escalón vale lo que el anterior más lo que se aprende al medir.* ([ver el diagrama](https://aaramirez.github.io/etica-de-la-computacion/11-sostenibilidad.html#11-diagrama-5))

Tres ejemplos de la app de reparto, uno por cada palabra del título de la sección.

**Cada consulta.** Cuando un cliente abre «Mis pedidos», el servidor consulta la base de datos con algo como `SELECT SUM(total) FROM pedidos WHERE cliente = 7`. Si la tabla tiene un millón de filas y no hay un **índice** (*index*, una estructura auxiliar que permite saltar directo a las filas de ese cliente), la base de datos lee todas las filas una por una. Con índice lee unas pocas. La diferencia suele ser de cientos o miles de veces en tiempo de CPU, y la CPU es energía. Eso se puede ver con una práctica de diez líneas:

### Práctica (en la terminal): Mide cuánto cuesta una consulta sin índice y con índice

Hace falta Python 3 (comprueba con `python --version`; en macOS y Linux suele ser `python3`), que trae SQLite incluido. Guarda este programa como `indice.py`; crea una tabla de un millón de pedidos en memoria, tarda unos segundos en llenarla y consulta a 20 clientes antes y después de crear el índice.

```
import sqlite3, time, random
random.seed(1)
con = sqlite3.connect(":memory:")
con.execute("create table pedidos (id integer primary key, cliente integer, total real)")
con.executemany("insert into pedidos (cliente, total) values (?, ?)",
                ((random.randint(1, 200000), round(random.uniform(5, 40), 2)) for _ in range(1000000)))

def medir(etiqueta):
    t = time.perf_counter()
    for c in range(1, 21):
        con.execute("select sum(total) from pedidos where cliente = ?", (c,)).fetchone()
    print(etiqueta, round((time.perf_counter() - t) * 1000, 1), "ms")

medir("sin indice:")
con.execute("create index idx_cliente on pedidos (cliente)")
medir("con indice:")
print(con.execute("explain query plan select sum(total) from pedidos where cliente = 7").fetchall())
```

```
# Windows (PowerShell)
python indice.py

# macOS y Linux
python3 indice.py
```

1. Anota los dos tiempos y calcula cuántas veces más rápida es la consulta con índice.
2. Cambia `range(1, 21)` por `range(1, 101)` y repite: ¿el tiempo sin índice crece en proporción?
3. Lee la última línea: `SEARCH … USING INDEX` es la señal de que ya no recorre toda la tabla.

**Qué observar:** sin índice, cada consulta lee un millón de filas y tarda del orden de decenas de milisegundos; con índice, una fracción de milisegundo. El tiempo exacto cambia con tu equipo, pero la proporción es de cientos de veces o más. El índice no es una optimización «para después»: es la diferencia entre gastar CPU en cada visita y no gastarla.

**Cada imagen.** En el modelo del capítulo, una sesión de pedido descarga unas 24 imágenes de 150 KB: 3,6 MB de los 4,8 MB totales, el 75 %. Una imagen servida en un formato más compacto (WebP o AVIF, que comprimen mejor que los formatos tradicionales) y a la medida de la pantalla puede pesar un tercio o menos. Cargarlas de forma diferida (*lazy loading*), de modo que se bajen solo las que el usuario ve, y guardarlas en caché evitan descargas repetidas. Se puede comprobar con el navegador en cualquier sitio:

### Práctica (en el navegador): Mira cuánto pesan las imágenes de una página y cuánto CO2e estima un sitio público

Abre una página de noticias o de una tienda en una ventana nueva, sin iniciar sesión. Pulsa F12 para abrir las herramientas de desarrollo y entra en la pestaña «Red» (*Network*). Marca «Deshabilitar caché» (*Disable cache*) y recarga la página.

1. Filtra por «Img» (imágenes) y mira en la barra de abajo cuántos KB o MB «transferidos» hay. Después quita el filtro y compara con el total.
2. Ordena la lista por la columna «Tamaño» y mira la imagen más pesada: ¿cuántos KB tiene y cuánto ocupa en pantalla?
3. Copia la dirección de la página y pégala en `https://www.websitecarbon.com/`. Anota los gramos de CO2 por visita que estima.

**Qué observar:** en la mayoría de las páginas, las imágenes son la mayor parte de los bytes. Una imagen de 800 KB que se ve como una miniatura es trabajo de red y de teléfono desperdiciado. La estimación de Website Carbon usa un modelo parecido al del capítulo (energía por GB transferido y una intensidad de carbono media): es una buena cifra para comparar páginas entre sí y una mala cifra para citar como medición exacta.

**Cada actualización.** Una actualización de 60 MB que descargan 900.000 usuarios son 54 TB de tráfico. No es una razón para no actualizar (las actualizaciones de seguridad son una obligación, ver el [capítulo 10](https://aaramirez.github.io/etica-de-la-computacion/10-seguridad-y-divulgacion.html)), sino para hacerlas bien: actualizaciones diferenciales que solo bajan lo que cambió, separar la seguridad de las funciones nuevas, no empujar actualizaciones de a miles a la hora pico, y no obligar a cambiar de aparato para recibirlas. El mismo criterio vale para las notificaciones, los reintentos automáticos y las sincronizaciones en segundo plano: cada una es un pequeño trabajo que se repite muchas veces.

## Medir la huella de carbono de un servicio

Lo que no se mide, se discute con adjetivos. Medir la huella de un servicio es poco más que sumar energía, multiplicarla por la intensidad de carbono de la electricidad y repartir el costo de fabricar los equipos. La **intensidad de carbono** (*carbon intensity*) dice cuántos gramos de CO2e se emiten por cada kWh de electricidad, y varía muchísimo. Según los datos de 2024 de Ember (un centro de análisis energético), Suecia emite unos 35 g/kWh, Uruguay unos 69, Brasil unos 102, el promedio mundial unos 472, México unos 490, Polonia unos 609 e India unos 703. El CO2e reúne esos gases en una sola unidad según cuánto calientan.

La especificación de referencia es la SCI, de la Green Software Foundation, normalizada como ISO/IEC 21031:2024:

$$
\text{SCI} = \frac{E \times I + M}{R}
$$

donde $E$ es la energía que consume el software (kWh), $I$ la intensidad de carbono de esa electricidad (g/kWh), $M$ las emisiones embebidas del hardware que le tocan a ese uso y $R$ la **unidad funcional** (*functional unit*): la cosa que el software entrega, por ejemplo «un pedido». Lo valioso es $R$: la SCI es una *tasa* (gramos por pedido), no un total. Un servicio que crece puede emitir más en total y menos por pedido, y la tasa es la que dice si se está volviendo más eficiente.

Para $E$ hay dos caminos. El directo es medir con el contador del proveedor o con la potencia del servidor. El indirecto es estimar: **Cloud Carbon Footprint** (una herramienta abierta) usa la factura de la nube para calcular la energía a partir de las horas de CPU, entre 0,74 y 3,5 W por vCPU (*virtual CPU*, procesador virtual de un servidor en la nube) en promedio para AWS según su metodología, más el PUE. Para los bytes que viajan, el modelo **Sustainable Web Design** (v4) da 0,055 kWh por GB en el centro de datos, 0,059 en la red y 0,080 en los dispositivos de los usuarios. Los grandes proveedores también publican paneles de emisiones para sus clientes, con distintas metodologías, y conviene saber cuál usa cada uno. Con esos datos, `herramientas/11-huella.py` calcula las cifras de Reparto Ejemplo:

| Concepto | Valor por pedido |
|---|---|
| Descarga | 4,82 MB (24 imágenes de 150 KB, 0,8 MB de API y unos 700 mensajes de posición) |
| Energía | 0,937 Wh (centro de datos 0,265; red 0,284; teléfono 0,386; CPU 0,002) |
| Emisiones, con el promedio mundial de 472 g/kWh | 0,44 g de CO2e |
| Con 120.000 pedidos al día | 53 kg de CO2e al día y 19,4 t al año |
| Si la nube estuviera en Suecia | 0,33 g (−26 %) |
| Si las imágenes pesaran 60 KB en vez de 150 | 0,25 g (−45 %) |
| Ambas cosas a la vez | 0,18 g (−59 %) |

*Diagrama: **CO2e por pedido según la región de la nube.** Ocho barras ordenadas de menor a mayor, de Suecia (0,33 g) a India (0,50 g), cada una en dos colores: la parte que se mueve con la región (centro de datos y cálculo) y la que no (la red y el teléfono del usuario, a 472 g/kWh). Mudar la nube de India a Suecia baja un 35 %, pero más de la mitad de la huella se queda donde está.* ([ver el diagrama](https://aaramirez.github.io/etica-de-la-computacion/11-sostenibilidad.html#11-diagrama-3))

Hay tres advertencias que son parte del método, no letra pequeña. Primero, **estas cifras son un orden de magnitud**: los coeficientes son promedios públicos y los supuestos (24 imágenes, 600 bytes por mensaje) son del curso. Segundo, **no incluyen lo más pesado de un pedido**: la moto de Wilson (unos 5 km por pedido contando el tramo en vacío), la comida, el empaque y la fabricación de los teléfonos. Un software muy eficiente sigue siendo una fracción pequeña del impacto del servicio completo, y decirlo es parte de la honestidad. Tercero, **un promedio anual esconde la hora**: la electricidad de una región es más limpia cuando hay sol y viento, así que hacer el trabajo aplazable en esas horas baja la intensidad sin tocar el código.

*Diagrama: **Qué palanca mueve más.** Cinco barras de g de CO2e por pedido: la app de hoy (0,443), el GPS cada 15 s en vez de 5 (0,417; −6 %), la nube en Suecia (0,326; −26 %), imágenes de 60 KB (0,245; −45 %) y las dos últimas juntas (0,180; −59 %). El rastreo cuesta poco en carbono: lo que pesa es lo que se descarga.* ([ver el diagrama](https://aaramirez.github.io/etica-de-la-computacion/11-sostenibilidad.html#11-diagrama-4))

> **Laboratorio interactivo: La huella de la app de reparto: cambia la región de la nube, el tamaño de las imágenes y la frecuencia del GPS y mira la energía y las emisiones por pedido**
>
> Elige una región, mueve los dos deslizadores o usa los botones de arriba: «Hoy» da las cifras del capítulo. Las barras muestran quién gasta la energía (centro de datos, red, teléfono, CPU) y cuánto cambia el total frente a la app de hoy. Fíjate en tres cosas: qué parte no se mueve cuando mudas la nube, cuánto pesa el GPS frente a las imágenes y cuánto se gana al combinar palancas.
>
> Modelo de orden de magnitud con coeficientes públicos (Sustainable Web Design v4, Cloud Carbon Footprint, Ember 2024) y supuestos del curso: 24 imágenes por pedido, 0,8 MB de API, 600 bytes por posición. No mide la moto del repartidor, la fabricación de los equipos ni la comida, que pesan mucho más que el software. Cambia la región y solo se mueve la parte del centro de datos: la red y el teléfono siguen donde están.
>
> Se usa en la página: https://aaramirez.github.io/etica-de-la-computacion/11-sostenibilidad.html#11-lab-1

Hay un detalle que el laboratorio hace visible y que contradice una intuición común: el rastreo cada 5 s, que despierta tantos debates (en el [capítulo 6](https://aaramirez.github.io/etica-de-la-computacion/06-privacidad-y-vigilancia.html) y en el [capítulo 12](https://aaramirez.github.io/etica-de-la-computacion/12-caso-integrador.html)), cuesta poco en carbono. Pasar de 5 a 1 s sube la huella por pedido de 0,44 a 0,60 g, y de 5 a 15 s la baja a 0,42 g; las imágenes pesan mucho más. El rastreo es un asunto de privacidad y de poder sobre las personas, no de carbono, y mezclar los motivos debilita ambos argumentos. Otra cosa es el volumen de datos y su almacenamiento durante años, que se ve en el capítulo 12.

### Práctica (en el navegador): Mira cómo cambia la intensidad de carbono de una región a lo largo del día

Abre `https://app.electricitymaps.com/` (gratis y sin registro). Elige tu país o una zona cercana y mira el mapa y el gráfico de las últimas 24 horas.

1. Anota la intensidad de carbono ahora (g CO2e/kWh) y la hora en que fue más baja y más alta en las últimas 24 horas.
2. Mira el desglose por fuente: ¿qué parte viene de renovables, de gas, de carbón, de nuclear?
3. Compara con otra zona del mapa (por ejemplo, una con mucha hidroelectricidad y otra con mucho carbón) y anota la diferencia.

**Qué observar:** la intensidad no es una cifra fija: cambia con el sol, el viento, el agua y la demanda, a veces en un factor de dos en un mismo día. Eso es lo que permite la conciencia del carbono: mover un trabajo aplazable (una copia de seguridad, un entrenamiento, un informe nocturno) a las horas o a las regiones más limpias. También verás por qué un promedio anual, como los de la tabla del capítulo, es solo una primera aproximación.

> **En la práctica.** **Dónde vive esto hoy.** Para medir: Cloud Carbon Footprint (código abierto) estima emisiones desde la facturación de AWS, Google Cloud y Azure, y los tres proveedores ofrecen paneles propios. Para la intensidad de carbono: Electricity Maps (datos horarios por zona) y Ember (series anuales); la Green Software Foundation publica además un SDK (*software development kit*, kit de desarrollo de software) de «cómputo consciente del carbono» que ayuda a aplazar tareas a horas limpias. Para el peso de una página: la pestaña «Red» del navegador, Lighthouse (que avisa de cargas de red enormes) y Website Carbon. Para el lado del hardware: guías de reparabilidad como las de iFixit y las etiquetas de eficiencia y reparabilidad de la Unión Europea. Son ejemplos del mercado: ninguno es necesario para aplicar la escalera, que empieza por preguntarse si hace falta hacer lo que se está por hacer.

## La idea clave

La nube pesa: es un edificio con electricidad, agua y minerales detrás, y de la mina al vertedero, cada etapa de un equipo deja una huella. El software no controla la mina, pero decide qué se manda, cuánto se guarda, cuándo y dónde se calcula y cuánto tiempo sigue sirviendo un aparato. La escalera es simple: no hacerlo, hacerlo con menos, hacerlo cuándo y dónde sea limpio, hacerlo en equipos que duren, y medir con una tasa como la SCI para saber si se mejoró. Con las cifras del curso, las imágenes pesan más que el GPS y mudar la nube mueve solo una parte pequeña de la huella: medir evita gastar el esfuerzo en la palanca equivocada.

## Pruébate

### Pruébate

- **¿Qué mide el PUE y qué quiere decir un PUE de 1,135?**
  Respuesta: La energía total de un centro de datos dividida entre la que llega a los equipos de cómputo; 1,135 significa que por cada 100 unidades de cómputo se gastan casi 14 más en enfriar, distribuir y demás.
- **Reparto Ejemplo muda su nube de una región de 472 g/kWh a Suecia (35 g/kWh). ¿Por qué la huella por pedido no baja un 93 %, sino un 26 %?**
  Respuesta: Porque solo la electricidad del centro de datos y del cálculo cambia de región; la red y el teléfono del usuario, que son más de la mitad de la energía, siguen en la intensidad de donde está el usuario.
- **¿Cuál es la diferencia entre obsolescencia técnica y de software, y por qué la segunda es una decisión de ética profesional?**
  Respuesta: La técnica es física (la batería se degrada); la de software es dejar de dar actualizaciones o hacer que un equipo vaya lento. La segunda la decide un equipo, y afecta a quien ya pagó por el aparato.
- **¿Qué concluyó la autoridad francesa en el caso del rendimiento de los iPhone y qué no?**
  Respuesta: Concluyó que hubo práctica comercial engañosa por omisión, por no informar del ralentizado, con una multa de 25 millones de euros en 2020. No calificó el caso de obsolescencia programada.
- **En la SCI, ¿qué es la unidad funcional $R$ y por qué es lo más importante de la fórmula?**
  Respuesta: Es lo que el software entrega (un pedido, una consulta, un usuario por mes). Convierte la huella en una tasa que se puede comparar aunque el servicio crezca.
- **Con las cifras del curso, ¿qué pesa más en la huella por pedido: el GPS cada 5 s o las imágenes?**
  Respuesta: Las imágenes: son unos 3,6 de los 4,8 MB; pasar el GPS de 5 a 15 s baja un 6 %, e imágenes de 60 KB en vez de 150, un 45 %.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el PPA (*power purchase agreement*) y por qué comprar energía renovable por contrato no es lo mismo que usarla a cada hora?
   Pista: busca «24/7 carbon-free energy vs annual matching» y «location-based vs market-based emissions».
2. ¿Qué son los alcances 1, 2 y 3 del Protocolo de Gases de Efecto Invernadero y en cuál cae un servicio en la nube?
   Pista: busca «GHG Protocol scope 1 2 3 cloud computing».
3. ¿Cómo se reparte la huella de un teléfono entre fabricación, transporte, uso y fin de vida, y cuánto baja por año si dura un año más?
   Pista: busca «product environmental report smartphone life cycle assessment».
4. ¿Qué es el efecto rebote o paradoja de Jevons y qué dice sobre la eficiencia del software?
   Pista: busca «Jevons paradox computing efficiency».
5. ¿Qué hace la etiqueta de reparabilidad de Francia y qué se discute sobre su efecto real?
   Pista: busca «indice de réparabilité France smartphones».

## Para saber más

### Para saber más

- [Scientific American, «Data Centers Will Use Twice as Much Energy by 2030»](https://www.scientificamerican.com/article/ai-will-drive-doubling-of-data-center-energy-demand-by-2030/) · resume el informe Energy and AI de la IEA (2025), en inglés
- [CSO de Irlanda, «Data Centres Metered Electricity Consumption 2023»](https://www.cso.ie/en/releasesandpublications/ep/p-dcmec/datacentresmeteredelectricityconsumption2023/) · el caso de Dublín con datos oficiales, en inglés
- [CRU de Irlanda, decisión sobre conexiones de centros de datos (2025)](https://www.cru.ie/about-us/news/the-cru-publishes-its-decision-on-new-electricity-connection-policy-for-data-centres/) · el fin de la moratoria, en inglés
- [UIT y UNITAR, «The Global E-waste Monitor 2024»](https://www.itu.int/en/ITU-D/Environment/Pages/Publications/The-Global-E-waste-Monitor-2024.aspx) · las cifras de residuos electrónicos, en inglés
- [Sustainable Web Design, «Estimating Digital Emissions»](https://sustainablewebdesign.org/estimating-digital-emissions/) · el modelo de energía por GB que usa el capítulo, en inglés
- [Cloud Carbon Footprint, metodología](https://www.cloudcarbonfootprint.org/docs/methodology/) · de las horas de CPU a las emisiones, en inglés
- [Green Software Foundation, Software Carbon Intensity](https://sci.greensoftware.foundation/) · la especificación SCI, en inglés
- [Ember, «Yearly Electricity Data»](https://ember-energy.org/data/yearly-electricity-data/) · las intensidades de carbono por país, en inglés
- [Directiva (UE) 2024/1799 sobre reparación de bienes](https://commission.europa.eu/law/law-topic/consumer-protection-law/directive-repair-goods_en) · la página de la Comisión Europea sobre el derecho a reparar
