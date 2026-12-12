---
titulo: "Caso integrador: el informe ético de la app de reparto"
curso: "Ética y sociedad de la computación"
posicion: "Capítulo 12 de 12"
url: https://aaramirez.github.io/etica-de-la-computacion/12-caso-integrador.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Caso integrador: el informe ético de la app de reparto

*Un martes, Mauricio Quiroga presenta una idea al equipo: que la app de Reparto Ejemplo registre la ubicación de los 8.000 repartidores y de los clientes cada 5 segundos, también fuera de turno y con la app cerrada, la guarde dos años y la use para predecir pedidos y vender publicidad por zona. Es técnicamente fácil, tiene un caso de negocio y mañana alguien tiene que decir sí, no o «depende». Este capítulo no trae un caso nuevo: junta los once anteriores en un informe ético de una página y medio, y te deja armarlo paso a paso.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/etica-de-la-computacion/12-caso-integrador.html.

El material de Computación está en proceso de curado: puede tener errores.

## La decisión: lanzar el rastreo continuo de repartidores y clientes

Hasta aquí el curso fue de piezas: un caso, un marco, una ley, un laboratorio. Una decisión de verdad llega entera y sin etiquetas. Nadie dice «este es un problema del capítulo 6»: dice «¿podemos lanzar esto el mes que viene?». Lo que sigue es el ejercicio final: aplicar todo, con método, a la decisión que enfrenta Reparto Ejemplo.

> **Imagínalo así.** Un informe ético se parece a la lista de comprobación de un piloto antes de despegar. El piloto experto no la necesita para saber volar: la usa porque, bajo presión y con prisa, hasta los expertos se saltan un paso. El informe es esa lista para decisiones donde lo que se salta no es una válvula sino una persona.

**Los hechos.** Hoy, la app de repartidores envía la ubicación cada 5 s mientras el repartidor está conectado, y la app de clientes la envía solo al hacer un pedido. La propuesta, que aquí llamamos **«rastreo continuo»**, cambia cuatro cosas: la ubicación de los repartidores se enviaría también fuera de turno; la de los clientes, también con la app cerrada; todo se guardaría 2 años; y se usaría para predecir pedidos y vender publicidad por zona. Quien la defiende, Mauricio, tiene argumentos reales: los tiempos de entrega serían más exactos, la empresa podría tener repartidores listos donde se espera demanda, y la publicidad por zona es un ingreso nuevo para una empresa con 420 empleados y una competidora, Rápido Ejemplo, que crece. No es un villano: empuja el crecimiento, que es su trabajo.

Este es un caso fabricado, pero la estructura es muy real. Una empresa con millones de usuarios tiene siempre un incentivo para recoger más datos, porque cada dato adicional puede valer algo en el futuro. Y siempre hay una razón buena para recogerlo. Lo que el [capítulo 1](https://aaramirez.github.io/etica-de-la-computacion/01-por-que-etica.html) llamó «el software encarna decisiones» se ve aquí al revés: si nadie se detiene a decidir, la decisión se toma sola, por defecto, y el defecto es «recogerlo todo».

El método es el del [capítulo 2](https://aaramirez.github.io/etica-de-la-computacion/02-marcos-eticos.html): **hechos → partes afectadas → opciones → marcos → decisión → documentar**. El producto es un **informe ético** (*ethical impact report*): un documento corto que cualquiera en la empresa pueda leer y que deje por escrito quién gana, quién pierde, qué se consideró y por qué se eligió. Se parece a las evaluaciones de impacto de otras áreas: la de datos personales, que pide la ley en varios países, o la de sistemas de **inteligencia artificial** (IA), que ve [IA responsable](https://aaramirez.github.io/ia-responsable/08-evaluacion-de-impacto.html). Aquí el alcance es más amplio, porque el rastreo toca a la vez la privacidad, el trabajo, la accesibilidad, la seguridad y el planeta.

*Diagrama: **El informe ético, en seis pasos.** Hechos (qué se propone y qué se sabe), partes afectadas (seis grupos con su interés), opciones (las tres), marcos (consecuencias, deberes, virtud, contrato y cuidado), decisión (una opción con condiciones) y documentar. Debajo de cada paso, lo que produce. Una flecha punteada devuelve del final al principio: a los seis meses el informe se revisa.* ([ver el diagrama](https://aaramirez.github.io/etica-de-la-computacion/12-caso-integrador.html#12-diagrama-1))

## Partes afectadas y sus intereses

El error más frecuente en un análisis ético es contar solo las partes que están en la reunión. En la reunión están Mauricio, el equipo de tecnología y, quizá, la abogada de la empresa. No están los repartidores ni los clientes. Por eso el segundo paso es una lista deliberada, hecha con la pregunta «¿quién más resulta afectado?» hasta que no salgan más nombres. Los marcos del curso empujan en esa dirección: el **cuidado** (*care ethics*) pide mirar a quienes dependen de ti, y el **contrato** de Rawls (*the veil of ignorance*, el velo de la ignorancia) pide decidir sin saber en qué lugar te tocará.

*Diagrama: **A quién afecta el rastreo continuo.** En el centro, la propuesta. Alrededor, seis grupos con lo que ganan y lo que arriesgan: repartidores (8.000), clientes (900.000 activos al mes), restaurantes (6.500), empresa (420 empleados), terceros con acceso (anunciantes, autoridades, atacantes) y el equipo de desarrollo, que eres tú.* ([ver el diagrama](https://aaramirez.github.io/etica-de-la-computacion/12-caso-integrador.html#12-diagrama-2))

Tres personas del curso ayudan a ponerles cara.

- **Wilson Arteaga**, repartidor, trabaja unas 45 horas a la semana y vive en San Rafael. Con la ubicación solo en turno, la empresa sabe dónde está cuando trabaja. Con el rastreo continuo, sabría dónde duerme, a qué hora sale a descansar, si visita una clínica o si se reúne con otros repartidores. Nada de eso lo ha pedido la empresa, pero todo se podría inferir. Es el problema de los metadatos del [capítulo 6](https://aaramirez.github.io/etica-de-la-computacion/06-privacidad-y-vigilancia.html), aplicado a una persona cuyo trabajo ya está medido por un algoritmo, como ve el [capítulo 8](https://aaramirez.github.io/etica-de-la-computacion/08-trabajo-y-automatizacion.html).
- **Pilar Ugarte**, clienta, vive en Los Cedros y trabaja en una oficina de Centro. Con una posición cada 5 s con la app cerrada, el servidor vería sin esfuerzo que cada noche está en Los Cedros y cada mañana de lunes a jueves, en Centro. Un historial de dos años le permitiría a la empresa, a un anunciante o a quien robe la base de datos, reconstruir su vida.
- **El lector** (tú), una desarrolladora o un desarrollador del equipo, que construye la función y custodia los datos. Tu papel es doble: eres una parte afectada (si algo sale mal, respondes, ver el [capítulo 3](https://aaramirez.github.io/etica-de-la-computacion/03-etica-profesional.html)) y eres quien puede hacer visibles a las demás.

Los restaurantes son una parte útil de la lista porque muestran que no todos están en el mismo lugar: casi no se ven afectados. Un buen informe lo dice en vez de omitirlos.

## Privacidad, trabajo, accesibilidad, seguridad y sostenibilidad, uno por uno

Con los hechos y las partes sobre la mesa, se pasan las cinco dimensiones del curso, una por una. Es un recorrido de repaso: cada una ya tiene su capítulo y aquí solo se pregunta qué dice sobre este caso.

**Privacidad ([capítulo 6](https://aaramirez.github.io/etica-de-la-computacion/06-privacidad-y-vigilancia.html)).** La **integridad contextual** (*contextual integrity*, de Helen Nissenbaum) mira si el flujo de un dato respeta las normas del contexto donde se compartió. Un cliente que da su ubicación para que le lleven un pedido ha aceptado un flujo: de su teléfono al despacho, durante unos minutos. Usar la misma ubicación, meses después y con la app cerrada, para vender publicidad, es otro flujo, con otras normas. El argumento «no tengo nada que esconder» pierde fuerza frente a lo que un historial permite inferir. Y la ley importa: los principios de finalidad y minimización (guardar lo mínimo, para algo declarado) están en [Principios de la protección de datos](https://aaramirez.github.io/proteccion-de-datos/09-principios-de-la-proteccion-de-datos.html) y [Privacidad desde el diseño](https://aaramirez.github.io/proteccion-de-datos/12-privacidad-desde-el-diseno.html). Este curso no da asesoría legal: señala que la propuesta tropieza con esos principios.

**Trabajo ([capítulo 8](https://aaramirez.github.io/etica-de-la-computacion/08-trabajo-y-automatizacion.html)).** En muchos países a un repartidor se le clasifica como trabajador independiente, aunque trabaje por plataforma y sea un algoritmo quien fije sus condiciones. Medirlo fuera de turno borra la frontera entre su trabajo y su vida. Además, los datos de ubicación son poder: quien los tiene puede decidir asignaciones, tarifas y desactivaciones. Que el trabajador pueda ver sus propios datos, algo que el capítulo 8 pide en general, cambia el equilibrio.

**Accesibilidad ([capítulo 9](https://aaramirez.github.io/etica-de-la-computacion/09-accesibilidad-e-inclusion.html)).** Tres preguntas: ¿cualquier persona puede entender y rechazar el rastreo? Un consentimiento escondido en un texto largo deja fuera a quien lee con dificultad, tiene baja visión o usa un lector de pantalla (ver [Accesibilidad como diseño](https://aaramirez.github.io/interaccion-humano-computador/12-accesibilidad-como-diseno.html)). ¿Quien rechaza puede seguir pidiendo? Si el pedido exige ubicación continua, el rastreo deja de ser opción. ¿Quién paga el costo en batería y datos? Un teléfono viejo con un plan de datos corto, como el de algunos repartidores, sufre más con un envío constante que uno nuevo.

**Seguridad ([capítulo 10](https://aaramirez.github.io/etica-de-la-computacion/10-seguridad-y-divulgacion.html)).** Cuanto más se guarda, más vale la base de datos para un atacante, y dos años de trayectorias de 900.000 personas valen mucho. Un historial así exige control de acceso por rol, registro de quién consulta, cifrado y pruebas contra fallas como la **referencia directa insegura a objetos** (*insecure direct object reference*, IDOR) que el capítulo 10 hace encontrar en la **interfaz de programación** (*application programming interface*, API) de Rápido Ejemplo: si un punto de acceso (*endpoint*) de ubicación devolviera las posiciones de cualquiera al cambiar un número, la empresa lo sabría por la prensa. La técnica está en [Seguridad informática](https://aaramirez.github.io/seguridad-informatica/07-inyeccion-y-web.html), y qué hacer cuando ya ocurrió, en [Brechas de datos](https://aaramirez.github.io/proteccion-de-datos/14-brechas-de-datos.html).

**Sostenibilidad ([capítulo 11](https://aaramirez.github.io/etica-de-la-computacion/11-sostenibilidad.html)).** El rastreo continuo multiplica el tráfico de ubicación. Con las cifras del curso, hoy se envían unos 33 millones de mensajes de posición al día; en la cota superior de la propuesta (todos los repartidores y usuarios activos enviando cada 5 s las 24 horas) serían unos 15.700 millones, unas 470 veces más. Si hoy se guardara 30 días (un supuesto, para comparar), serían unos 200 GB; guardados dos años, la propuesta llegaría a unos 2,3 PB. Los sistemas operativos limitan la ubicación con la app cerrada, de modo que la cifra real sería menor, pero el orden de magnitud explica por qué «continuo» cambia de naturaleza. Con las cifras del capítulo 11, el carbono del rastreo en sí es una parte pequeña de la huella de un pedido: el costo es más de almacenamiento, de batería y de la presión a guardar más.

*Diagrama: **Cuántos mensajes de posición por día.** En escala logarítmica: hoy, unos 33 millones; con la opción 2 (solo con pedido activo), unos 30,8 millones (0,92 veces lo de hoy); con la propuesta completa, hasta unos 15.700 millones (470 veces), como cota superior. Debajo de cada barra, lo que se guardaría: unos 200 GB si hoy se guardara 30 días (supuesto), unos 185 GB a 30 días y unos 2,3 PB a dos años.* ([ver el diagrama](https://aaramirez.github.io/etica-de-la-computacion/12-caso-integrador.html#12-diagrama-4))

### Práctica (en la terminal): Calcula cuántos mensajes de posición generaría cada opción

Hace falta Python 3 (comprueba con `python --version`; en macOS y Linux suele ser `python3`). Guarda este programa como `rastreo.py`; usa solo la biblioteca estándar y las cifras del curso (120.000 pedidos al día, 8.000 repartidores, 900.000 clientes activos, 2,6 pedidos por hora conectado).

```
pedidos = 120_000          # pedidos al día
conectado_s = 3600 / 2.6   # segundos con pedido activo del repartidor (2,6 pedidos por hora): unos 1.385
espera_s = 2100            # el cliente espera unos 35 min por su pedido
bytes_guardados = 200

hoy = pedidos * (conectado_s / 5 + 1)       # solo el repartidor, cada 5 s, y una posición del cliente
def parte(seg):                             # opción 2: 15 s antes de los últimos 500 m (90 s), 5 s en ellos
    return (seg - 90) / 15 + 90 / 5
opcion2 = pedidos * (parte(conectado_s) + parte(espera_s))   # repartidor + cliente
opcion1 = (8_000 + 900_000) * 86_400 / 5    # cota superior: todos, 24 h, cada 5 s

for nombre, n, dias in (("hoy", hoy, 30), ("opcion 2", opcion2, 30), ("opcion 1", opcion1, 730)):
    gb = n * bytes_guardados / 1e9
    print(f"{nombre:9} {n:15,.0f} mensajes/dia {gb:9,.1f} GB/dia {gb * dias:12,.0f} GB guardados")
print("opcion 1 / hoy =", round(opcion1 / hoy), "veces")
```

```
# Windows (PowerShell)
python rastreo.py

# macOS y Linux
python3 rastreo.py
```

1. Anota los mensajes por día de las tres opciones y cuántas veces más es la opción 1 que lo de hoy.
2. Cambia el intervalo de la opción 1 de 5 a 30 s (el `/ 5` de la última cuenta) y mira cuánto baja. ¿Sigue siendo mucho mayor que hoy?
3. Cambia la retención de la opción 1 de 730 a 30 días y compara los GB guardados con los de hoy.

**Qué observar:** con los valores dados salen unos 33,4 millones de mensajes al día hoy, 30,8 millones con la opción 2 (0,92 veces lo de hoy) y 15.690 millones con la 1 (unas 470 veces más). La opción 2 deja el volumen en el mismo orden: lo que cambia es *cuándo* y *de quién* se recoge. Subir el intervalo o bajar la retención de la opción 1 reduce el volumen, pero sigue siendo órdenes de magnitud mayor, porque la mayor parte del aumento viene de recoger a quienes no tienen un pedido en curso.

## Opciones y su análisis con los marcos del curso

Las tres opciones del brief del caso:

1. **La propuesta completa.** Ubicación cada 5 s de repartidores, también fuera de turno, y de clientes, también con la app cerrada; guardada 2 años; para predecir pedidos y vender publicidad por zona.
2. **Rastreo solo con pedido activo.** El repartidor en turno y el cliente mientras espera su pedido; cada 5 s en los últimos 500 m y cada 15 s antes; borrado a los 30 días; sin publicidad; y con un panel donde el repartidor ve sus datos.
3. **No lanzar nada nuevo.** Seguir como hoy.

Una advertencia de método: las tres son opciones reales, no «una buena y dos de relleno». La opción 3 es la que la dirección suele olvidar y la que da el punto de comparación. Ahora, cada una por los cinco marcos:

- **Consecuencias** (*consequentialism*): cuenta daños y beneficios, sumando a todos. En la 1, el beneficio es de la empresa y difuso (algo de predicción, algo de publicidad) y el daño se concentra en 908.000 personas que no lo eligieron, con un riesgo bajo pero grave si hay una brecha. La 2 recoge casi todo el beneficio operativo (entregas más exactas) con un daño acotado. La 3 evita el daño nuevo pero renuncia a mejoras reales.
- **Deberes** (*deontology*): ¿se usa a las personas solo como un medio? En la 1, el consentimiento es débil (nadie lee un aviso con la app cerrada) y la finalidad (publicidad) no es la que motivó el dato: viola la regla de tratar a las personas como fines. La 2 se sostiene con una finalidad limitada y un aviso claro. La 3 no viola ningún deber.
- **Virtud** (*virtue ethics*): ¿qué haría un buen profesional? Hay virtud en la **proporcionalidad** (recoger lo que hace falta para el fin) y vicio en la codicia de guardar «por si acaso». También hay una prudencia excesiva que paraliza: la 3 puede ser temor disfrazado de cuidado.
- **Contrato** (*contractualism*): detrás del velo de la ignorancia, sin saber si serás repartidor, cliente o anunciante, ¿aceptarías la regla? Pocos aceptarían la 1 sabiendo que podrían ser Wilson. La 2 y la 3 sí, con límites.
- **Cuidado** (*ethics of care*): mira la relación y la dependencia. Los repartidores dependen de la app para trabajar y no pueden negociar sus condiciones. La 2, con panel, los trata como interlocutores; la 1, como sensores.

*Diagrama: **Tres opciones, cinco lentes.** Una matriz: la propuesta completa es rechazada por los cinco marcos; el rastreo solo con pedido activo es favorecido por consecuencias y virtud, y favorecido con condiciones por deberes, contrato y cuidado; no lanzar nada es favorecido por deberes y contrato, y dudoso en consecuencias, virtud y cuidado. Es un juicio razonado, no una suma de puntos.* ([ver el diagrama](https://aaramirez.github.io/etica-de-la-computacion/12-caso-integrador.html#12-diagrama-3))

No hay un cálculo que dé «la» respuesta, y eso no quiere decir que todo sea opinión. Hay un **consenso profesional** que el curso ha ido señalando: el código de ética de la ACM (*Association for Computing Machinery*, Asociación de Maquinaria Computacional; 2018) pide evitar daño (principio 1.2), respetar la privacidad (1.6), evaluar con rigor los riesgos de un sistema (2.5) y poner el bien público como preocupación central (3.1). La propuesta completa tiene dificultades con las cuatro; la 2 y la 3 no.

### Práctica (en el navegador): Marca qué principios del código de la ACM toca cada opción

Abre `https://ethics.acm.org/code-of-ethics/` (si no carga, entra por `https://ethics.acm.org/`). Lee los principios 1.2, 1.6, 2.5 y 3.1, un párrafo cada uno. Gratis y sin registro.

1. Para cada una de las tres opciones, escribe en una tabla de tres filas qué principios de esos cuatro cumple, cuáles tensiona y cuáles viola.
2. Elige el principio que crees que pesa más en este caso y escribe en una frase por qué.
3. Busca en el código un principio que *no* hayas usado (por ejemplo, el 2.2 sobre competencia profesional, o el 2.9 sobre sistemas seguros) y piensa si cambia algo.

**Qué observar:** el código no calcula por ti, pero da vocabulario compartido: es más fácil decirle a la dirección «la propuesta viola el principio 1.6» que «me parece mal». También verás que los principios a veces compiten (1.2, evitar daño, con la lealtad al empleador): ese es el motivo del método y del informe.

## La recomendación y cómo defenderla ante la dirección

La recomendación del informe es la **opción 2, con condiciones**. Lo que gana la empresa es lo más valioso de la propuesta (entregas más exactas, repartidores mejor ubicados y una función que la competencia tiene que copiar) con un riesgo mucho menor. Lo que pierde es real: los ingresos por publicidad de ubicación y la predicción con trayectorias individuales. El informe lo dice sin adornos.

Las condiciones son lo que hace aceptable la opción 2, y cada una debe poder comprobarse:

1. **Propósito limitado.** La ubicación sirve para despacho, mapa del cliente y soporte; no para publicidad ni para venderla. Se escribe en la política y en los contratos con terceros.
2. **Rastreo apagado sin pedido activo.** Una prueba automática verifica que fuera de un pedido el servidor no recibe posiciones.
3. **Borrado automático a los 30 días**, con una alerta si el trabajo de borrado falla.
4. **Un panel para el repartidor**, accesible, donde ve, descarga y consulta qué se guarda de él.
5. **Aviso y consentimiento claros y separados**, sin condicionar el pedido a más datos y con una forma de pedir sin ubicación en vivo.
6. **Acceso por rol, registro de consultas y pruebas de seguridad** de los puntos de acceso de ubicación, incluido el IDOR.
7. **Revisión a los 6 meses.** Si alguien quiere ampliar el alcance (la publicidad, la retención), vuelve a pasar por un informe.

*Diagrama: **La vida de un dato en la opción 2.** Seis etapas: un pedido activo enciende el rastreo; se registra una posición cada 15 s (cada 5 s en los últimos 500 m); se usa solo para despacho y mapa; al entregar, el rastreo se apaga; se guarda 30 días para soporte y disputas; se borra automáticamente. Debajo, en recuadro punteado, lo que queda fuera: rastreo fuera de turno o con la app cerrada, guardar dos años, predecir con trayectorias y vender publicidad por zona.* ([ver el diagrama](https://aaramirez.github.io/etica-de-la-computacion/12-caso-integrador.html#12-diagrama-5))

**Cómo defenderla.** Mauricio, Adriana Castillo y Rubén Mejía tienen cada uno objeciones razonables, y un buen informe las anticipa. Cuatro de las más probables:

- *«Perdemos ingresos y Rápido Ejemplo no se va a frenar.»* Es cierto que se pierden ingresos de publicidad por ubicación. Pero esa publicidad depende de un dato que, con una brecha o con una regulación más estricta, se vuelve un pasivo. Y compite con lo que la 2 sí da: entregas más exactas, que es lo que el cliente nota. Si más adelante se quiere explorar publicidad, hay formas que no necesitan trayectorias individuales (por ejemplo, por zona del restaurante, sin historial del cliente) y pasan por un nuevo informe. Lo que la competencia haga no cambia lo que se les debe a los propios usuarios, ver el [capítulo 7](https://aaramirez.github.io/etica-de-la-computacion/07-plataformas-y-poder.html) sobre cómo las plataformas fijan reglas para todos los que dependen de ellas.
- *«Es solo ubicación; nadie se ha quejado.»* La ausencia de quejas mide lo que la gente sabe, no lo que acepta. La gente se entera de estas cosas cuando ya hay un incidente. El ejemplo de Pilar muestra que «solo ubicación» alcanza para saber dónde vive y trabaja.
- *«Es costoso construir panel, borrado y pruebas.»* Es trabajo real, y se paga una vez. La alternativa es pagar un día, con intereses, el costo de una brecha o una multa. El equipo lo puede estimar con la escalera del [capítulo 3](https://aaramirez.github.io/etica-de-la-computacion/03-etica-profesional.html): si no se acepta, hay pasos para escalar y se documentan.
- *«Con la opción 3 nos ahorramos todo esto.»* Es una opción legítima y el informe dice por qué no es la recomendada: renunciar a mejoras de seguridad en ruta y de tiempos de entrega también tiene costos, que recaen en repartidores y clientes. Si la dirección elige la 3, el informe sigue sirviendo: documenta qué se consideró.

Hay dos reglas para defender. **Habla con las cifras y los casos del informe**, no con adjetivos. **No presentes la opción 2 como la única posible**: presenta qué gana y qué pierde cada camino y deja claro quién decide. La decisión es de la dirección; el trabajo profesional es que decida con todo a la vista.

> **Un caso real.** Las trayectorias casi siempre identifican. En 2013, un equipo dirigido por Yves-Alexandre de Montjoye publicó en *Scientific Reports* un estudio con 15 meses de datos de movilidad de 1,5 millones de personas, sin nombres: bastaban cuatro puntos de lugar y hora para distinguir de forma única a cerca del 95 % de ellas. Quitar el nombre de un historial de ubicación no lo vuelve anónimo. Un caso de otro tipo: a fines de 2017 la aplicación de deporte Strava publicó un mapa de calor global con la actividad de sus usuarios, y en enero de 2018 un analista señaló que en zonas con poca actividad ese mapa dibujaba las rutas de patrulla y la forma de bases militares. Nadie había hecho nada ilegal, y la empresa recordó que cada usuario podía excluirse; la lección es que un dato agregado, sin mala intención, puede revelar algo que cada persona no pensó que revelaba. Ambos casos son la razón de que el informe trate un historial de dos años como un riesgo y no como un detalle técnico.

## Llevar el método a tu propio trabajo

Un informe como este no se escribe para cada cambio de color de un botón. Se escribe cuando se cumple alguna de estas señales: **recoges más datos de los que necesitas hoy**; **afectas a personas que no están en la reunión**; **el beneficio es de la empresa y el costo es de otros**; **es difícil de deshacer** (un dato guardado, una función pública); o **no te sentirías cómodo explicándolo a quien resulta afectado**. Con una sola señal, vale la pena una página.

Un informe corto, de una a dos páginas, cabe en una plantilla:

1. **Decisión y fecha.** Qué se propone y quién decide.
2. **Hechos.** Lo que se sabe, con su fuente.
3. **Partes afectadas.** Quién gana y quién arriesga, incluida la que no está en la reunión.
4. **Opciones.** Al menos tres, una de ellas «no hacerlo».
5. **Análisis.** Qué dice cada marco y qué dicen las cinco dimensiones del curso.
6. **Recomendación y condiciones.** Cada una comprobable.
7. **Quién pierde y qué se hace al respecto.**
8. **Dudas abiertas y fecha de revisión.**

Si trabajas en un equipo que ya escribe **registros de decisiones de arquitectura** (*architecture decision records*, ADR, notas cortas que documentan por qué se eligió una técnica), basta con agregar una sección de «partes afectadas y alternativas descartadas».

Tres hábitos ayudan más que cualquier plantilla. Primero, **nombra a las partes ausentes** al comienzo de cada reunión de diseño. Segundo, **pregunta «¿y quién paga?»** cuando una decisión parezca gratis. Tercero, **sabe cuándo escalar**: el [capítulo 3](https://aaramirez.github.io/etica-de-la-computacion/03-etica-profesional.html) da la escalera, desde hablar con tu jefe hasta los canales de denuncia; el [capítulo 5](https://aaramirez.github.io/etica-de-la-computacion/05-comunes-digitales.html) recuerda que una decisión local suele tener un costo en lo común; el [capítulo 4](https://aaramirez.github.io/etica-de-la-computacion/04-propiedad-intelectual-y-licencias.html) que a veces la pregunta es de licencia; y el [capítulo 10](https://aaramirez.github.io/etica-de-la-computacion/10-seguridad-y-divulgacion.html), que a veces la pregunta es qué hacer con lo que encontraste. Y el informe no sirve si queda en un cajón: se revisa, se corrige y se cuenta.

Ahora, el ejercicio: arma tú el informe, paso a paso. Cada elección cambia los riesgos que se señalan y la recomendación final.

> **Laboratorio interactivo: Arma el informe ético paso a paso: cada respuesta cambia los riesgos señalados y la recomendación final**
>
> Recorre los seis pasos con los botones de arriba (o con «Paso siguiente»): hechos, partes y dimensiones, opciones, marcos, decisión y documentación. El tablero muestra el riesgo de cada parte afectada con tu recomendación; las partes que no nombraste aparecen «sin analizar». La lista de abajo dice qué riesgos señalas y cuáles dejas sin señalar, y los cinco recuadros muestran cómo juzgaría cada marco tu recomendación. Prueba al menos tres caminos: la propuesta completa, la 2 sin condiciones y la 2 con las siete.
>
> El laboratorio no te dice qué opción es «la correcta»: te muestra qué gana y qué pierde cada camino y qué dejaste fuera. El curso recomienda la opción 2 con condiciones, y el capítulo explica por qué; una recomendación distinta es defendible si el informe nombra a todos los afectados, compara las tres opciones y dice qué pierde. Los niveles de riesgo son una estimación didáctica, no una medición.
>
> Se usa en la página: https://aaramirez.github.io/etica-de-la-computacion/12-caso-integrador.html#12-lab-1

## La idea clave

Una decisión de lanzamiento se analiza con un método y no con una intuición: hechos, partes afectadas (todas, incluidas las que no están en la reunión), al menos tres opciones, los cinco marcos, una decisión con condiciones comprobables, y un documento. En el caso de Reparto Ejemplo, la propuesta de rastreo continuo reúne las cinco dimensiones del curso (privacidad, trabajo, accesibilidad, seguridad y sostenibilidad) y pierde frente a los cinco marcos; no lanzar nada es legítimo pero renuncia a mejoras reales; y el rastreo solo con pedido activo, con propósito limitado, borrado a los 30 días, panel para el repartidor y revisión a los seis meses, gana lo esencial con un riesgo acotado. Nadie dice cuál es la única respuesta: el trabajo profesional es que quien decide tenga todo a la vista. Una decisión ética se documenta: quién gana, quién pierde, qué se consideró y por qué se eligió.

## Pruébate

### Pruébate

- **¿Cuáles son los seis pasos del informe ético y cuál se omite con más frecuencia?**
  Respuesta: Hechos, partes afectadas, opciones, marcos, decisión y documentar. Con más frecuencia se omiten las partes afectadas que no están en la reunión y la opción de no hacer nada.
- **¿Por qué Pilar Ugarte es un buen ejemplo del riesgo del rastreo continuo del cliente?**
  Respuesta: Con una posición cada 5 s y la app cerrada, el servidor vería que cada noche está en Los Cedros y de lunes a jueves en Centro: se reconstruye su vida sin que haya pedido nada.
- **La opción 2 recoge un número de mensajes por día parecido (algo menor) al de hoy. Entonces, ¿qué cambia?**
  Respuesta: Cambian el cuándo y de quién: solo con un pedido activo, solo mientras dura, con borrado a los 30 días y sin publicidad. El volumen no es el único criterio: lo es la finalidad.
- **¿Por qué se incluye la opción 3, «no lanzar nada», si no se recomienda?**
  Respuesta: Es el punto de comparación y la que la dirección suele olvidar. Obliga a decir qué costos tiene no hacer nada y deja una salida legítima.
- **¿Qué hace que una condición esté bien escrita?**
  Respuesta: Que se pueda comprobar: una prueba automática, una política firmada, una alerta o una fecha de revisión. «Se respetará la privacidad» no es una condición.
- **Un compañero dice: «Si no lo hacemos, lo hará Rápido Ejemplo». ¿Cómo responde el informe?**
  Respuesta: Lo que haga la competencia no cambia lo que se les debe a los propios usuarios. El informe argumenta con los costos y los beneficios, deja claro quién decide y no presenta la 2 como la única opción.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es una evaluación de impacto en protección de datos (**DPIA**, *data protection impact assessment*) y en qué se parece y se diferencia de un informe ético?
   Pista: busca «DPIA data protection impact assessment steps».
2. ¿Quién propuso los registros de decisiones de arquitectura (ADR) y cuándo?
   Pista: busca «architecture decision records Michael Nygard».
3. ¿Qué es un «premortem» y cómo ayuda a encontrar partes afectadas que se olvidan?
   Pista: busca «premortem Gary Klein».
4. ¿Qué técnicas (agrupar lugares y horas, añadir ruido, privacidad diferencial) reducen el riesgo de reidentificar trayectorias de ubicación, y cuánta utilidad cuestan?
   Pista: busca «location privacy differential privacy trajectories».
5. ¿Cómo limitan los sistemas operativos móviles la ubicación en segundo plano?
   Pista: busca «background location permission Android iOS».

## Para saber más

### Para saber más

- [ACM, «Code of Ethics and Professional Conduct» (2018)](https://ethics.acm.org/code-of-ethics/) · los principios 1.2, 1.6, 2.5 y 3.1 que usa el capítulo, en inglés
- [Wikipedia, «Contextual integrity»](https://en.wikipedia.org/wiki/Contextual_integrity) · la integridad contextual de Nissenbaum, en inglés
- [Rawls, «Una teoría de la justicia»](https://es.wikipedia.org/wiki/Teor%C3%ADa_de_la_justicia) · el velo de la ignorancia, de donde sale el marco del contrato
- [Protección de datos: principios de la protección de datos](https://aaramirez.github.io/proteccion-de-datos/09-principios-de-la-proteccion-de-datos.html) · finalidad y minimización
- [IA responsable: evaluación de impacto](https://aaramirez.github.io/ia-responsable/08-evaluacion-de-impacto.html) · el informe de impacto aplicado a la IA
