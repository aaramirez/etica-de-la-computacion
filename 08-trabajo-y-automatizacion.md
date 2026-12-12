---
titulo: "Trabajo, automatización y economía de plataformas"
curso: "Ética y sociedad de la computación"
posicion: "Capítulo 08 de 12"
url: https://aaramirez.github.io/etica-de-la-computacion/08-trabajo-y-automatizacion.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Trabajo, automatización y economía de plataformas

*Wilson Arteaga reparte en moto en San Rafael unas 45 horas a la semana. Nadie le fija un horario ni un jefe le da órdenes, pero una aplicación decide qué pedidos le llegan, mide cuánto tarda, le pone una nota y puede cerrarle la cuenta. Con las cifras de la empresa, una hora suya vale 10,14 USD brutos y 8,84 después de pagar la moto. Este capítulo recorre qué pasa con el trabajo cuando el software lo reemplaza, lo coordina o lo vigila, desde los luditas hasta el algoritmo que asigna pedidos, y pregunta quién debe poder explicar y discutir esas reglas.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/etica-de-la-computacion/08-trabajo-y-automatizacion.html.

El material de Computación está en proceso de curado: puede tener errores.

## De los luditas a hoy: la historia de la automatización y el empleo

Cada vez que una máquina hace una tarea que hacía una persona, aparece la misma pregunta: ¿qué será de quienes la hacían? La respuesta ha sido tan distinta de un caso a otro que conviene mirarla con calma antes de opinar.

> **Imagínalo así.** Piensa en el oficio de calculista. Hace un siglo había personas cuyo trabajo era sumar y multiplicar a mano para una empresa. La calculadora y después la hoja de cálculo acabaron con ese oficio, y a la vez crearon millones de puestos de gente que usa las cifras para decidir. El trabajo total no desapareció; cambió de lugar, de nombre y de dueño. Y a la persona que sumaba a mano, nadie le garantizó un puesto en el lugar nuevo.

Entre 1811 y 1816, en el centro y el norte de Inglaterra, grupos de tejedores y de otros oficios textiles rompieron telares y máquinas en acciones nocturnas que firmaban con el nombre de un líder imaginario, Ned Ludd. Se los llama **luditas** (*Luddites*) y la palabra quedó como insulto contra quien rechaza la tecnología. La historia es más precisa: eran trabajadores calificados que protestaban por salarios, por talleres que saltaban las reglas de aprendizaje del oficio y por productos de baja calidad que abarataban su trabajo; las máquinas eran el blanco porque eran el instrumento. El gobierno respondió con soldados y con la ley de 1812 (*Frame-Breaking Act*), que castigaba con la muerte romper telares. La lección no es que tuvieran razón en destruir máquinas, sino que el conflicto era sobre quién gana con la máquina y quién paga la transición.

*Diagrama: **Dos siglos de la misma pregunta.** Línea de tiempo con seis hitos: los luditas (1811-1816); Keynes y el «desempleo tecnológico» (1930); Autor, Levy y Murnane y el análisis por tareas (2003); Frey y Osborne y su 47 % (2013); la OCDE y su 9 % (2016); y las sentencias y normas sobre trabajo en plataformas (2021 a 2024). Debajo, una nota: el 47 % y el 9 % miden cosas distintas, ocupaciones enteras o tareas dentro de cada ocupación.* ([ver el diagrama](https://aaramirez.github.io/etica-de-la-computacion/08-trabajo-y-automatizacion.html#08-diagrama-1))

En 1930 John Maynard Keynes llamó **desempleo tecnológico** (*technological unemployment*) al que se produce porque descubrimos formas de ahorrar trabajo más rápido de lo que descubrimos nuevos usos para él, y lo describió como una fase temporal de desajuste, no como una condena. Los datos largos le dan razón en parte: el empleo total no ha caído con cada oleada de máquinas. El economista David Autor, en un artículo de 2015, recuerda un ejemplo útil: en Estados Unidos los cajeros automáticos se multiplicaron desde los años ochenta y, aun así, el número de cajeros de banco no bajó; el oficio cambió, y hoy se dedica más a la atención y a la venta.

Pero «el empleo total no cae» y «a nadie le pasa nada» son frases muy distintas. Acemoglu y Restrepo estudiaron en Estados Unidos los años 1990 a 2007 y encontraron que, en las zonas más expuestas, cada robot industrial más por cada mil trabajadores se asociaba con menos empleo y menores salarios (cerca de 0,2 puntos porcentuales de empleo y 0,4 % de salario). La transición tiene perdedores concentrados en lugares y oficios concretos, y la compensación no llega sola. El tema de fondo para este curso es ese: no si la tecnología destruye o crea trabajo en promedio, sino quién queda del lado perdedor, quién lo decide y qué se le debe.

## Qué tareas se automatizan y qué empleos cambian

Durante años se habló de «robots que quitan empleos». Un cambio de mirada, propuesto en 2003 por David Autor, Frank Levy y Richard Murnane, ordena el debate: un empleo es un **conjunto de tareas**, y lo que se automatiza son tareas. Ellos clasificaron las tareas en dos ejes: **rutinarias** (*routine*, se pueden describir con reglas explícitas) o **no rutinarias**, y **cognitivas** o **manuales**. Los computadores sustituyen bien las rutinarias, porque basta con escribir las reglas, y complementan a las no rutinarias de análisis y de trato.

*Diagrama: **Se automatizan tareas, no empleos.** Una matriz de dos por dos con ejemplos de la empresa del curso. Cognitivas rutinarias: conciliar pagos o clasificar reseñas simples. Cognitivas no rutinarias: diseñar la asignación o negociar con un restaurante. Manuales rutinarias: armar pedidos en una cocina industrial. Manuales no rutinarias: repartir en moto entre el tráfico, difícil de automatizar hoy. La pregunta útil es qué tareas cambian y quién gana con el cambio.* ([ver el diagrama](https://aaramirez.github.io/etica-de-la-computacion/08-trabajo-y-automatizacion.html#08-diagrama-2))

Con ese marco se entienden estimaciones que parecen contradecirse. En 2013 Carl Frey y Michael Osborne, de Oxford, estimaron que el 47 % de los empleos de Estados Unidos tenía un riesgo alto de automatizarse en una o dos décadas. En 2016 Melanie Arntz, Terry Gregory y Ulrich Zierahn, para la OCDE (Organización para la Cooperación y el Desarrollo Económicos), partieron de las tareas dentro de cada empleo y estimaron que solo cerca del 9 % de los empleos de la OCDE tiene un riesgo alto, porque la mayoría de los empleos mezcla tareas fáciles y difíciles de automatizar. Ninguna cifra es una predicción: son medidas de **exposición** (cuánto de un empleo se podría automatizar técnicamente), que no dicen si se hará, ni cuándo, ni qué pasará con quien lo hacía.

En Reparto Ejemplo se ve claro. La asignación de pedidos, que en 2019 la hacían a mano dos personas con un mapa y un teléfono, hoy la hace un algoritmo: esa tarea cambió de manos. Los chats de soporte resuelven por reglas las consultas simples y pasan a una persona las difíciles, de modo que el puesto de soporte ahora es más complejo y de menos gente. En cambio entregar un pedido en una puerta, con el tráfico y el trato, sigue siendo humano. Lo que sí se automatizó fue la **coordinación** de quien reparte, y de ahí sale el resto del capítulo.

Para quien desarrolla hay una decisión de diseño con peso ético, y es que un mismo avance técnico puede **sustituir** (el sistema hace la tarea, la persona sobra) o **aumentar** (el sistema ayuda y la persona hace más y mejor). Elegir entre las dos rara vez es técnico: depende de quién paga el sistema y de qué se mide como éxito. Y quien automatiza una tarea ajena carga con una pregunta: ¿se consultó a las personas que la hacen y se pensó qué será de ellas?

## Trabajo por plataforma: repartidores, conductores y trabajadores independientes

Wilson aparece en la app «Reparto Ejemplo Socio» como **socio independiente**: usa su propia moto, elige cuándo conectarse y paga su combustible y su mantenimiento. Es la figura del **trabajador de plataforma** (*platform worker* o *gig worker*, de *gig*, un trabajo por encargo). Los defensores del modelo destacan la **flexibilidad**: entrar y salir cuando quieras, trabajar para varias apps y no tener horarios. Los críticos señalan el **control**: la aplicación decide qué trabajo recibes, lo mide y te desactiva, y a la vez los costos y los riesgos del trabajo (la moto, un accidente, los días sin pedidos) los carga el trabajador. La discusión de fondo es de clasificación: ¿es un trabajador independiente o dependiente?

Con las cifras del curso, esto es lo que produce una hora de Wilson. Cada pedido medio paga 1,80 USD de base más 0,45 USD por km sobre 3,2 km, o sea 3,24 USD, y la propina media es de 1,10 USD entre el 60 % de los pedidos que la llevan, o 0,66 USD por pedido; con 2,6 pedidos por hora, son 8,42 USD sin propina y 10,14 con ella. La moto le cuesta 0,10 USD por km recorrido, y como además de los 3,2 km con el cliente hace 1,8 km en vacío por pedido, cada pedido le cuesta 0,50 USD: 1,30 USD por hora. Le quedan 8,84 USD por hora, antes de impuestos, seguros, mantenimiento mayor y el tiempo sin pedidos. En una semana de 45 horas son unos 397,80 USD netos. El cliente medio paga 17,00 USD por el pedido (14,50 de comida y 2,50 de envío) y el restaurante se queda con 10,87 USD después de la comisión del 25 %.

*Diagrama: **Una hora de Wilson, de 10,14 USD brutos a 8,84 netos.** Barras horizontales que se acumulan: pago base 4,68 USD (2,6 pedidos por 1,80), pago por kilómetro 3,74 USD (2,6 por 0,45 por 3,2), propina 1,72 USD (2,6 por 0,66), ingreso bruto de 10,14 USD, menos 1,30 USD de moto (2,6 pedidos por 5,0 km por 0,10) y neto de 8,84 USD por hora.* ([ver el diagrama](https://aaramirez.github.io/etica-de-la-computacion/08-trabajo-y-automatizacion.html#08-diagrama-4))

La propina muestra por qué las reglas pesan. En el [capítulo 2](https://aaramirez.github.io/etica-de-la-computacion/02-marcos-eticos.html) se analiza el dilema de una garantía de 5,00 USD por pedido en la que la propina cuenta: si la propina cuenta, la empresa pone menos, y la del cliente le ahorra dinero a la empresa. Aquí solo se retiene la consecuencia sobre el ingreso: con la garantía que cuenta la propina Wilson ganaría 11,83 USD por hora netos, con una garantía que no la cuenta, 13,42; sin garantía, como hoy, 8,84, y subiendo el pago base a 2,40 con la propina encima, 10,40. El tablero de más abajo los reproduce.

Los tribunales y las leyes han empezado a tomar partido en la clasificación, y los resultados no coinciden, así que se cuentan como ejemplos de varios países, sin dar asesoría legal:

- En el **Reino Unido**, en febrero de 2021 la Corte Suprema decidió en *Uber contra Aslam* que los conductores eran *workers*, una categoría intermedia con derecho al salario mínimo y a vacaciones pagadas, y que su tiempo de trabajo incluía el que pasaban conectados y disponibles.
- En **España**, la Corte Suprema declaró en septiembre de 2020 que los repartidores de una plataforma eran empleados, y en 2021 una ley (el Real Decreto-ley 9/2021, la «Ley Rider») estableció la presunción de que lo son y dio a los representantes de los trabajadores derecho a conocer las reglas de los algoritmos que los afectan.
- En **California**, la Proposición 22 (2020) mantuvo a los conductores y repartidores de apps como contratistas independientes, con algunos beneficios mínimos; su validez fue respaldada por la Corte Suprema del estado en 2024.
- En **Chile**, la Ley 21.431 de 2022 creó un régimen para el trabajo en plataformas, con una figura para trabajadores dependientes y otra para independientes.
- En la **Unión Europea** (UE), la Directiva (UE) 2024/2831 establece una presunción de relación laboral cuando la plataforma dirige y controla el trabajo, y fija reglas de gestión algorítmica; el plazo de los Estados miembros para incorporarla era el 2 de diciembre de 2026.

### Práctica (en la terminal): Calcula el ingreso por hora de un repartidor y mira qué cambia con cada regla

Con Python vas a reproducir la cuenta de Wilson y a cambiar el pago, la distancia o la garantía. Guarda el programa como `tablero.py`; usa solo la biblioteca estándar.

```
base, por_km, dist = 1.80, 0.45, 3.2
ped_h, costo_km, vacio = 2.6, 0.10, 1.8
propinas = [(0.0, .40), (0.5, .21), (1.0, .21), (1.5, .09), (2.0, .06), (3.0, .03)]
pago = base + por_km * dist
prop = sum(t * q for t, q in propinas)
moto = (dist + vacio) * costo_km
print("pago", round(pago, 2), "propina", round(prop, 2))
print("bruto/h", round(ped_h * (pago + prop), 2), "neto/h", round(ped_h * (pago + prop - moto), 2))
cuenta = sum(q * max(5, pago + t) for t, q in propinas)
print("garantia 5,00 que cuenta la propina, neto/h", round(ped_h * (cuenta - moto), 2))
```

```
# Windows (PowerShell)
python tablero.py

# macOS y Linux
python3 tablero.py
```

1. Anota el pago por pedido, la propina por pedido y el ingreso bruto y neto por hora.
2. Cambia `ped_h` a 2.0 (una hora lenta) y a 3.2 (una hora buena) y mira el neto.
3. Cambia `vacio` a 3.0 (más kilómetros sin pedido) y mira cuánto baja el neto.

**Qué observar:** con los valores dados salen 3,24 de pago, 0,66 de propina, 10,14 USD brutos y 8,84 netos por hora, y 11,83 con la garantía que cuenta la propina. Una hora lenta (con menos pedidos por hora) baja el neto con más fuerza que cualquier cambio de céntimos en el pago por km: el riesgo de la hora vacía lo carga el repartidor, no la plataforma.

### Práctica (en el navegador): Mira cómo califica una organización independiente el trabajo en plataformas

Abre `https://fair.work`, el sitio de Fairwork, un proyecto de investigación de la Universidad de Oxford y del Centro de Ciencias Sociales de Berlín (WZB) que evalúa plataformas con cinco principios: pago justo, condiciones justas, contratos justos, gestión justa y representación justa. Entra a las calificaciones por país y elige un país y una plataforma de reparto o de transporte. No hace falta registro.

1. Lee los cinco principios y cuál es la puntuación de la plataforma en cada uno.
2. Lee el resumen de qué puntos obtuvo y por qué, y qué evidencia se cita.
3. Compara con las cuentas de Wilson: ¿qué principios toca el pago por hora y cuáles la nota o la desactivación?

**Qué observar:** los principios de pago y de gestión son los que más cuestan: pagar al menos el salario mínimo local después de los costos del trabajador, y explicar y permitir apelar las decisiones. El sitio cubre muchos países y cambia con el tiempo, así que el resultado varía.

## Gestión por algoritmo: asignar, calificar y desactivar

Un jefe humano asigna tareas, supervisa, evalúa y despide. En una plataforma esas funciones las hace el software, y la expresión que se usa es **gestión por algoritmo** (*algorithmic management*): sistemas que asignan trabajo, miden el desempeño y deciden sobre las personas con poca intervención humana. Rosenblat y Stark, en un estudio de 2016 con conductores de Uber, describieron la **asimetría de información** (*information asymmetry*): la plataforma sabe todo de cada trabajador y el trabajador casi nada de las reglas que lo gobiernan.

La gestión por algoritmo tiene cuatro pasos que se alimentan. **Asignar**: elegir quién recibe cada pedido. **Medir**: registrar tiempos, aceptación, cancelaciones, quejas y, en la app de repartidores, la ubicación cada 5 s. **Calificar**: resumir todo en una puntuación. **Desactivar**: suspender o cerrar la cuenta bajo un umbral. Y se refuerzan: quien puntúa mejor recibe más pedidos, y con más pedidos tiene más ocasiones de mejorar su puntuación.

*Diagrama: **Asignar, medir, calificar, desactivar.** Cuatro pasos en fila y una flecha de retorno: la calificación decide la próxima asignación y la ventaja se acumula. Debajo de cada paso, su pregunta de justicia: con qué criterio se reparte, qué se mide que el repartidor no controla, si puede ver y entender su puntuación (y si un día de enfermedad cuenta como falta) y si una persona revisa antes de cerrar una cuenta. Al pie, el criterio: las reglas son condiciones de trabajo.* ([ver el diagrama](https://aaramirez.github.io/etica-de-la-computacion/08-trabajo-y-automatizacion.html#08-diagrama-3))

Hay tres reglas de asignación comunes, y cada una reparte distinto. **Al más cercano**: minimiza el tiempo de entrega y los kilómetros en vacío de la flota, pero favorece a quienes están en el centro. **Al de mejor calificación**: premia a quien cumple, pero amplifica pequeñas diferencias de nota (que pueden venir de la zona, no del esfuerzo). **Por turnos**: reparte parejo, a costa de eficiencia. Ninguna es neutral, y elegir es una decisión de valores: ¿se busca la entrega más rápida, la mayor producción de la flota o un ingreso más parejo?

El laboratorio pone a Wilson en una flota simulada de 12 repartidores con 31,2 pedidos por hora que repartir. Con las cifras del curso y la asignación al más cercano, Wilson gana 8,84 USD por hora, la mediana de la flota, y el mejor gana 3,1 veces lo del peor (de 4,32 a 13,57 USD por hora). Si el sistema asigna por calificación, Wilson baja a 7,60 USD por hora y la brecha entre el mejor y el peor es de 17 veces (de 1,28 a 22,00): una diferencia de décimas en la nota se vuelve una diferencia enorme de ingreso. Con turnos, todos ganan entre 8,63 y 9,05. Y si se desactiva a quien tenga menos de 4,80, cinco de los doce quedan fuera de la plataforma, y los siete que se quedan ganan más porque el trabajo se reparte entre menos personas (el modelo supone una demanda fija).

> **Laboratorio interactivo: El tablero del repartidor: cambia las reglas de asignación y de tarifa de la app y mira el ingreso por hora y la carga de cada repartidor**
>
> Mueve el pago base y el pago por km, cambia la regla de asignación (al más cercano, por calificación o por turnos), la garantía por pedido (ninguna, que cuente la propina o que no la cuente), el umbral de desactivación y la revisión humana. Mira el ingreso neto por hora y los kilómetros por hora de cada uno de los 12 repartidores, qué pasa con Wilson (el sexto) y una semana simulada suya con una semilla.
>
> El tablero de Wilson Arteaga y sus 11 compañeros de zona. Cada hora llegan 31,2 pedidos a repartir entre quienes estén activos (2,6 por persona en promedio). Cambia las reglas de la app y mira el ingreso por hora de cada uno. Cifras del curso: 3,2 km por pedido, 1,8 km en vacío en promedio, moto a 0,10 USD por km, propina media de 1,10 USD entre el 60 % de los pedidos que la llevan (0,66 USD por pedido). Opción (d) del capítulo 2: sube el pago base a 2,40. Los repartidores R1 a R12 son una flota simulada; Wilson es el R6.
>
> El «neto» descuenta solo el costo por km de la moto; no incluye impuestos, seguros, mantenimiento mayor, ni las horas conectado sin pedido. La semana simulada usa una semilla y muestra que el promedio esconde mucha variación.
>
> Se usa en la página: https://aaramirez.github.io/etica-de-la-computacion/08-trabajo-y-automatizacion.html#08-lab-1

Un laboratorio de decisión no tiene una única respuesta correcta; sí tiene respuestas con razones. Los cinco marcos del [capítulo 2](https://aaramirez.github.io/etica-de-la-computacion/02-marcos-eticos.html) leen el tablero de maneras distintas. Las **consecuencias** suman: ¿qué regla da el mayor ingreso total, y a costa de cuánta desigualdad? Los **deberes** preguntan si a Wilson se le trata como un fin y no solo como un recurso, es decir si se le informa y se le puede escuchar. La **virtud** mira la justicia y la honestidad de quien diseña el sistema. El **contrato** invita al velo: si no supieras cuál de los 12 repartidores del laboratorio serás, ¿qué regla de asignación elegirías? El **cuidado** mira a la persona vulnerable: el repartidor que enferma, el que vive lejos del centro.

> **En la práctica.** **El cambio de asignación.** Rubén Mejía, que empezó repartiendo él mismo en bicicleta, propuso asignar por calificación para premiar a los mejores. El equipo de datos simuló la regla con la flota de una ciudad y mostró que la diferencia de ingreso entre el mejor y el peor repartidor pasaba de 3 a 17 veces. Una desarrolladora preguntó de dónde venía la nota de quienes estaban en la cola. Venía en buena parte de la zona: los de barrios lejanos reciben peores notas porque sus entregas tardan más. Rubén propuso corregir la nota por distancia y publicar la regla en la app. Adriana Castillo, la directora de tecnología, agregó un panel donde cada repartidor ve su puntuación y cómo se calculó. Acordaron probarlo con un grupo de repartidores antes de lanzarlo.

> **Un caso real.** En diciembre de 2020 un tribunal de Bolonia decidió, a pedido de sindicatos, que el sistema de una plataforma de reparto (llamado «Frank») discriminaba indirectamente, porque penalizaba por igual a quien cancelaba una franja horaria por un capricho y a quien lo hacía por enfermedad o por ejercer su derecho de huelga, que están protegidos; la empresa dijo que era un modelo de reserva de turnos que ya no usaba en Italia. En julio de 2021 la autoridad italiana de protección de datos multó con 2,6 millones de euros a Foodinho, filial de Glovo, y le ordenó cambiar el modo en que gestionaba a los repartidores: encontró que el sistema de puntuación podía discriminar y que no había forma real de impugnar sus decisiones. Se apoyó en el artículo 22 del Reglamento General de Protección de Datos (RGPD), que protege contra las decisiones basadas únicamente en tratamiento automatizado que produzcan efectos significativos, y exige intervención humana, expresar el punto de vista y poder impugnar.

## Vigilancia laboral y teletrabajo

La gestión por algoritmo se alimenta de medición. La app de repartidores envía la ubicación cada 5 s mientras la persona está conectada, y de ahí salen los tiempos, las rutas y las notas. El mismo principio se ha extendido a las oficinas: los programas de monitoreo de empleados, a veces llamados *bossware*, registran tiempo en aplicaciones, pulsaciones de teclado, movimientos del ratón y capturas de pantalla, y los usan para calcular una «puntuación de productividad». La pandemia aceleró su adopción con el teletrabajo. Los almacenes y los vehículos añaden cámaras y sensores.

La pregunta ética no es si medir es malo, sino cuándo es proporcionado. Hay una medición que ayuda (saber dónde está un repartidor para asignarle un pedido) y otra que controla sin una razón laboral. Cuatro criterios ayudan a distinguirlas. La **finalidad**: ¿para qué se mide, y se usa solo para eso? La **proporcionalidad**: ¿hay una forma menos invasiva de lograr lo mismo? La **transparencia**: ¿la persona sabe qué se mide y cómo se usa? Y la **validez**: ¿lo medido refleja de verdad el trabajo? Esta última falla con frecuencia. Medir pulsaciones o tiempo en pantalla mide **actividad** y no **resultado**, y cuando se mide una cosa para juzgar otra, la gente se adapta a la medida (la ley de Goodhart: cuando una medida se convierte en objetivo, deja de ser una buena medida). Existen incluso programas para simular actividad y engañar al monitoreo, señal de que el sistema premia aparentar.

Varias reglas empiezan a poner límites, que se citan como ejemplos. En el estado de Nueva York, desde 2022 los empleadores deben avisar por escrito a sus empleados si monitorean sus comunicaciones o su uso de sistemas. En la Unión Europea, el RGPD exige base legal, proporcionalidad e información sobre el tratamiento de datos de las personas empleadas. Y sobre el **derecho a la desconexión** (*right to disconnect*), Francia obliga desde 2017 a las empresas de cierto tamaño a negociar con sus trabajadores cómo se limita el uso de los medios digitales fuera del horario de trabajo, y otros países han seguido caminos parecidos.

Para quien escribe el software de una empresa, el principio práctico es el de la mínima medida necesaria: recoger lo que hace falta para el propósito declarado, mostrarle a la persona lo que se registra de ella y no reutilizar los datos para otros fines. La privacidad de los datos de ubicación se retoma en el [capítulo 6](https://aaramirez.github.io/etica-de-la-computacion/06-privacidad-y-vigilancia.html) y vuelve en el [caso integrador](https://aaramirez.github.io/etica-de-la-computacion/12-caso-integrador.html).

## El trabajo invisible detrás del software: etiquetado, moderación y soporte

Un sistema que parece automático suele depender de mucha gente. La investigadora Mary L. Gray y el informático Siddharth Suri llamaron **trabajo fantasma** (*ghost work*) al trabajo humano que mantiene funcionando servicios que parecen puro software: personas que etiquetan imágenes y textos para entrenar modelos, que revisan contenido que el filtro no resolvió, que transcriben audio, que atienden el chat cuando el bot no puede. Muchas lo hacen por tarea, por contrato con un proveedor y en otro país.

*Diagrama: **Lo que el usuario ve y lo que lo sostiene.** Arriba, lo que se ve: una respuesta inmediata, un feed sin contenido violento, un chat que resuelve. Debajo, tres columnas con las personas que lo hacen posible: etiquetar datos, moderar contenido y dar soporte. Al pie, preguntas de diseño y de compra: quién hace este trabajo, dónde, por cuánto, con qué apoyo, y si se cuenta como parte del costo del producto. Dos casos públicos: el reporte de TIME de 2023 y el acuerdo de Facebook de 2020.* ([ver el diagrama](https://aaramirez.github.io/etica-de-la-computacion/08-trabajo-y-automatizacion.html#08-diagrama-5))

Dos casos documentados muestran el costo. En 2020 Facebook acordó pagar 52 millones de dólares a moderadores de contenido de Estados Unidos, que habían demandado por el trastorno de estrés postraumático (*PTSD*, por sus siglas en inglés) que desarrollaron al revisar a diario imágenes violentas y abusivas; el acuerdo incluyó medidas de apoyo psicológico en el trabajo. En enero de 2023 la revista TIME publicó una investigación sobre trabajadores en Kenia contratados por un proveedor para etiquetar textos tóxicos que servirían para entrenar un sistema de filtrado de un laboratorio de inteligencia artificial: según el reporte, cobraban entre 1,32 y 2 USD por hora netos, y algunos describieron el efecto de leer descripciones de abuso. El proveedor y la empresa cliente dieron versiones distintas de las condiciones y de la ayuda ofrecida. Lo que dejan claro los dos casos es que la calidad de un sistema de moderación o de aprendizaje depende de condiciones humanas que casi nadie ve.

También hay respuestas desde los propios trabajadores. Turkopticon, creado por Lilly Irani y Six Silberman en 2013, es una extensión para el navegador con la que quienes trabajan en la plataforma de microtareas Amazon Mechanical Turk califican a quienes publican las tareas: la reputación, que normalmente corre en una sola dirección, va también hacia arriba.

En Reparto Ejemplo hay trabajo invisible: la revisión de reseñas, el soporte telefónico y el etiquetado de direcciones mal escritas, buena parte tercerizados. La pregunta de diseño y de compras es la del diagrama: qué condiciones exige la empresa al proveedor, y qué hace con la persona que revisa lo peor. En el curso de [IA responsable](https://aaramirez.github.io/ia-responsable/07-gobierno.html) se desarrolla cómo se gobierna lo que se hace con esos datos y con esos modelos.

## Respuestas: regulación, sindicatos digitales y diseño con los trabajadores

Hay tres palancas, y se refuerzan.

*Diagrama: **Tres palancas que se refuerzan.** Regulación (la Directiva (UE) 2024/2831, la Ley Rider de España, la Ley 21.431 de Chile), organización (sindicatos y asociaciones de repartidores y conductores) y diseño con los trabajadores (reglas legibles, explicaciones, apelación humana y consulta previa). Abajo, lo que debe poder hacer un repartidor: entender la asignación y el pago, ver su puntuación y sus datos, pedir que una persona revise una desactivación y organizarse sin represalias.* ([ver el diagrama](https://aaramirez.github.io/etica-de-la-computacion/08-trabajo-y-automatizacion.html#08-diagrama-6))

La **regulación** fija un piso. Además de los ejemplos de arriba, hay normas de pago mínimo: la ciudad de Nueva York fijó en diciembre de 2023 un mínimo de 17,96 USD por hora de conexión, antes de propinas, para los repartidores de apps de comida, con aumentos posteriores. La respuesta de las plataformas ha sido objeto de debate: algunas cambiaron cómo muestran la propina o limitaron las conexiones, lo que muestra que una regla de pago interactúa con el diseño de la app, y que quien regula y quien diseña deben mirar lo mismo.

La **organización** es la segunda. Sindicatos y asociaciones de repartidores y conductores existen en muchos países y han llevado a los tribunales los casos de arriba, como los de Bolonia o el Reino Unido. Piden cosas concretas: transparencia sobre las reglas, acceso a sus propios datos, canales de queja y negociación de tarifas. Las plataformas se resisten a veces con el argumento de que los trabajadores independientes no pueden negociar colectivamente, un asunto de derecho de la competencia que varios países revisan.

La tercera palanca es el **diseño con los trabajadores**, y es la que más controla quien construye el software. El **diseño participativo** (*participatory design*) nació en los países nórdicos en los años setenta y ochenta: el proyecto UTOPIA (1981-1985) reunió a investigadores con el sindicato nórdico de trabajadores gráficos para diseñar herramientas de trabajo que mejoraran el oficio en lugar de vaciarlo. La idea es sencilla: quienes serán gobernados por un sistema participan en diseñarlo. Para una plataforma de reparto, se traduce en prácticas concretas: publicar en lenguaje llano cómo se asignan los pedidos y cómo se calcula el pago, mostrar en la app el desglose de lo que se ganó, dar una vía de apelación con una persona real y plazos, consultar a los repartidores antes de cambiar una regla y permitir que un tercero audite el sistema.

Todas las palancas pueden fallar. La regulación se aplica con retraso, la organización es difícil entre personas que no se ven nunca, y el diseño participativo puede ser teatro si la consulta no cambia nada. Lo que las une es una idea: cuando un algoritmo administra personas, sus reglas son condiciones de trabajo y deben poder explicarse y discutirse. El capítulo 12 vuelve sobre esto cuando evalúa el rastreo continuo de repartidores.

## La idea clave

La automatización ha cambiado el trabajo muchas veces, y la pregunta útil no es cuántos empleos desaparecen sino qué tareas cambian, quién gana con el cambio y quién paga la transición. En las plataformas la novedad es que un algoritmo cumple las funciones de un jefe (asignar, medir, calificar y desactivar) sin las garantías que tiene un empleado, y que las reglas de esa gestión (a quién se asigna, con qué nota, bajo qué umbral) reparten ingreso y oportunidades. Wilson gana 8,84 USD por hora netos con la regla de hoy, y una decisión de diseño puede moverlos a 7,60, a 10,40 o a cero. Cuando un algoritmo administra personas, sus reglas son condiciones de trabajo y deben poder explicarse y discutirse.

## Pruébate

### Pruébate

- **¿Por qué se dice que los luditas protestaban contra algo más que las máquinas?**
  Respuesta: Eran trabajadores calificados que protestaban por salarios, por talleres que se saltaban las reglas del oficio y por productos de baja calidad; las máquinas eran el instrumento. El conflicto era sobre quién gana con la máquina y quién paga la transición.
- **¿Qué diferencia hay entre «un empleo se automatiza» y «una tarea se automatiza»?**
  Respuesta: Un empleo es un conjunto de tareas: unas rutinarias, fáciles de describir con reglas, que se automatizan, y otras no rutinarias que no. Por eso cambia el contenido del puesto más a menudo de lo que desaparece.
- **¿Por qué las cifras de 47 % (Frey y Osborne) y 9 % (OCDE) no se contradicen?**
  Respuesta: Miden cosas distintas: la primera, ocupaciones enteras con alto riesgo; la segunda, tareas dentro de cada ocupación. Además miden exposición técnica, no una predicción.
- **Con 2,6 pedidos por hora, 3,24 USD de pago, 0,66 de propina media y 0,50 de moto por pedido, ¿cuánto gana Wilson por hora, neto?**
  Respuesta: $2{,}6 \times (3{,}24 + 0{,}66 - 0{,}50) = 8{,}84$ USD por hora.
- **¿Por qué asignar por calificación puede aumentar la desigualdad sin que nadie lo pretenda?**
  Respuesta: Porque quien puntúa mejor recibe más pedidos y tiene más ocasiones de mantener la nota: diferencias de décimas se convierten en diferencias grandes de ingreso, y la nota puede reflejar la zona más que el esfuerzo.
- **¿Qué dice el artículo 22 del RGPD que sirva para una desactivación automática?**
  Respuesta: Que una persona no debe quedar sujeta a una decisión basada solo en tratamiento automatizado con efectos significativos, y que debe tener intervención humana, poder dar su punto de vista e impugnarla.
- **¿Qué diferencia hay entre medir actividad y medir resultado en el trabajo, y por qué importa?**
  Respuesta: La actividad (teclas, tiempo en pantalla) es fácil de medir y puede no reflejar el trabajo; el resultado es lo que importa. Cuando se mide una cosa para juzgar otra, la gente se adapta a la medida.
- **¿Por qué la calidad de un sistema de moderación depende de las condiciones de quienes lo alimentan?**
  Respuesta: Porque las personas que etiquetan y moderan sostienen el sistema; si trabajan con salarios bajos, metas estrictas y sin apoyo, el daño personal es real y la calidad del trabajo puede resentirse.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué ejemplos hay de medidas de trabajo que perdieron su valor al convertirse en meta?
   Pista: busca «Goodhart's law metrics targets».
2. ¿Qué criterios han usado los tribunales para decidir si alguien es empleado o contratista independiente (control, integración, dependencia económica)?
   Pista: busca «ABC test California» y «test of control employment status».
3. ¿Cuáles son los principios de trabajo justo de Fairwork y cómo se puntúa a una plataforma?
   Pista: busca «Fairwork five principles scoring methodology».
4. ¿Qué son las cooperativas de plataforma (*platform cooperativism*) y qué problemas han tenido para competir con las grandes?
   Pista: busca «platform cooperativism Scholz Schneider».
5. ¿Qué es un contrato de «cero horas» y en qué se parece y se diferencia del trabajo por plataforma?
   Pista: busca «zero-hours contract platform work».

## Para saber más

### Para saber más

- [Autor, «Why Are There Still So Many Jobs?» (2015)](https://www.aeaweb.org/articles?id=10.1257/jep.29.3.3) · historia de la automatización y el empleo, con el ejemplo de los cajeros, en inglés
- [Frey y Osborne, «The Future of Employment»](https://www.oxfordmartin.ox.ac.uk/publications/the-future-of-employment/) · la estimación del 47 %, en inglés
- [Acemoglu y Restrepo, «Robots and Jobs»](https://www.nber.org/papers/w23285) · efectos de los robots en el empleo y los salarios, en inglés
- [Keynes, «Economic Possibilities for our Grandchildren» (1930)](http://www.econ.yale.edu/smith/econ116a/keynes1.pdf) · el origen de la expresión «desempleo tecnológico», en inglés
- [Directiva (UE) 2024/2831 sobre el trabajo en plataformas (OSHA)](https://osha.europa.eu/en/legislation/directive/directive-20242831eu-platform-work) · presunción laboral y gestión algorítmica
- [Tribunal Supremo del Reino Unido, Uber contra Aslam](https://www.supremecourt.uk/cases/uksc-2019-0029) · la sentencia de 2021, en inglés
- [Garante italiano: sanción a Foodinho (EDPB)](https://edpb.europa.eu/news/national-news/2021/riders-italian-sa-says-no-algorithms-causing-discrimination-platform-glovo_et) · la multa de 2021 por la gestión algorítmica de repartidores, en inglés
- [TIME, «OpenAI Used Kenyan Workers on Less Than $2 Per Hour»](https://time.com/6247678/openai-chatgpt-kenya-workers/) · el reporte sobre el etiquetado de datos, en inglés
- [Turkopticon](https://turkopticon.net/) · calificaciones de empleadores hechas por trabajadores, en inglés
