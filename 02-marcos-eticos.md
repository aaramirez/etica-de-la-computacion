---
titulo: "Marcos éticos aplicados"
curso: "Ética y sociedad de la computación"
posicion: "Capítulo 02 de 12"
url: https://aaramirez.github.io/etica-de-la-computacion/02-marcos-eticos.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Marcos éticos aplicados

*En 2024 Reparto Ejemplo estudió una «garantía de 5,00 USD por pedido» para sus repartidores, con un detalle de diseño que parecía menor: la propina del cliente cuenta para llegar a los 5,00. Si base y propina suman menos, la empresa completa; si suman más, no pone nada. ¿Es una buena idea? Depende de a quién preguntes y, sobre todo, de qué pregunta hagas. Este capítulo presenta cinco lentes que la filosofía lleva siglos puliendo (consecuencias, deberes, virtud, contrato y cuidado), muestra que cada una ve cosas distintas del mismo dilema y deja un método de seis pasos que usarán todos los capítulos siguientes.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/etica-de-la-computacion/02-marcos-eticos.html.

El material de Computación está en proceso de curado: puede tener errores.

## Ética, ley y costumbre: tres cosas distintas

Imagina un semáforo que nadie vigila a las tres de la madrugada, en un cruce vacío. Que esperes o no la luz verde depende de tres cosas distintas: lo que la ley exige (parar en rojo), lo que se acostumbra en tu ciudad (donde todos pasan, tú también pasas) y lo que tú piensas que es correcto (esperar, porque un cruce vacío no es una garantía). Las tres pueden coincidir, y a menudo no coinciden.

> **Imagínalo así.** La **ley** (*law*) es el reglamento del juego: dice qué se sanciona. La **costumbre** (*custom*) es lo que los jugadores suelen hacer. La **ética** (*ethics*) es la discusión sobre cómo se debería jugar, incluso si el reglamento no lo pide y aunque nadie lo haga. Los tres tienen árbitro distinto: la ley, un juez; la costumbre, la presión del grupo; la ética, el razonamiento y la conciencia, y por eso exige dar razones.

Una pequeña aclaración de palabras. En el uso diario, *ética* y *moral* son casi sinónimos. En filosofía, la **ética** suele ser la reflexión ordenada sobre lo que es correcto, y la **moral**, los valores concretos de una persona o una comunidad. Este curso usa «ética» para el razonamiento y deja «moral» para las convicciones que cada persona trae.

*Diagrama: **Ética, ley y costumbre se cruzan, pero no coinciden.** Tres círculos con zonas compartidas, y a la derecha cuatro ejemplos: una ética sin ley (avisar de una falla que nadie exige reportar), una ley sin ética (un flujo de cancelación legal pero hecho para que te rindas), una costumbre sin ética («siempre se lanzó con fallas conocidas») y un caso donde ética y ley coinciden (no cobrar dos veces). La conclusión del dibujo: que algo sea legal o habitual no responde si es correcto.* ([ver el diagrama](https://aaramirez.github.io/etica-de-la-computacion/02-marcos-eticos.html#02-diagrama-1))

Para el software, esto importa más que en muchas profesiones, porque la ley va detrás de la tecnología. Cuando James Moor habló de «vacíos de política» (lo vimos en el [capítulo 1](https://aaramirez.github.io/etica-de-la-computacion/01-por-que-etica.html)) se refería a eso: hay cosas que hoy se pueden hacer y que ninguna regla ha previsto. Quien se apoya solo en la ley queda sin guía justo donde más la necesita. La historia también muestra que la ley puede ser injusta: lo que fue legal durante siglos (la esclavitud, el trabajo infantil en fábricas) no lo hacía correcto. Y la ética puede equivocarse: un razonamiento brillante puede justificar una barbaridad si nadie lo cuestiona. Por eso la ética no se hace en solitario: se hace dando razones que otros puedan examinar.

Estas razones se ordenan en **marcos éticos** (*ethical frameworks*): maneras sistemáticas de preguntar «¿qué debo hacer?». Este curso usa cinco, que nombraremos siempre igual: **consecuencias**, **deberes**, **virtud**, **contrato** y **cuidado**. No son cinco «respuestas» entre las cuales hay que elegir una, sino cinco preguntas que conviene hacerse a la vez. Y para que las veas trabajar, los aplicamos a un mismo dilema.

**El dilema de las propinas.** Los datos que usarás en todo el capítulo son estos. En Reparto Ejemplo, el pedido medio es de 14,50 USD de comida y 3,2 km. A **Wilson Arteaga**, repartidor en moto de San Rafael, la empresa le paga 1,80 USD base más 0,45 USD por kilómetro: **3,24 USD** en el pedido medio. La propina va completa al repartidor y la deja el 60 % de los clientes (1,10 USD de media entre quienes la dejan; unos 0,66 USD por pedido, contando a quienes no dejan nada). Wilson hace 2,6 pedidos por hora y su moto le cuesta 0,10 USD por kilómetro, contando los 1,8 km que recorre en vacío por pedido.

El equipo de la empresa estudia cuatro opciones:

- **(a)** una garantía de 5,00 USD por pedido **en la que la propina cuenta**: si base más propina no llegan a 5,00, la empresa completa la diferencia; si llegan, no pone nada.
- **(b)** una garantía de 5,00 USD **sin contar la propina**: la propina va encima.
- **(c)** nada nuevo: sin garantía y con la propina encima, como hoy.
- **(d)** subir la base a 2,40 USD y mostrar al cliente cuánto recibe el repartidor.

> **Un caso real.** **Una app estadounidense, 2019.** En 2019 DoorDash, una de las mayores apps de reparto de Estados Unidos, tenía un modelo de pago a repartidores muy parecido a la opción (a): garantizaba un mínimo por pedido y las propinas de los clientes contaban para alcanzarlo, así que la propina podía reducir lo que ponía la empresa. Tras críticas públicas de repartidores y de la prensa, el director ejecutivo de la empresa, Tony Xu, anunció en Twitter la noche del 23 de julio de 2019 (hora de EE. UU.) que cambiaría el modelo: las propinas se sumarían al pago base, sin sustituirlo. La empresa dijo que lo hacía porque el modelo anterior no había «encontrado el equilibrio correcto». Reparto Ejemplo es ficticia y esto es un hecho real: sirve para ver que el dilema que sigue no es un ejemplo de laboratorio. La fuente está en «Para saber más».

## Consecuencialismo y utilitarismo: el mayor bien para el mayor número

La primera lente es la más intuitiva. Antes de decidir, mira qué pasará: ¿qué resultado produce cada opción, para quiénes y cuánto? Una decisión es buena si deja el mundo mejor que las alternativas.

El **consecuencialismo** (*consequentialism*) juzga los actos por sus resultados. Su versión más conocida es el **utilitarismo** (*utilitarianism*), de Jeremy Bentham (1789) y John Stuart Mill (1861): hay que elegir lo que produzca la mayor felicidad o bienestar total, contando a todos por igual. La **utilidad** (*utility*) es una medida de ese bienestar. Bentham propuso, en broma y en serio, un «cálculo felicífico»: sumar placeres y penas de todos los afectados.

En software, el pensamiento utilitarista está en todas partes, aunque no se nombre: un análisis de costo-beneficio, una **prueba A/B** (*A/B test*: mostrar dos versiones de una pantalla a grupos distintos de usuarios y medir cuál funciona mejor) que elige la variante que más convierte, un gestor de producto que dice «esto beneficia a 99 % de los usuarios». Tiene virtudes claras: obliga a mirar a todos los afectados, a poner números y a comparar alternativas.

Aplicado al dilema, el cálculo se puede hacer con un script. Con la distribución de propinas del ejemplo (40 % sin propina; el resto entre 0,50 y 3,00 USD), los resultados para un pedido medio son estos:

*Diagrama: **Las cuatro opciones del dilema de las propinas, con cifras por pedido medio.** Tres bloques de barras: el ingreso neto del repartidor por hora (la opción a, 11,83 USD; la b, 13,42; la c, que es hoy, 8,84; la d, 10,40), el costo extra de la empresa por pedido (1,15; 1,76; 0; 0,60) y cuánta de la propina del cliente llega al repartidor (en la opción a, solo 0,05 de 0,66; en las demás, toda). Son cifras de ejemplo del curso.* ([ver el diagrama](https://aaramirez.github.io/etica-de-la-computacion/02-marcos-eticos.html#02-diagrama-2))

Fíjate en lo que revela la última columna. En la opción (a) el repartidor gana más por hora que hoy, pero casi nada de lo que el cliente da de propina llega a su bolsillo: el 92 % de los 0,66 USD de propina media se queda en la empresa como ahorro. La propina deja de ser un extra para el repartidor y se vuelve una forma de pagar menos. Para el consecuencialista esto es un dato, no una condena: la pregunta es el balance total. Pero el balance depende de supuestos: ¿vale lo mismo un dólar para Wilson, que gana unos 8,84 USD por hora netos, que para la empresa? Los utilitaristas suelen responder que no, porque el mismo dinero aporta más bienestar a quien tiene menos (el principio de la **utilidad marginal decreciente**, *diminishing marginal utility*: cada dólar adicional aporta menos bienestar que el anterior). Y hay efectos que el cálculo debe incluir aunque sean difíciles de medir: si el costo se traslada al cliente y este pide menos, también cae la paga de los repartidores.

Las críticas al utilitarismo son conocidas. **Medir** es difícil: ¿cuántos «bienestares» vale el tiempo libre de un repartidor? **Repartir** también: un buen promedio puede esconder que una minoría pierda mucho. Y hay cosas que casi todos sentimos incorrectas aunque sumen bien: un programa que engañe a unos pocos usuarios para beneficiar a muchos. De ahí la segunda lente.

### Práctica (en la terminal): Calcula las cuatro opciones con tus propios supuestos

Con Python 3 (sin instalar nada) vas a reproducir las cifras de la figura y a cambiarlas. Guarda el programa como `propinas.py`. Es un modelo: la distribución de propinas es un supuesto del curso, no un dato real de ninguna empresa.

```
base = 1.80 + 0.45 * 3.2
props = [(0.0, .40), (0.5, .21), (1.0, .21), (1.5, .09), (2.0, .06), (3.0, .03)]
reglas = {
    "a": lambda t: max(5.0, base + t),
    "b": lambda t: 5.0 + t,
    "c": lambda t: base + t,
    "d": lambda t: 2.40 + 0.45 * 3.2 + t,
}
for k, pago in reglas.items():
    esperado = sum(p * pago(t) for t, p in props)
    empresa = sum(p * (pago(t) - t) for t, p in props) - base
    hora = 2.6 * (esperado - 0.50)
    print(k, f"repartidor {esperado:.2f} por pedido, {hora:.2f} USD/h netos, costo extra de la empresa {empresa:.2f}")
```

```
# Windows (PowerShell)
python propinas.py

# macOS y Linux
python3 propinas.py
```

1. Comprueba que salen 11,83, 13,42, 8,84 y 10,40 USD por hora.
2. Cambia las probabilidades para que el 80 % de los clientes deje propina (por ejemplo `(0.0, .20)` y reparte el resto). ¿Cuál opción cambia más?
3. Agrega la opción `"e"`: garantía de 4,00 USD que cuenta la propina.

**Qué observar:** el costo de la empresa en la opción (a) baja cuanto más propina dejan los clientes: cuanto más generosos son, menos paga la empresa. Esa relación es el centro del dilema ético, y lo ves en una sola línea de código.

## Deontología: deberes, derechos y la regla de Kant

La segunda lente pregunta por lo que se debe, no por lo que resulta. Hay cosas que están mal aunque dejen buenos resultados, y cosas que se deben hacer aunque cuesten.

La **deontología** (*deontology*, del griego *deon*, «deber») juzga los actos por su conformidad con deberes y derechos, con independencia de sus consecuencias. Su autor más influyente es Immanuel Kant, quien en 1785 propuso un criterio llamado **imperativo categórico** (*categorical imperative*) con varias formulaciones. Dos sirven para el trabajo del software:

- **La ley universal.** Actúa solo según una regla que podrías querer que todos siguieran. Si todos los equipos ocultaran fallas conocidas para cumplir un plazo, nadie confiaría en el software: la regla se destruye a sí misma.
- **La humanidad como fin.** Trata a las personas siempre como fines y nunca solo como medios. Usar a alguien *solo* para tu propósito, sin considerar sus propios fines, es el error.

En el dilema, la opción (a) tiene un problema para Kant: el cliente que deja una propina cree que le está dando algo adicional al repartidor, y en realidad su gesto reduce lo que paga la empresa. Su buena voluntad se usa como medio para algo que no sabe ni consentiría. La opción (d), que muestra al cliente cuánto recibe el repartidor, respeta su capacidad de decidir con información. Más allá de Kant, la deontología incluye los **derechos** (*rights*): los repartidores tienen derecho a una paga pactada con claridad, los clientes a no ser engañados, y la empresa a cobrar un precio honesto. W. D. Ross propuso en *The Right and the Good* (1930) una lista de deberes «a primera vista» (*prima facie*), como cumplir promesas, no dañar, ser justo y ser agradecido, que pueden chocar entre sí, y en ese caso hay que ponderarlos.

Los defectos de la deontología son el reverso de los del utilitarismo. Una regla rígida («nunca mientas») puede producir resultados terribles en casos extremos. Y cuando dos deberes chocan, la teoría no siempre dice cuál gana. Aun así, es la lente que más usan los códigos profesionales: «no revelarás información confidencial», «no engañarás» son deberes, y el código de la ACM (*Association for Computing Machinery*, asociación de computación), que verás a fondo en el [capítulo 3](https://aaramirez.github.io/etica-de-la-computacion/03-etica-profesional.html), está escrito en ese lenguaje.

### Práctica (en el navegador): Lee dos principios del código de la ACM y aplícalos al dilema

Abre en el navegador `https://ethics.acm.org/code-of-ethics/`. Es una página pública, de solo lectura y sin registro. Lee los principios 1.2 («Avoid harm», evitar el daño) y 1.3 («Be honest and trustworthy», ser honesto y digno de confianza).

1. Escribe con tus palabras, en una línea, qué pide cada uno.
2. Aplica el 1.3 a la opción (a): ¿qué tendría que decir la app al cliente para que su propina no lo engañe?
3. Aplica el 1.2 a la opción (c): ¿a quién podría dañar no hacer nada?

**Qué observar:** los principios están escritos como deberes generales, y hay que traducirlos a decisiones concretas. Fíjate en que el mismo principio puede apoyar opciones distintas según cómo lo leas: el código no decide por ti, te obliga a justificarte.

## Ética de la virtud: qué haría un buen profesional

La tercera lente cambia la pregunta. En vez de «¿qué acto es correcto?» pregunta «¿qué clase de persona quiero ser y qué haría una persona así?».

La **ética de la virtud** (*virtue ethics*) viene de Aristóteles y su *Ética a Nicómaco*. Una **virtud** (*virtue*) es un rasgo de carácter que se cultiva con la práctica: la valentía, la honestidad, la justicia, la prudencia, la generosidad. Aristóteles las describía como un **término medio** (*golden mean*) entre dos excesos: la valentía está entre la cobardía y la temeridad. No se aprenden con una regla sino con la costumbre, como se aprende un oficio: observando a quienes lo hacen bien y repitiendo hasta que sale natural. De ahí la idea del **profesional virtuoso**: alguien que ha formado el juicio para saber qué pide cada situación.

Shannon Vallor propuso en 2016, en *Technology and the Virtues*, doce «virtudes tecnomorales» (*technomoral virtues*) para una época de cambio rápido: honestidad, autocontrol, humildad, justicia, valentía, empatía, cuidado, civismo, flexibilidad, perspectiva, magnanimidad y sabiduría tecnomoral. La lista no es oficial, pero sirve para algo concreto: sustituye la pregunta «¿es legal?» por «¿qué haría una persona honesta, justa y valiente en este puesto?».

Aplicada al dilema, la lente de la virtud mira a quien decide. **Rubén Mejía**, el director de operaciones de Reparto Ejemplo, empezó repartiendo en bicicleta: ¿qué diría si tuviera que explicarle la opción (a) a Wilson de frente? Un buen test de virtud es la **prueba del espejo y del titular**: ¿podrías explicar esta decisión, sin adornos, a las personas afectadas y verla publicada? Si la opción solo funciona mientras los clientes no sepan cómo cuenta su propina, la honestidad tiene un problema. Y si la opción (b) es tan generosa que la empresa quiebra y los repartidores pierden el trabajo, la prudencia también lo tiene: la virtud no es dar todo, es el término medio.

La ética de la virtud tiene sus límites: es vaga («sé justo» no dice cuánto pagar), depende de la cultura que defina qué es virtud, y no dice qué hacer cuando dos virtudes chocan. Pero captura algo que las otras lentes olvidan: las decisiones difíciles las toman personas con carácter, no fórmulas. Y las empresas también tienen carácter: se forma con las cosas pequeñas que premian y toleran.

## Contractualismo y el velo de la ignorancia de Rawls

La cuarta lente es la de un acuerdo. Una regla es justa si todas las personas afectadas podrían aceptarla, aunque no la hayan elegido ellas.

El **contractualismo** (*contractualism*) fundamenta la ética y la política en un acuerdo, real o imaginado, entre personas libres e iguales. Tiene antecedentes en Hobbes, Locke y Rousseau, y una versión moderna de T. M. Scanlon (1998): un acto es incorrecto si lo prohíbe una regla que nadie podría rechazar razonablemente. La versión más usada en el curso es la de John Rawls en *Una teoría de la justicia* (1971), con un experimento mental sencillo. Imagina que un grupo diseña las reglas de una sociedad **sin saber qué lugar ocupará** en ella: no sabe si será rico o pobre, sano o enfermo, joven o viejo. Rawls llama a esa situación **posición original** (*original position*) y a su condición de ignorancia, **velo de la ignorancia** (*veil of ignorance*). Quien no sabe dónde terminará tiende a elegir reglas que protejan incluso al que quede peor parado, porque podría ser él. De ahí sus principios: libertades básicas iguales para todos, que tienen prioridad sobre lo demás; igualdad equitativa de oportunidades (*fair equality of opportunity*); y desigualdades solo si benefician a los que menos tienen, el **principio de diferencia** (*difference principle*). Según Rawls, quien está tras el velo elegiría pensando en el peor resultado posible, una estrategia que la teoría de decisiones llama **maximin**; John Harsanyi sostuvo que lo racional sería maximizar el promedio, y el debate sigue abierto.

*Diagrama: **El velo de la ignorancia aplicado a las propinas.** Tres papeles, cliente, repartidor y restaurante, quedan detrás de un velo: quien diseña la regla no sabe cuál será. Se elige una regla pensando en el peor papel posible, se levanta el velo y se revela el papel. La nota inferior resume la idea de Rawls: una regla es justa si la elegirías aunque pudieras terminar en la posición de quien menos tiene.* ([ver el diagrama](https://aaramirez.github.io/etica-de-la-computacion/02-marcos-eticos.html#02-diagrama-3))

El velo es una herramienta útil en software porque quien diseña casi nunca está en la posición de quien sufre el diseño. Los equipos de producto suelen ser clientes del producto y no repartidores; quien programa un flujo de cancelación casi nunca lo ha tenido que usar a las once de la noche. El velo obliga a sentarse del otro lado. Su límite es que no dice cómo pesar un papel contra otro, y que la ignorancia total es difícil de imaginar; los críticos feministas y los comunitaristas le reprochan además que supone personas desligadas de sus relaciones, que es lo que mira la siguiente lente.

Ahora hazlo con los dos laboratorios siguientes. En el primero eliges una opción para la garantía de los repartidores y ves cómo la juzga cada una de las cinco lentes; en el segundo diseñas la política sin saber qué papel te tocará, y luego levantas el velo.

> **Laboratorio interactivo: El mismo dilema, cinco lentes: elige una opción para la app de reparto y mira cómo la juzga cada marco**
>
> Elige una de las cuatro opciones de garantía y mira, en las barras, a quién beneficia o perjudica (repartidor, cliente, restaurante, empresa). Cambia los supuestos: quién paga el costo extra, si el cliente ve cómo se paga al repartidor y cuánto pesa un dólar del repartidor frente a uno del cliente. Debajo, cada marco (consecuencias, deberes, virtud, contrato y cuidado) da su veredicto con su razón. Fíjate en las opciones en las que los marcos coinciden y en las que chocan: ahí está lo difícil.
>
> Modelo del curso: pedido medio con pago base de 3,24 USD; 40 % de los pedidos sin propina y el resto entre 0,50 y 3,00 USD (media de 0,66 USD por pedido); 2,6 pedidos por hora y 0,50 USD de gasto de moto por pedido. Las cifras son de ejemplo, no de una empresa real. Los veredictos de «deberes», «virtud» y «cuidado» son lecturas razonadas, no cálculos: otra persona puede razonar distinto.
>
> Se usa en la página: https://aaramirez.github.io/etica-de-la-computacion/02-marcos-eticos.html#02-lab-1

> **Laboratorio interactivo: El velo de la ignorancia: diseña la política de propinas sin saber si serás cliente, repartidor o restaurante, y mira el resultado al revelarse tu papel**
>
> Mueve la garantía, el pago base, el cargo al cliente y quién cubre el costo, mientras el velo está puesto. Cuando estés conforme, pulsa «Levantar el velo»: se sortea tu papel y ves cómo te va comparado con hoy. Prueba una política que solo favorezca al repartidor y otra que solo favorezca a la empresa, y compara con una intermedia. Vuelve a sortear varias veces: la misma política puede sentirse justa o injusta según el papel que te toque.
>
> Mientras el velo está puesto ves las tres tarjetas sin cifras de resultado. Al levantarlo, el laboratorio sortea tu papel (con una semilla fija, así que la primera vez siempre te toca el mismo) y puedes volver a sortear. Modelo: pedido medio con pago de 3,24 USD, propina media de 0,66 USD por pedido, 2,6 pedidos por hora y 0,50 USD de moto por pedido; cliente que paga 17,00 USD (comida y envío) y restaurante que se queda con 10,87 USD tras la comisión. Cifras de ejemplo del curso.
>
> Se usa en la página: https://aaramirez.github.io/etica-de-la-computacion/02-marcos-eticos.html#02-lab-2

## Ética del cuidado y las relaciones

La quinta lente critica a las anteriores por un punto ciego. Las cuatro hablan de individuos que calculan, siguen reglas, cultivan virtudes o firman contratos. La ética del cuidado mira lo que viene antes: las **relaciones** en las que vivimos.

La **ética del cuidado** (*ethics of care*) surge de los trabajos de Carol Gilligan (*In a Different Voice*, 1982), Nel Noddings (*Caring*, 1984) y Joan Tronto (*Moral Boundaries*, 1993), entre otras. Parte de que somos seres dependientes: nacemos dependientes, a veces enfermamos y envejecemos dependientes, y toda sociedad se sostiene con trabajo de cuidado, a menudo invisible. Para esta lente, lo moral es **atender las necesidades concretas** de personas concretas con las que estamos en relación, con atención (darse cuenta de la necesidad), responsabilidad, competencia (hacerlo bien) y respuesta (escuchar si de verdad ayudó). Se pregunta menos «¿qué principio aplica?» y más «¿quién depende de esta decisión y cómo está?».

Aplicada al dilema, cambia el foco. Wilson no es «un repartidor medio»: trabaja unas 45 horas semanales, paga el combustible, los neumáticos y el seguro de su moto, y su ingreso neto ronda los 8,84 USD por hora: una hora lenta, un día de lluvia o una racha sin propinas bastan para que baje, y a él no le queda margen para absorberlo. La opción (c), «dejarlo como está», es inocente en las otras lentes y para el cuidado no lo es: ignora una necesidad que la empresa conoce y puede atender. La opción (b) o la (d), en cambio, responden con algo concreto. Pregunta además por la relación con el cliente: ¿es honesta? ¿Y con el restaurante, que paga el 25 % de comisión?

El cuidado tiene sus críticas. Puede volverse paternalista («yo sé qué necesitas») y favorecer a los cercanos sobre los lejanos, y no ofrece un criterio general para decidir cuando las necesidades de unos chocan con las de otros. En tecnología es especialmente valiosa para mirar lo que los otros marcos pasan por alto: el soporte, la moderación, la atención al cliente, el trabajo invisible que sostiene a los sistemas (lo verás en el [capítulo 8](https://aaramirez.github.io/etica-de-la-computacion/08-trabajo-y-automatizacion.html)).

Hasta aquí, cinco preguntas distintas sobre un mismo problema:

| Marco | Pregunta guía | Ve bien | Puede pasar por alto |
|---|---|---|---|
| Consecuencias | ¿Qué resultado total produce? | Todos los afectados y los números | Minorías que pierden mucho; los derechos |
| Deberes | ¿Qué se le debe a cada quien? | Engaño, derechos, promesas | Resultados terribles de una regla rígida |
| Virtud | ¿Qué haría una profesional íntegra? | El carácter de quien decide | Casos donde dos virtudes chocan |
| Contrato | ¿Qué regla aceptaríamos sin saber quiénes somos? | Quién queda peor parado | El peso de las relaciones concretas |
| Cuidado | ¿Qué necesitan estas personas concretas? | Dependencia y vulnerabilidad | Reglas generales y los lejanos |

*Diagrama: **Un dilema, cinco lentes.** Arriba el dilema de la garantía de 5,00 USD; abajo, cinco recuadros con el nombre de cada marco y su pregunta guía: consecuencias, deberes, virtud, contrato y cuidado. Los cinco pueden coincidir o chocar, y el desacuerdo entre ellos también informa.* ([ver el diagrama](https://aaramirez.github.io/etica-de-la-computacion/02-marcos-eticos.html#02-diagrama-4))

## Un método para analizar casos: hechos, partes afectadas, opciones, marcos y decisión

Cinco lentes sin orden pueden producir una discusión interminable. Un **método** (*method*) sirve para que el razonamiento sea ordenado y, sobre todo, para que otra persona pueda seguirlo y discutirlo. Todos los capítulos que siguen usan los mismos seis pasos:

1. **Hechos.** Qué se sabe y qué se supone. Separa lo comprobado («Wilson recibe 3,24 USD por pedido en el pedido medio») de lo que no lo está («la mayoría de los clientes cree que la propina es un extra»). Muchas discusiones éticas son en realidad desacuerdos sobre los hechos.
2. **Partes afectadas.** Quiénes, de verdad: clientes, repartidores, restaurantes, la empresa, el público, también quienes no están en la sala. Una lista corta olvida a los que no hablan.
3. **Opciones.** Más de dos. «Lanzar o no lanzar» casi nunca es el dilema entero; el trabajo creativo es encontrar la opción (d) en la que nadie había pensado.
4. **Marcos.** Pasa cada opción por las cinco lentes: consecuencias, deberes, virtud, contrato y cuidado. Si una lente revela un daño, vuelve al paso 3 y busca una opción nueva.
5. **Decisión.** Elige y di qué sacrificas. Una decisión honesta nombra a quien pierde y por qué se acepta esa pérdida.
6. **Documentar.** Escribe quién gana, quién pierde, qué se consideró y por qué se eligió, para que otros la revisen.

*Diagrama: **El método de seis pasos.** Seis recuadros en fila: hechos, partes afectadas, opciones, marcos, decisión y documentar. Cada uno lleva su pregunta guía y un ejemplo con la garantía de 5,00 USD. Una flecha punteada vuelve de los marcos a las opciones: si una lente revela un daño, se busca una opción nueva. Abajo, la advertencia: el método no da la respuesta, ordena el razonamiento.* ([ver el diagrama](https://aaramirez.github.io/etica-de-la-computacion/02-marcos-eticos.html#02-diagrama-5))

Aplicado al dilema, un resumen de cómo se vería. **Hechos:** pago de 3,24 USD por pedido, propina media de 0,66 USD, Wilson con unos 8,84 USD por hora tras gastos de moto. **Partes:** repartidores, clientes, restaurantes y empresa (y, con menos peso, la competencia). **Opciones:** (a), (b), (c) y (d). **Marcos:** las consecuencias favorecen (b) y (d) con pesos razonables; los deberes objetan la (a) por usar la propina como medio; la virtud pide una empresa honesta y prudente; el contrato mira al papel peor parado, el repartidor; el cuidado señala que la (c) ignora una necesidad. **Decisión:** el curso no dicta una, pero argumenta que (b) y (d) resisten más lentes que (a) y que (c), y que la (d) cuesta menos. **Documentar:** dos páginas con quién gana, quién pierde y por qué.

Dos advertencias sobre el uso del método. La primera: **no todos los dilemas tienen una respuesta correcta**. Cuando hay consenso profesional (el código de la ACM sobre honestidad, la divulgación coordinada de vulnerabilidades en el [capítulo 10](https://aaramirez.github.io/etica-de-la-computacion/10-seguridad-y-divulgacion.html)), el curso lo dice con claridad. Cuando no, deja la discusión abierta. La segunda: **los marcos no son un menú para justificar lo que ya decidiste**. Elegir el marco que da la respuesta que querías es el sesgo más común; la regla es pasar *todas* las lentes y explicar por qué se prefiere una razón sobre otra.

> **En la práctica.** **Dónde vive esto hoy.** Los equipos de ingeniería y de producto usan versiones de este método con otros nombres: las evaluaciones de impacto (*impact assessments*) que piden las regulaciones de datos y de inteligencia artificial, las revisiones de riesgos de diseño antes de un lanzamiento, los registros de decisiones (*architecture decision records*). En muchas empresas existe un comité de revisión o una persona que puede pedir una pausa. Lo que el método añade es un lenguaje común: decir «esta opción falla en deberes y en cuidado, pero gana en consecuencias» es más útil que «a mí no me gusta».

## La idea clave

Un buen argumento ético nombra a todos los afectados y resiste la mirada de más de un marco. Las **consecuencias** preguntan qué resultado produce una decisión, los **deberes** qué se debe a cada quien, la **virtud** qué haría una persona íntegra, el **contrato** qué regla aceptaríamos sin saber quién seremos y el **cuidado** qué necesitan las personas concretas que dependen de nosotros. Ninguna lente basta sola, y cuando varias coinciden la decisión está sólida. Cuando chocan, se explica por qué se prefiere una razón sobre otra, y se documenta.

## Pruébate

### Pruébate

- **¿Por qué ley, ética y costumbre no son lo mismo? Da un ejemplo de algo legal y poco ético.**
  Respuesta: La ley dice qué se sanciona, la costumbre lo que se suele hacer y la ética lo que se debería hacer. Un flujo de cancelación legal pero diseñado para que la persona se rinda es legal y discutible éticamente.
- **¿Qué pregunta hace el consecuencialismo y cuál es su dificultad principal?**
  Respuesta: Pregunta qué decisión produce el mejor resultado total, contando a todos. Es difícil medir el bienestar, y un buen promedio puede esconder a una minoría que pierde mucho.
- **¿Qué objeción pone la deontología a la opción (a) de la garantía?**
  Respuesta: Que usa la buena voluntad del cliente, que cree dar un extra al repartidor, como medio para ahorrar costos de la empresa, sin que lo sepa: es difícil de justificar según la fórmula de la humanidad (tratar a las personas como fines y no solo como medios).
- **¿Qué es el velo de la ignorancia y qué regla tiende a elegir quien lo usa?**
  Respuesta: Es un experimento mental en que diseñas las reglas sin saber qué lugar ocuparás. Según Rawls, tiende a elegir reglas que protejan al peor parado (maximin), porque podrías ser tú; Harsanyi discutió que eso sea lo más racional.
- **¿Qué ve la ética del cuidado que los otros marcos pasan por alto?**
  Respuesta: Las necesidades concretas de personas concretas en relaciones de dependencia, como la de un repartidor cuyo ingreso neto por hora (unos 8,84 USD) cae con la lluvia, las horas lentas o la falta de propinas.
- **¿Para qué sirve el último paso del método, documentar, y qué debe incluir?**
  Respuesta: Para que otros puedan revisar la decisión. Debe incluir quién gana, quién pierde, qué opciones y marcos se consideraron y por qué se eligió esa.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué diferencia hay entre el utilitarismo de actos y el de reglas?
   Pista: busca «act versus rule utilitarianism Stanford Encyclopedia».
2. ¿Por qué es tan discutido sumar o comparar el bienestar de personas distintas, como un dólar de un repartidor con uno de una empresa?
   Pista: busca «interpersonal comparisons of utility».
3. ¿Qué críticas hizo Carol Gilligan a la teoría del desarrollo moral de Lawrence Kohlberg?
   Pista: busca «Gilligan In a Different Voice Kohlberg critique».
4. ¿Qué objeción le hizo Robert Nozick a Rawls con su ejemplo del jugador Wilt Chamberlain?
   Pista: busca «Nozick Wilt Chamberlain argument».
5. ¿Qué es el «problema del tranvía» y qué marco ético ilustra cada respuesta?
   Pista: busca «trolley problem Philippa Foot Judith Thomson».

## Para saber más

### Para saber más

- [Stanford Encyclopedia of Philosophy, «Consequentialism»](https://plato.stanford.edu/entries/consequentialism/) · panorama de la familia utilitarista, en inglés
- [Stanford Encyclopedia of Philosophy, «Kant's Moral Philosophy»](https://plato.stanford.edu/entries/kant-moral/) · el imperativo categórico, en inglés
- [Stanford Encyclopedia of Philosophy, «Virtue Ethics»](https://plato.stanford.edu/entries/ethics-virtue/) · de Aristóteles a hoy, en inglés
- [Stanford Encyclopedia of Philosophy, «Contractualism»](https://plato.stanford.edu/entries/contractualism/) · Scanlon y Rawls, en inglés
- [Stanford Encyclopedia of Philosophy, «John Rawls»](https://plato.stanford.edu/entries/rawls/) · la posición original y el velo de la ignorancia, en inglés
- [Stanford Encyclopedia of Philosophy, «Feminist Moral Philosophy»](https://plato.stanford.edu/entries/feminism-ethics/) · incluye la ética del cuidado, en inglés
- [Fortune, sobre el cambio de la política de propinas de DoorDash (julio de 2019)](https://fortune.com/2019/07/24/doordash-changes-tipping/) · el caso real de la propina que contaba para el mínimo, en inglés
- [ACM, Código de ética y conducta profesional (2018)](https://ethics.acm.org/code-of-ethics/) · el código de referencia de la profesión, en inglés
