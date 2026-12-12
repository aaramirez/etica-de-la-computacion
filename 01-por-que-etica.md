---
titulo: "Por qué la computación necesita ética"
curso: "Ética y sociedad de la computación"
posicion: "Capítulo 01 de 12"
url: https://aaramirez.github.io/etica-de-la-computacion/01-por-que-etica.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Por qué la computación necesita ética

*Un acelerador médico entrega a una paciente cien veces la dosis prescrita porque dos hilos (*threads*, partes del programa que avanzan a la vez) llegaron en mal orden. Cientos de administradores de pequeñas sucursales de correos van a juicio porque el sistema contable dice que les faltan libras que nunca tomaron. Un fabricante escribe una función cuyo único trabajo es reconocer que lo están midiendo. Un avión recibe órdenes de un sensor que miente. En los cuatro casos hubo ingeniería, hubo plazos y hubo decisiones; en ninguno hubo alguien que quisiera el daño. Este capítulo cuenta esos casos con equilibrio, extrae lo que tienen en común y presenta a Reparto Ejemplo, la empresa ficticia que recorre el curso.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/etica-de-la-computacion/01-por-que-etica.html.

El material de Computación está en proceso de curado: puede tener errores.

## Therac-25 (1985-1987): una condición de carrera que mató pacientes

Piensa en un cajero de banco que, mientras tecleas tu retiro, cambia de idea a mitad de la operación y corrige el monto. Si el sistema solo lee el monto una vez, al empezar, y tú corriges justo después, la pantalla dirá una cosa y la caja entregará otra. Ahora cambia el dinero por radiación.

> **Imagínalo así.** Una **condición de carrera** (*race condition*) es un error que aparece cuando el resultado depende del orden o del momento exacto en que dos cosas ocurren a la vez, y ese orden no está controlado. Es como dos personas que editan el mismo documento sin avisarse: casi siempre sale bien, y de vez en cuando una pisa a la otra. Lo traicionero es esa palabra, «casi»: las pruebas normales rara vez caen justo en el mal momento.

El Therac-25 era un **acelerador lineal** (*linear accelerator*) de uso médico, fabricado por la empresa canadiense AECL (*Atomic Energy of Canada Limited*) y en servicio desde 1982 en hospitales de Norteamérica. Trataba tumores con un haz de partículas en dos modos: electrones, con una corriente baja, y rayos X, que se obtienen con una corriente mucho más alta y un blanco metálico interpuesto que frena y reparte el haz. Si ese blanco no está en su lugar y la corriente es la de rayos X, el paciente recibe una dosis desmedida.

Sus antecesores, el Therac-6 y el Therac-20, tenían **seguros de hardware** (*hardware interlocks*): mecanismos físicos que impedían disparar si la configuración era peligrosa, sin importar lo que dijera el software. En el Therac-25 el fabricante confió más en el programa y retiró esos seguros. Parte del código se reutilizó del modelo anterior, donde los seguros físicos ocultaban sus errores: el programa tenía fallas desde antes, pero nadie las veía porque el hardware las frenaba.

Entre junio de 1985 y enero de 1987, según la investigación de Nancy Leveson y Clark Turner publicada en 1993, seis pacientes recibieron sobredosis masivas en cuatro centros (Marietta, en Georgia; Hamilton, en Ontario; Yakima, en Washington, y Tyler, en Texas). Las estimaciones citadas en ese trabajo hablan de dosis de decenas de miles de unidades de radiación frente a los 200 de un tratamiento típico, del orden de cien veces más. Al menos tres pacientes murieron por esa causa, y otros quedaron con lesiones graves.

El fallo más conocido era de tipo carrera. El operador escribía los datos del tratamiento en una pantalla y la máquina tardaba unos ocho segundos en colocar sus imanes. Si el operador corregía el modo (de rayos X a electrones, por ejemplo) justo en esa ventana, la pantalla mostraba el modo corregido, pero el equipo conservaba la configuración del modo anterior. Los operadores, entrenados para ser rápidos con el teclado, hacían estas correcciones sin saber que existía la ventana. Cuando algo salía mal, la máquina mostraba un mensaje como «MALFUNCTION 54», sin explicar qué significaba, y los operadores se habían acostumbrado a ver mensajes parecidos decenas de veces al día.

*Diagrama: **La cadena del daño del Therac-25.** Seis pasos de izquierda a derecha, de 1982 a 1987. Los cuatro primeros llevan encima, en rojo, el punto en que alguien pudo detener la cadena con medidas ordinarias: mantener un seguro de hardware independiente, revisar el código y el análisis desde fuera, investigar de verdad el primer reporte y avisar a todos los hospitales. Los dos últimos son consecuencias. Lee cada recuadro rojo como una pregunta que nadie hizo.* ([ver el diagrama](https://aaramirez.github.io/etica-de-la-computacion/01-por-que-etica.html#01-diagrama-1))

La respuesta inicial del fabricante, ante los primeros reportes, fue que una sobredosis de esa magnitud era imposible con la máquina. El hospital de Tyler, en la segunda de sus dos sobredosis de 1986, logró algo decisivo: la física del hospital y el operador reprodujeron la falla repitiendo la secuencia de teclas, y entonces ya no hubo forma de negar el problema. En 1987 la agencia estadounidense de medicamentos y dispositivos médicos, la FDA (*Food and Drug Administration*), exigió un plan de corrección. Leveson y Turner concluyen que no hubo un único culpable ni un único error: hubo un software sin revisión independiente, un análisis de seguridad que casi daba por imposible el fallo del programa, una respuesta defensiva ante los reportes y una cultura en la que el sistema, no las personas, tenía la palabra.

### Práctica (en la terminal): Reproduce en pequeño una condición de carrera

Con Python 3 vas a simular, a escala, el fallo del Therac-25: un equipo que lee el modo una sola vez, mientras el operador lo corrige en pantalla, con dos hilos del programa que avanzan a la vez. Es un modelo de juguete (usa pausas de menos de un segundo en lugar de ocho), pero tiene la misma forma. Guarda el programa como `carrera.py`.

```
import threading, time

pantalla = {"modo": "X"}   # lo que ve y edita el operador (X = rayos X, E = electrones)
equipo = {}                # lo que el equipo configuró de verdad

def preparar():
    modo = pantalla["modo"]          # lee el modo una sola vez, al empezar
    time.sleep(0.8)                  # los imanes tardan en moverse
    equipo["modo"] = modo

def operador(espera):
    time.sleep(espera)
    pantalla["modo"] = "E"           # el operador corrige el modo en pantalla
    if "modo" in equipo:             # si el equipo ya estaba listo, se reconfigura
        preparar()

def sesion(espera):
    pantalla["modo"] = "X"
    equipo.clear()
    hilos = [threading.Thread(target=preparar), threading.Thread(target=operador, args=(espera,))]
    for h in hilos: h.start()
    for h in hilos: h.join()
    ok = pantalla["modo"] == equipo["modo"]
    print(f"corrige a los {espera} s | pantalla: {pantalla['modo']} | equipo: {equipo['modo']} |", "coherente" if ok else "INCONSISTENTE")

for espera in (1.5, 0.3, 0.1):
    sesion(espera)
```

```
# Windows (PowerShell)
python carrera.py

# macOS y Linux
python3 carrera.py
```

1. Anota para cada corrección si el resultado es coherente o inconsistente.
2. Cambia el `0.3` por `0.9` y vuelve a correr el programa: ¿dónde queda el límite?
3. Arréglalo: al terminar `preparar`, compara `modo` con `pantalla["modo"]` y, si cambió, vuelve a preparar. Corre otra vez las tres correcciones.

**Qué observar:** la corrección lenta sale bien y las rápidas fallan, igual que en la máquina real: el error depende del momento, no de lo que se teclea. Con un operador veloz el fallo es seguro; con uno lento nunca aparece en una prueba. Fíjate también en que el arreglo cabe en tres líneas: lo caro no fue corregir el código, fue no buscar el problema.

## El escándalo Horizon del correo británico: cuando se le cree al sistema y no a las personas

Imagina que trabajas en una pequeña tienda que además presta servicios de correo, y al cerrar la caja el sistema dice que faltan 8.000 libras. Tú sabes que no las tomaste. Si llamas a la línea de ayuda te dicen que nadie más ha reportado el problema, y tu contrato dice que los faltantes los pagas tú. ¿A quién le creen?

Horizon fue el sistema de contabilidad y de caja que la empresa postal británica, el Post Office, instaló desde 1999 en miles de sucursales, la mayoría dirigidas por pequeños empresarios, los *subpostmasters* (administradores de sucursales por contrato). Lo desarrolló una empresa informática, hoy Fujitsu. Desde sus primeros años aparecieron faltantes de contabilidad que los administradores no podían explicar. El Post Office sostuvo que el sistema era robusto, exigió que cubrieran los saldos de su bolsillo y, en cientos de casos, los procesó por robo, fraude o contabilidad falsa.

En un país donde la ley presume que un sistema informático funciona correctamente salvo que alguien demuestre lo contrario, esa presunción tuvo un efecto práctico: la carga de la prueba recayó en quien menos podía llevarla. Una persona sin acceso a los registros del sistema tenía que probar que un programa que no podía ver estaba equivocado. Más de 900 personas fueron procesadas entre 2000 y 2014 (una parte importante por el propio Post Office, que tenía facultad de acusar por su cuenta); algunas fueron a la cárcel, otras perdieron sus negocios, su casa o su reputación, y hubo suicidios que los familiares y la investigación pública han relacionado con el caso.

La primera crítica seria llegó desde la prensa especializada en informática en 2009, y siguió con un grupo de administradores que se organizó en una asociación y llevó el caso a los tribunales civiles. En 2019, la sentencia del juez Fraser en el caso *Bates y otros contra Post Office* («Horizon Issues») concluyó que el sistema tenía **errores y defectos** (*bugs, errors and defects*) capaces de producir faltantes aparentes, y que el Post Office había sostenido durante años una versión de su robustez que no resistía la prueba. El caso civil se cerró ese año con un acuerdo de unos 58 millones de libras. En 2021 la Corte de Apelaciones anuló las primeras condenas, y en 2024, tras la atención pública que despertó una serie de televisión, el Parlamento británico aprobó una ley (*Post Office (Horizon System) Offences Act 2024*) que anula en bloque las condenas por esos delitos en Inglaterra, Gales e Irlanda del Norte. Una investigación pública independiente (*Post Office Horizon IT Inquiry*) sigue estableciendo responsabilidades.

*Diagrama: **La cadena del daño del caso Horizon.** De 1999 a 2024, en seis pasos. Los cuatro primeros llevan un punto en que alguien pudo detenerla: contratos que no den por hecho que el sistema nunca falla, tratar las quejas repetidas como un patrón, investigar el sistema antes de acusar a las personas y escuchar la auditoría forense. Los dos últimos son la corrección tardía. El error de software es solo el primer eslabón.* ([ver el diagrama](https://aaramirez.github.io/etica-de-la-computacion/01-por-que-etica.html#01-diagrama-2))

Conviene contar lo que se sabía entonces, con la justicia que pide el caso. Los sistemas contables grandes tienen errores, y nadie en 1999 esperaba que uno fuera perfecto. Lo que hizo el daño no fue el error, sino la forma de tratarlo: cada queja se atendió como un caso aislado, las evidencias de que otros administradores tenían el mismo problema se mantuvieron separadas, el hecho de que el proveedor podía intervenir las cuentas de una sucursal a distancia se negó durante años, y la institución que operaba el sistema era además quien investigaba y acusaba. Cada decisión, aislada, se podía defender. La cadena completa, no.

## Volkswagen (2015): código escrito para engañar a la prueba de emisiones

En los casos anteriores nadie quería el daño. Este es distinto: aquí el código hace exactamente lo que alguien decidió que hiciera, y lo que decidió fue engañar.

Hasta aquí vimos errores. Una **función de trampa** (*defeat device*, dispositivo de desactivación) es otra cosa: un software que reconoce cuándo lo están evaluando y se comporta distinto. Los motores diésel de Volkswagen del tipo EA189 necesitaban controlar los **óxidos de nitrógeno** (NOx, *nitrogen oxides*), contaminantes del aire que dañan los pulmones, y la forma de hacerlo tenía costos de dinero, de consumo y de rendimiento. El software del motor comparaba datos como la posición del volante, la velocidad, la duración del recorrido y la presión atmosférica. Si el patrón se parecía al de una prueba de laboratorio (el auto sobre rodillos, con el volante quieto), activaba el control completo de emisiones. Fuera de la prueba, lo reducía y el auto contaminaba mucho más.

El engaño se descubrió por una medición independiente. En 2013 y 2014, un grupo de la Universidad de Virginia Occidental, por encargo de una organización de investigación sobre transporte (el ICCT, *International Council on Clean Transportation*), midió las emisiones de tres autos diésel en carretera real. Dos eran Volkswagen y emitían entre 5 y 35 veces el límite estadounidense de NOx, según el modelo y el tipo de recorrido; el tercero cumplía. Volkswagen ofreció a las autoridades de California un «retiro voluntario» con un parche de software, que no solucionó el problema, y las autoridades siguieron presionando. En septiembre de 2015, la agencia ambiental de Estados Unidos (la EPA, *Environmental Protection Agency*) emitió un aviso de infracción y la empresa admitió el dispositivo. Las cifras que se manejan son de unos 11 millones de vehículos en todo el mundo, de los cuales unos 500.000 en Estados Unidos.

Las consecuencias legales fueron amplias. En Estados Unidos, la empresa acordó en 2016 y 2017 pagos por más de 14.000 millones de dólares a propietarios y a programas ambientales, y en enero de 2017 acordó declararse culpable de cargos penales (la declaración formal fue en marzo de 2017); el acuerdo penal y civil con el Departamento de Justicia sumaba 4.300 millones de dólares. Varios ingenieros y directivos fueron acusados. El ingeniero James Liang, que cooperó con la fiscalía, fue condenado a 40 meses de prisión, y Oliver Schmidt, directivo de cumplimiento ambiental de la empresa en Estados Unidos, a siete años.

*Diagrama: **La cadena del engaño de Volkswagen.** De 2006 a 2017. Cuatro de los seis pasos llevan su punto de parada: decir que el motor no llegaba, negarse a escribir la función o denunciarla, que alguien en la cadena de aprobación preguntara, y reconocer el engaño cuando llegó la medición. Es el único caso del capítulo en el que no hubo error: hubo decisión.* ([ver el diagrama](https://aaramirez.github.io/etica-de-la-computacion/01-por-que-etica.html#01-diagrama-3))

Lo que enseña este caso es otra cosa que los dos anteriores. Aquí el código **funciona exactamente como se pidió**, y el dilema ético no está en el programa sino en quienes lo escribieron, lo revisaron y lo callaron. Una función que reconoce la prueba tiene muchos autores: quien la pidió, quien la programó, quien la integró al motor, quien certificó el modelo, quien miró para otro lado. En los juicios, algunos dijeron que seguían órdenes. Ese argumento («solo hice lo que me pidieron») es precisamente el que el capítulo 3 examina con el código de ética profesional.

### Práctica (en el navegador): Lee cómo describe el engaño un documento oficial

Abre en el navegador la página de la EPA sobre el caso (`https://www.epa.gov/vw/learn-about-volkswagen-violations`). Es de solo lectura y no pide registro. Busca la descripción del dispositivo y las fechas, y apunta con tus palabras cómo lo explica la agencia.

1. Anota qué modelos y años aparecen y qué contaminante se menciona.
2. Busca la frase que explica cómo reconoce el software que lo están probando.
3. Anota qué le exige la agencia a la empresa y a los dueños de los autos.

**Qué observar:** el texto oficial describe el dispositivo por su comportamiento (qué mide, qué activa, cuándo), no con adjetivos. Es el lenguaje con el que se hace una acusación que resista un tribunal, y el que usarás tú al documentar una decisión técnica con implicaciones éticas.

## Boeing 737 MAX: un sensor, un software y una decisión de negocio

Piensa en el piloto automático de un auto que frena solo cuando cree ver un obstáculo. Si ve uno que no existe, frena en seco en plena carretera, y el conductor tiene que adivinar en pocos segundos qué ocurre. Ahora sube eso a 10.000 metros.

El 737 MAX es la versión con motores nuevos y más grandes del 737, un avión de pasajeros diseñado en los años sesenta. Boeing decidió modernizarlo, en lugar de diseñar uno nuevo, para competir con la versión nueva del Airbus A320 y para que los pilotos del 737 pudieran pasar al MAX sin un entrenamiento largo en simulador, algo que los clientes valoraban. Los motores nuevos eran más grandes y había que colocarlos más adelante y más arriba en el ala, lo que cambiaba la forma en que el avión se comportaba en ciertas maniobras: tendía a levantar el morro. Para compensarlo se añadió una pieza de software, el **MCAS** (*Maneuvering Characteristics Augmentation System*, sistema de aumento de las características de maniobra), que empujaba la nariz hacia abajo cuando creía que el avión estaba demasiado inclinado hacia arriba.

La decisión de diseño que importa es esta: el MCAS decidía según **un solo sensor** del ángulo de ataque (*angle of attack*, el ángulo entre las alas y el aire). Si ese sensor fallaba y daba una lectura falsa de morro demasiado alto, el sistema empujaba la nariz hacia abajo una y otra vez. En su versión final tenía más autoridad sobre el avión que en las primeras pruebas, la alerta de desacuerdo entre sensores no era de serie, y las explicaciones al público y a los pilotos sobre el MCAS fueron mínimas: muchos pilotos supieron del sistema después del primer accidente.

El 29 de octubre de 2018 cayó al mar el vuelo 610 de Lion Air (189 muertos) y el 10 de marzo de 2019, el vuelo 302 de Ethiopian Airlines (157 muertos). En total, 346 personas. Los aviones se mantuvieron en tierra en todo el mundo desde marzo de 2019 hasta noviembre de 2020 en Estados Unidos. En enero de 2021, el Departamento de Justicia de Estados Unidos acordó con Boeing aplazar el proceso penal (una figura que se llama *acuerdo de enjuiciamiento diferido*) a cambio de pagos por unos 2.500 millones de dólares, tras acusar a la empresa de engañar al regulador sobre el MCAS durante la certificación. La historia judicial siguió: en mayo de 2025 el Departamento de Justicia pactó un acuerdo de no enjuiciamiento, con más de 1.100 millones de dólares entre multa, inversión en cumplimiento y seguridad y un fondo para las familias, y el 6 de noviembre de 2025 el juez Reed O'Connor desestimó el caso penal, aunque escribió que el acuerdo no asegura la rendición de cuentas que exige la seguridad de los pasajeros. Muchas familias de las víctimas se habían opuesto.

Es justo contar también lo que dicen las distintas partes. Los informes de los accidentes mencionan factores en cada vuelo además del MCAS: en el de Lion Air, un sensor reemplazado y mal calibrado en un vuelo anterior y un problema de mantenimiento; y, en algunos informes, observaciones sobre la respuesta de las tripulaciones. Boeing sostuvo que los accidentes fueron una cadena de eventos. Pero las investigaciones oficiales (la de la comisión de la Cámara de Representantes de Estados Unidos, la de las autoridades de Indonesia y Etiopía) coinciden en que el diseño del MCAS y la forma en que se certificó dejaron una barrera que nadie debió haber quitado. Cada decisión parecía razonable en su lugar: ahorrar entrenamiento, ahorrar un sensor, delegar parte de la revisión. Juntas se sumaron.

*Diagrama: **La cadena del daño del 737 MAX.** De 2011 a 2020. Cinco de los seis pasos llevan un punto de parada: decidir entre un avión nuevo o un entrenamiento, volver a analizar el riesgo cuando el sistema se fortaleció, usar dos sensores y una alerta de serie, tener una revisión independiente del regulador y dejar los aviones en tierra tras el primer accidente.* ([ver el diagrama](https://aaramirez.github.io/etica-de-la-computacion/01-por-que-etica.html#01-diagrama-4))

Ahora te toca a ti. En el laboratorio verás los cuatro casos como cadenas de seis decisiones mezcladas. Ordénalas y marca en cuáles alguien pudo detener el daño; después compara con lo que muestran las fuentes.

> **Laboratorio interactivo: La cadena del daño: ordena las decisiones de cada caso y marca dónde alguien pudo detenerlo**
>
> Elige un caso (Therac-25, Horizon, Volkswagen o 737 MAX). Las seis decisiones aparecen mezcladas: pulsa las tarjetas en el orden en que ocurrieron. Después marca en cuáles crees que alguien pudo detener la cadena con medidas ordinarias y pulsa «Revisar». El laboratorio compara con los puntos de parada que muestran las investigaciones y señala quién estaba en posición de actuar. Prueba los cuatro casos y fíjate en cuántos puntos de parada aparecen antes de que muera alguien.
>
> Un «punto de parada» es una decisión en la que, con medidas ordinarias (una revisión, un aviso, una pregunta), alguien pudo evitar el daño. Es un juicio de las investigaciones públicas y no una acusación a personas concretas: míralo como un ejercicio de diseño de procesos.
>
> Se usa en la página: https://aaramirez.github.io/etica-de-la-computacion/01-por-que-etica.html#01-lab-1

## La tecnología no es neutral: los valores que quedan en el diseño

Una frase que se oye mucho en las empresas de tecnología es «la tecnología es neutral: depende de cómo se use». Tiene algo de verdad: un cuchillo sirve para cortar pan o para herir, y el cuchillo no decide. Pero el software se parece menos a un cuchillo y más a un reglamento: define qué se puede hacer, qué es fácil, qué es difícil y qué es invisible, antes de que nadie lo use.

El historiador Melvin Kranzberg lo resumió en 1986 en la primera de sus leyes de la tecnología: «la tecnología no es buena ni mala, ni tampoco neutral». El teórico político Langdon Winner argumentó en 1980, en «¿Tienen política los artefactos?» (*Do Artifacts Have Politics?*), que ciertos diseños encarnan formas de poder, y dio un ejemplo famoso: los pasos elevados bajos de ciertas vías de Long Island, supuestamente construidos bajo para impedir el paso de autobuses y, con ellos, de personas sin auto. Esa historia concreta (atribuida al urbanista Robert Moses) ha sido discutida por otros historiadores, que dudan de la intención. Pero el argumento de fondo no depende de ella: un diseño deja valores en lo construido, intencionales o no, y esos valores siguen actuando después de que los autores se van.

En software esto se ve en lo pequeño. Algunos ejemplos que no son casos famosos, solo decisiones cotidianas:

- **Los valores por omisión** (*defaults*). Si el rastreo de ubicación viene activado de fábrica, la mayoría de las personas lo dejará activado: no por convicción, sino porque cambiarlo cuesta. Quien elige el valor por omisión decide por millones.
- **Los campos de un formulario.** Un formulario que exige «apellido paterno y materno» o dos nombres deja fuera a quien no encaja. El esquema de base de datos es una opinión sobre cómo son las personas.
- **Lo que se mide.** Un tablero que muestra solo «pedidos por hora» le dice al equipo que importa la rapidez, no el cansancio.
- **Lo que es fácil de cancelar.** Un flujo de cancelación con cuatro pantallas dice que retener al cliente vale más que respetar su decisión de irse.

Lawrence Lessig, jurista de Harvard, lo condensó en 1999 en una frase: *code is law*, «el código es ley». Un reglamento escrito en un manual se discute; uno escrito en el código se aplica solo, a todos y a la vez, sin que nadie lo lea. Por eso quien lo escribe tiene una responsabilidad que no tiene el que usa la herramienta.

*Diagrama: **Los valores quedan en el diseño.** Tres filas, cada una con tres recuadros: una decisión de diseño, el valor que queda dentro y cómo lo vive la persona. Un paso elevado bajo (el ejemplo discutido de Winner), un rastreo activado por defecto y un «Cancelar» a cuatro pantallas de profundidad. En ninguna hubo una decisión escrita como «decisión»: eso es lo que las hace fáciles de pasar por alto.* ([ver el diagrama](https://aaramirez.github.io/etica-de-la-computacion/01-por-que-etica.html#01-diagrama-5))

La idea no es que todo diseño sea malo, sino que **ningún diseño es inocente**. Cuando el equipo de Reparto Ejemplo decide qué casilla viene marcada, también decide algo. La pregunta útil no es «¿es neutral?», sino «¿qué valor estoy dejando aquí y quién lo paga?».

## Escala y opacidad: lo que hace distintos los dilemas del software

Si los dilemas de la tecnología fueran los mismos de siempre, bastaría con la ética de siempre. Pero el filósofo James Moor, en un texto de 1985 («¿Qué es la ética de la computación?», *What Is Computer Ethics?*), argumentó que el computador crea **vacíos de política** (*policy vacuums*): situaciones nuevas para las que no hay reglas, porque la tecnología permite hacer cosas que antes no se podían. Y lo atribuyó a su **maleabilidad lógica** (*logical malleability*): un computador puede configurarse para hacer casi cualquier cosa, así que casi cualquier cosa se vuelve posible antes de que alguien decida si debería hacerse.

A eso hay que agregar dos rasgos que los casos de este capítulo muestran de forma clara.

**Escala.** Un error humano afecta a una persona. Un error en el software afecta a todas las personas que lo usan, a la vez, con la misma decisión. Una condición de carrera que ocurre una vez entre mil sesiones es un detalle estadístico para un taller artesanal, y una certeza semanal para una empresa con millones de operaciones. El costo de copiar software es casi cero, y por eso su alcance también lo es: lo que un equipo decide un martes lo viven millones el miércoles.

**Opacidad.** El software es difícil de ver desde fuera. Quien sufre una decisión automática casi nunca puede leer el código, mirar los registros ni preguntar al programa por qué. Los administradores de Horizon no podían ver qué pasaba dentro del sistema; los dueños de los Volkswagen no tenían forma de saber que su auto cambiaba de comportamiento cuando lo probaban; los pilotos del MAX no sabían del MCAS. Y a veces ni siquiera los autores entienden del todo lo que construyeron: los sistemas complejos fallan de maneras que nadie previó. Esa opacidad separa a quien decide de quien sufre las consecuencias: los afectados no conocen al equipo, y el equipo no conoce a los afectados.

| Caso | Escala | Opacidad |
|---|---|---|
| Therac-25 | Seis pacientes en cuatro centros; la misma máquina en muchos más | Mensajes de error sin explicación; software sin revisión externa |
| Horizon | Más de 900 procesados; miles de sucursales | Los administradores no podían ver el sistema ni sus registros |
| Volkswagen | Unos 11 millones de vehículos | El engaño se activaba solo cuando alguien medía |
| 737 MAX | Una flota entera; 346 muertos en dos vuelos | Los pilotos no conocían el MCAS |

Hay un tercer factor, que es más sutil: la **distancia**. Entre quien escribe una línea y quien resulta afectado hay capas: un producto, un contrato, un jefe, un regulador. Cada capa reparte la responsabilidad hasta que parece que no la tiene nadie. Por eso los dilemas del software necesitan una atención especial: son decisiones con alcance de política pública, tomadas por personas que no se ven a sí mismas como quienes toman decisiones públicas.

## La empresa del curso: una app de reparto con tres fundadores

A partir de aquí el curso tiene un hilo. **Reparto Ejemplo** (`www.reparto.ejemplo.com`) es una app ficticia de reparto a domicilio: una aplicación para clientes, otra llamada «Reparto Ejemplo Socio» para repartidores y un panel web para restaurantes. Nació en **Ciudad Ejemplo**, la ciudad de barrios Centro, Puerto, Mirador, La Vega, El Prado, San Rafael, Los Cedros y Bellavista.

| Año | Momento |
|---|---|
| 2019 | La fundan tres personas en una oficina prestada en Centro: 25 restaurantes, 40 repartidores, todo en Ciudad Ejemplo. |
| 2020-2021 | La pandemia multiplica los pedidos por 10 y llega a 4 ciudades. |
| 2023 | Lanza **Reparto Plus**, una suscripción de 4,99 USD al mes con envío gratis en pedidos desde 15 USD. |
| 2026 (hoy) | 11 ciudades, 2,4 millones de usuarios registrados (900.000 activos al mes), 6.500 restaurantes, 8.000 repartidores activos al mes, 120.000 pedidos al día y 420 empleados. |

*Diagrama: **Reparto Ejemplo en una línea de tiempo.** Cuatro momentos, de 2019 a 2026, y debajo los tres fundadores con su papel. De una ciudad a once, con cada cifra llegaron decisiones que en 2019 no existían.* ([ver el diagrama](https://aaramirez.github.io/etica-de-la-computacion/01-por-que-etica.html#01-diagrama-6))

Los tres fundadores son los únicos personajes de la empresa con nombre; las demás personas van por su papel («el equipo de pagos», «la abogada de la empresa»):

- **Mauricio Quiroga**, director ejecutivo: el negocio, los inversionistas y las fechas de lanzamiento. Empuja el crecimiento, y no es un villano: una empresa que no crece desaparece, y con ella los empleos de 420 personas y los ingresos de 8.000 repartidores.
- **Adriana Castillo**, directora de tecnología: escribió la primera versión de la app y responde por la plataforma y la seguridad.
- **Rubén Mejía**, director de operaciones: restaurantes y repartidores. Empezó repartiendo él mismo en bicicleta.

También aparecen, cuando haga falta, **Pilar Ugarte** (clienta, vive en Los Cedros y trabaja en Centro) y **Wilson Arteaga** (repartidor en moto, vive en San Rafael y trabaja unas 45 horas a la semana). Y aparecerás tú: una persona que entra como desarrolladora al equipo de la app. A Reparto Ejemplo le competirá otra aplicación, Rápido Ejemplo.

Cada capítulo traerá una decisión de la empresa. En el capítulo 2, el primero con dilema, los fundadores estudian cómo pagar a los repartidores y si la propina del cliente debe contar para una garantía mínima por pedido. En el capítulo 3 tú tendrás que decidir si lanzas una función con una falla conocida. Más adelante vendrán las licencias de lo que usa la app, los datos de ubicación, la cancelación de la suscripción, la vulnerabilidad de una competidora y, al final, un informe ético sobre una propuesta de rastreo continuo.

> **En la práctica.** **Dónde vive esto hoy.** Los equipos de software de cualquier empresa de tamaño mediano trabajan en este terreno aunque no lo llamen «ética»: las revisiones de diseño con una pregunta sobre riesgos, los registros de decisiones de arquitectura (*architecture decision records*, que anotan quién decidió qué y por qué), los análisis posteriores a un incidente sin buscar culpables (*blameless postmortems*) y los códigos de conducta profesionales, como el de la ACM (*Association for Computing Machinery*) de 2018, que desde su primer principio pide contribuir al bienestar de la sociedad y evitar el daño. Este curso usa esas herramientas como punto de partida.

## La idea clave

El software encarna decisiones: alguien las tomó, aunque nadie las haya escrito como decisiones. El Therac-25, Horizon, Volkswagen y el 737 MAX no comparten una tecnología ni una industria, comparten una forma: decisiones razonables en apariencia, tomadas en lugares distintos, que juntas produjeron un daño a escala, sin que los afectados pudieran verlo venir. Quien escribe el código no es un espectador de lo que ese código hace.

## Pruébate

### Pruébate

- **¿Qué es una condición de carrera y por qué es difícil encontrarla con pruebas normales?**
  Respuesta: Es un error que depende del orden o del momento exacto en que dos cosas ocurren a la vez. Aparece solo en ciertos momentos y casi nunca durante una prueba ordinaria, porque esos momentos son raros.
- **¿Qué cambió entre el Therac-20 y el Therac-25 que dejó al descubierto fallas de software antiguas?**
  Respuesta: En el Therac-25 se quitaron los seguros de hardware independientes, que antes frenaban una configuración peligrosa. Los errores del programa ya existían, pero el hardware los ocultaba.
- **¿Qué tuvo de particular el caso Horizon frente a los otros tres: dónde estuvo el mayor daño?**
  Respuesta: En cómo se trató el error: se le creyó al sistema y no a las personas, y la misma institución operaba el sistema, investigaba y acusaba. El fallo del programa fue el primer eslabón.
- **¿Por qué Volkswagen es un caso distinto de un error de programación?**
  Respuesta: Porque el código funcionaba como se pidió: reconocía la prueba y activaba el control de emisiones solo entonces. El dilema no está en el programa sino en quienes lo pidieron, lo escribieron, lo revisaron y lo callaron.
- **Menciona dos decisiones del 737 MAX que, vistas por separado, parecían razonables y juntas se volvieron peligrosas.**
  Respuesta: Ahorrar entrenamiento a los pilotos al reutilizar el avión, y apoyar el MCAS en un solo sensor, junto con delegar parte de la revisión de certificación.
- **¿Qué significa que «la tecnología no es neutral» y por qué un valor por omisión es un ejemplo?**
  Respuesta: Que el diseño deja valores en lo construido, intencionales o no. Un valor por omisión decide por la mayoría, porque casi nadie cambia lo que ya viene elegido.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un rad o un gray y cómo se calcula la dosis de un tratamiento de radioterapia?
   Pista: busca «gray unit absorbed dose radiotherapy».
2. ¿Qué ha propuesto la Law Commission de Inglaterra y Gales para cambiar esa presunción cuando un sistema informático es la prueba en un juicio?
   Pista: busca «Law Commission evidence generated by computer systems».
3. ¿Cómo se miden las emisiones de un auto en carretera real (con equipos portátiles, PEMS) y en qué se diferencia de una prueba de laboratorio?
   Pista: busca «PEMS portable emissions measurement system real driving emissions».
4. ¿Cómo funciona un sensor de ángulo de ataque (una pequeña veleta en el fuselaje) y por qué puede dar una lectura falsa?
   Pista: busca «angle of attack sensor vane how it works».
5. ¿Qué es la certificación delegada (*ODA*) de la autoridad de aviación de Estados Unidos (FAA, *Federal Aviation Administration*) y qué se cambió tras los accidentes del MAX?
   Pista: busca «Organization Designation Authorization FAA reform 2020».

## Para saber más

### Para saber más

- [Leveson y Turner, «An Investigation of the Therac-25 Accidents» (1993)](https://web.mit.edu/6.033/2004/wwwdocs/papers/Therac_1.html) · el artículo original, en inglés
- [Wikipedia, «Therac-25»](https://en.wikipedia.org/wiki/Therac-25) · resumen con fuentes, en inglés
- [Wikipedia, «British Post Office scandal»](https://en.wikipedia.org/wiki/British_Post_Office_scandal) · la historia completa del caso Horizon, en inglés
- [Sentencia Bates v Post Office (2019), anexo sobre fallas del sistema](https://www.judiciary.uk/wp-content/uploads/2019/12/bates-v-post-office-appendix-1.pdf) · el texto judicial, en inglés
- [Ley británica de 2024 que anula las condenas de Horizon](https://www.legislation.gov.uk/ukpga/2024/22/contents) · el texto oficial, en inglés
- [EPA, «Learn About Volkswagen Violations»](https://www.epa.gov/vw/learn-about-volkswagen-violations) · la descripción oficial del dispositivo, en inglés
- [Departamento de Justicia de EE. UU., acuerdo con Volkswagen (2017)](https://www.justice.gov/opa/pr/volkswagen-ag-agrees-plead-guilty-and-pay-43-billion-criminal-and-civil-penalties-six) · comunicado oficial, en inglés
- [Departamento de Justicia de EE. UU., acuerdo con Boeing (2021)](https://www.justice.gov/opa/pr/boeing-charged-737-max-fraud-conspiracy-and-agrees-pay-over-25-billion) · comunicado oficial, en inglés
- [Wikipedia, «Boeing 737 MAX groundings»](https://en.wikipedia.org/wiki/Boeing_737_MAX_groundings) · cronología del caso, en inglés
- [Langdon Winner, «Do Artifacts Have Politics?»](https://en.wikipedia.org/wiki/Do_Artifacts_Have_Politics%3F) · el artículo de 1980 y su discusión, en inglés
- [ACM, Código de ética y conducta profesional (2018)](https://ethics.acm.org/code-of-ethics/) · el código que usa el curso, en inglés
