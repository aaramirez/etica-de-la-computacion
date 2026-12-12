---
titulo: "Ética profesional y códigos de conducta"
curso: "Ética y sociedad de la computación"
posicion: "Capítulo 03 de 12"
url: https://aaramirez.github.io/etica-de-la-computacion/03-etica-profesional.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Ética profesional y códigos de conducta

*Entras como desarrolladora al equipo de pagos de Reparto Ejemplo. La función nueva, el «pago dividido», cobra dos veces a 1 de cada 2.000 pedidos cuando dos personas pagan en el mismo segundo. El viernes empieza la «Semana del antojo» y se esperan 40.000 pedidos divididos: unos 20 cobros dobles. Tu jefe de equipo te pide lanzar y «arreglarlo en la siguiente versión». Nadie hizo trampa y nadie es un villano; aun así, alguien tiene que decidir qué se le debe a quienes pagan. Este capítulo recorre lo que la profesión se exige a sí misma, cómo se dice que no sin romper un equipo y qué pasa cuando decir que no no basta.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/etica-de-la-computacion/03-etica-profesional.html.

El material de Computación está en proceso de curado: puede tener errores.

## Qué es una profesión y qué le debe al público

El [capítulo 1](https://aaramirez.github.io/etica-de-la-computacion/01-por-que-etica.html) mostró cuatro casos en los que el software hizo daño sin que nadie lo quisiera, y el [capítulo 2](https://aaramirez.github.io/etica-de-la-computacion/02-marcos-eticos.html) dio cinco lentes (consecuencias, deberes, virtud, contrato y cuidado) para mirar un dilema. Falta una pregunta más cercana: **¿qué se espera de ti, como persona que escribe software, cuando el dilema llega a tu escritorio?** No es lo mismo ser buena persona que ser buena profesional: la segunda tiene obligaciones específicas hacia gente que nunca conocerás.

> **Imagínalo así.** Cuando cruzas un puente no revisas sus cálculos. Confías en que una ingeniera los hizo, los firmó y respondería si fallaran. Esa confianza ciega es posible porque la profesión se comprometió, a cambio de que la sociedad le confíe una tarea que nadie más puede juzgar, a anteponer la seguridad de quien cruza a la comodidad de quien paga. Una **profesión** (*profession*) es un oficio con conocimiento especializado, cierta autonomía para ejercerlo y un pacto con el público: «confíen en nosotros porque ustedes no pueden verificarnos, y a cambio nos obligamos».

Las profesiones clásicas (medicina, derecho, ingeniería civil) sostienen ese pacto con tres piezas: una formación reconocida, un **código de ética** (*code of ethics*, el texto en que la profesión escribe sus obligaciones) y, casi siempre, una **licencia** (*licensing*, el permiso legal que se pierde si se viola el código). La computación tiene códigos desde hace décadas y formación reconocida, pero en la mayoría de los países no exige licencia para escribir software, ni siquiera el que cobra a millones de personas. Quien programa el cobro de Reparto Ejemplo no firma nada ante nadie.

Eso cambia de dónde sale la fuerza del código: no de un tribunal profesional, sino de tres presiones más débiles pero reales. La primera es la **reputación** entre colegas: nadie quiere ser quien dejó pasar el error. La segunda es el **empleo**: cada vez más empresas piden conocer y aplicar algún código. La tercera, la más importante, es tu propio **juicio**: el código no te protege ni te obliga, te da un vocabulario compartido para razonar. En palabras del código de la **ACM** (*Association for Computing Machinery*, asociación de maquinaria computacional), no es un algoritmo para resolver problemas éticos, sino una base para decidir.

También hay que separar dos lealtades que se confunden. Quien te contrata tiene derecho a tu esfuerzo, a tu confidencialidad razonable y a tu criterio técnico. El público, que nunca te contrató, tiene derecho a que lo que construyas no lo dañe. La mayoría de los días las dos lealtades coinciden: construir bien es bueno para todos. El capítulo trata de los días en que no.

*Diagrama: **A quién se le debe qué.** En el centro, tú. Alrededor, cuatro destinatarios de obligaciones: el público (usuarios, repartidores, restaurantes), el empleador, los colegas y la profesión. Los trazos son más gruesos hacia el público porque, según el código de la ACM, el bien público es la consideración principal. Cada destinatario lleva un ejemplo del equipo de pagos de Reparto Ejemplo.* ([ver el diagrama](https://aaramirez.github.io/etica-de-la-computacion/03-etica-profesional.html#03-diagrama-1))

## El código de ética de la ACM (2018) y el código de ingeniería de software de la IEEE-CS y la ACM

La ACM publicó la versión actual de su **Código de Ética y Conducta Profesional** (*Code of Ethics and Professional Conduct*) en 2018, y reemplazó al de 1992. Aplica a sus miembros, pero se usa como referencia en universidades y empresas de todo el mundo. Está escrito como una lista de principios, cada uno con sus pautas, en cuatro secciones:

- **Sección 1, principios éticos generales** (1.1 a 1.7): contribuir al bienestar de la sociedad, reconociendo que todas las personas son afectadas por la computación; evitar el daño; ser honesta y digna de confianza; ser justa y no discriminar; respetar el trabajo necesario para producir ideas y programas (propiedad intelectual); respetar la privacidad; y respetar la confidencialidad.
- **Sección 2, responsabilidades profesionales** (2.1 a 2.9): calidad en los procesos y en los productos; competencia y conducta; conocer y respetar las reglas vigentes; aceptar y dar revisión profesional; evaluar sistemas y sus riesgos de manera completa; trabajar solo en lo que se sabe; fomentar la comprensión pública; acceder a recursos solo con autorización; y diseñar sistemas robustos y de seguridad usable.
- **Sección 3, liderazgo** (3.1 a 3.7): para quien dirige personas o decide sobre sistemas, con el bien público como preocupación central, y un cuidado especial con los sistemas que pasan a ser parte de la infraestructura de la sociedad.
- **Sección 4, cumplimiento** (4.1 y 4.2): defender los principios y tratar su violación como incompatible con ser miembro de la ACM.

*Diagrama: **El mapa del código de la ACM (2018).** Cuatro bloques de principios, de lo más general (arriba) a lo más específico, con su numeración. Los principios que usan los laboratorios de este capítulo van destacados: 1.2 evitar el daño, 1.3 honestidad, 2.5 evaluar riesgos y 2.6 competencia, entre otros.* ([ver el diagrama](https://aaramirez.github.io/etica-de-la-computacion/03-etica-profesional.html#03-diagrama-2))

Tres rasgos del código importan más que su lista. Primero, **no es una receta**: el propio texto advierte que varios principios pueden aplicar a la vez y que el bien público es la consideración suprema cuando chocan. Segundo, **pide pensar en todos los afectados**: el 1.1 empieza diciendo que todas las personas son partes interesadas de la computación, y manda dar más atención a quienes están en desventaja cuando los intereses chocan. Tercero, **admite excepciones razonadas**: 2.3 manda respetar las reglas (leyes y políticas de la organización) salvo que haya una justificación ética de peso, y en ese caso pide intentar cambiarlas por los cauces existentes antes de violarlas y aceptar la responsabilidad de lo que se decida.

El segundo texto es el **Código de ética y práctica profesional de la ingeniería de software** (*Software Engineering Code of Ethics and Professional Practice*), de 1999, elaborado en conjunto por la ACM y la **IEEE-CS** (*Institute of Electrical and Electronics Engineers Computer Society*, sociedad de computación del instituto de ingenieros eléctricos y electrónicos). Tiene ocho principios que nombran los destinatarios de las obligaciones: **público**, **cliente y empleador**, **producto**, **juicio**, **gestión**, **profesión**, **colegas** y **uno mismo**. El primero dice que los ingenieros de software actuarán de forma coherente con el interés público, y el resto se redacta para que no lo contradiga: servir al empleador está bien *de una manera coherente con el interés público*.

### Práctica (en el navegador): Encuentra en el código de la ACM lo que dice sobre tres situaciones

Abre el código en `https://ethics.acm.org/code-of-ethics/` y busca, sin registrarte, las respuestas a tres preguntas: (1) ¿qué principio dice que no debes hablar en nombre de tu organización si no estás autorizada?; (2) ¿cuál menciona los conflictos de interés?; (3) ¿qué principio habla de «dar la voz de alarma» (*blow the whistle*) y qué advertencia añade?

1. Anota el número del principio y la frase del título en cada caso.
2. Lee la pauta completa del principio de la pregunta 3 y subraya la última frase.
3. Compara con la versión del código de ingeniería de software en `https://www.computer.org/education/code-of-ethics`: ¿qué principio equivale al 1.2?

**Qué observar:** las respuestas son 1.3 (honestidad y confiabilidad), 1.3 otra vez y 1.2 (evitar el daño). La pauta de 1.2 pide informar de los riesgos y, si los líderes no actúan, admite avisar hacia afuera, pero advierte que informar de manera caprichosa o equivocada también puede dañar y manda evaluar antes la situación con cuidado. En el código de ingeniería de software es el principio 1, «público». Verás que el código da criterio y no un procedimiento.

## Competencia, honestidad y no hacer daño

Tres ideas del código sostienen casi todo lo demás. La **competencia** (*competence*, 2.2 y 2.6) no es saberlo todo: es saber qué sabes. Si te piden construir algo para lo que te falta una habilidad, el código pide decirlo a quien te lo encargó para que decida si te da tiempo para aprender, lo asigna a otra persona o desiste. La **honestidad** (*honesty*, 1.3) es más que no mentir: incluye ser transparente con las capacidades, limitaciones y posibles problemas de un sistema ante quienes corresponda. Y **evitar el daño** (*avoid harm*, 1.2) incluye una obligación que se olvida: si un daño no fue intencional, quienes lo causaron deben deshacerlo o mitigarlo en lo posible.

El código es notablemente concreto en un punto: el daño se evita siguiendo **buenas prácticas** (*best practices*) aceptadas, salvo que haya una razón ética de peso para no hacerlo. En el caso de Reparto Ejemplo, la buena práctica ya existe y la conoce cualquier equipo de pagos. Mira primero cómo nace la falla. El cobro de una parte lee su estado, ve «pendiente» y cobra; pero la confirmación de la otra persona dispara un reintento automático de «las partes pendientes del grupo», que hace la misma lectura en el mismo segundo:

```
def cobrar_parte(pedido_id, persona):
    estado = leer_estado(pedido_id, persona)        # las dos solicitudes leen «pendiente»
    if estado == "pendiente":
        cobrar(persona, monto_de(pedido_id, persona))   # las dos cobran
        marcar_pagada(pedido_id, persona)               # la segunda llega tarde
```

Es una **condición de carrera** (*race condition*): el resultado depende del orden, no determinado, en que dos operaciones tocan el mismo dato. Es el mismo tipo de falla que en el capítulo 1 mató a pacientes del Therac-25, aunque aquí el daño es de dinero y se puede devolver. El curso de Sistemas operativos explica la concurrencia en su [temario](https://aaramirez.github.io/sistemas-operativos/temario.html); aquí interesa la solución, que es corta: dejar que la base de datos decida quién llegó primero, con una **restricción de unicidad** (*unique constraint*, una regla que impide guardar dos filas con la misma combinación de pedido y persona), y mandar a la **pasarela de pagos** (*payment gateway*, el servicio que procesa el pago con tarjeta) una **llave de idempotencia** (*idempotency key*, un identificador que hace que repetir la misma petición no repita el cobro).

```
INSERT INTO cobros (pedido_id, persona_id, monto)
VALUES (:pedido, :persona, :monto)
ON CONFLICT (pedido_id, persona_id) DO NOTHING
RETURNING id;   -- si no devuelve fila, otro proceso ya reservó el cobro de esa parte: no cobrar
```

Con eso, la fila funciona como una reserva: solo quien logra insertarla cobra, y el segundo intento ve que ya existe y no cobra.

*Diagrama: **La condición de carrera del pago dividido, con y sin restricción de unicidad.** Tres líneas de vida: la solicitud A (confirmación de pago), la base de datos y la solicitud B (reintento automático); el tiempo corre hacia abajo. En la fase 1, las dos solicitudes leen «pendiente» en el mismo segundo y las dos cobran: cobro doble. En la fase 2, con la restricción, las dos intentan insertar y la base de datos acepta solo la primera; la segunda no recibe fila y no cobra.* ([ver el diagrama](https://aaramirez.github.io/etica-de-la-computacion/03-etica-profesional.html#03-diagrama-3))

Que el arreglo sea pequeño importa éticamente: la falla no es un riesgo inevitable del negocio sino una omisión conocida. Las pruebas de carga y la revisión de código del curso de [Ingeniería de software](https://aaramirez.github.io/desarrollo-de-aplicaciones/08-pruebas.html) son parte de la **calidad** (2.1) que el código pide, y la ausencia de una prueba concurrente es la verdadera causa de que la falla llegara hasta aquí. Eso, además, define el estándar de cuidado: lo que se espera de ti no es no equivocarte nunca, es que hagas lo razonable para encontrar la falla y que cuentes lo que encontraste.

La honestidad tiene una cara tecnológica menos obvia: lo que se dice del sistema. Presentar como «cifrado de extremo a extremo» lo que solo cifra el tránsito, o llamar «sin cargos ocultos» a un precio que cambia al final, es una falta de 1.3 aunque el código funcione. Volkswagen (capítulo 1) es el caso extremo: código escrito para mentir. El caso cotidiano es una frase de marketing que alguien te pide validar.

## Conflictos de interés y lealtades divididas

Un **conflicto de interés** (*conflict of interest*) existe cuando una ventaja personal, financiera o de otro tipo puede torcer, o parecer que tuerce, el juicio con el que debes decidir por otros. No es lo mismo que una mala acción: puedes tener el conflicto y decidir bien, y el problema sigue siendo que nadie puede comprobarlo. Por eso el código de la ACM, en 1.3, no prohíbe los conflictos: pide ser **franca** (*forthright*) sobre cualquier circunstancia que genere conflictos reales o *percibidos* de interés, o que debilite la independencia del juicio.

Los conflictos comunes en una empresa de software tienen forma conocida:

- **Financieros**: recomendar un proveedor del que tienes acciones, o una empresa de tu familia.
- **De doble función**: revisar tu propio código, o evaluar la herramienta que tú elegiste.
- **De competencia**: trabajar por fuera para una empresa rival, o llevarte código y listas de clientes.
- **De lealtad**: el pedido de un directivo que te obliga a escoger entre «lo que dijo mi jefe» y «lo que le prometimos a los restaurantes».

Un ejemplo de la app. Rubén Mejía, el director de operaciones, pide una herramienta de monitoreo de repartidores y tú conoces a un proveedor cuyo dueño es tu cuñado. Hay cuatro respuestas posibles: callar y recomendarlo, callar y no participar, decirlo y recomendarlo igual, y decirlo y apartarte de la decisión. Las tres últimas son defendibles; la primera es la que el código sanciona, no por el proveedor sino por haberlo ocultado. La regla práctica es **revelar, apartarse y dejar constancia** (*disclose, recuse, document*): quien decide ve la información y la decisión queda en manos de alguien sin el conflicto.

La otra cara es la **lealtad dividida** entre el empleador y otros a quienes se debe algo. Los acuerdos de confidencialidad (*non-disclosure agreements*, NDA) son legítimos: el código de la ACM pide honrar la confidencialidad (1.7), pero con una excepción explícita: no cuando la información sea evidencia de la violación de una ley, de reglas de la organización o del propio código, y entonces solo se revela a autoridades apropiadas, después de pensar si esa revelación es coherente con el código. Un NDA no puede convertir a un profesional en cómplice, y también por eso el código de ingeniería de software dice que se sirve al empleador *de una manera coherente con el interés público*.

## Decir que no: plazos, presiones y fechas de lanzamiento

La presión por lanzar rara vez se presenta como presión: llega como una fecha, una campaña, una frase («lo arreglamos en la siguiente versión») que casi siempre es razonable. Mauricio Quiroga, el director ejecutivo, no quiere hacer daño: quiere que la «Semana del antojo» salga el viernes porque la campaña ya está pagada. Tu jefe de equipo tampoco: heredó la fecha. Lo que lo hace un problema ético, y no solo de gestión, es que tú eres quien conoce la falla.

Primero, la distancia entre la **deuda técnica** (*technical debt*, el atajo que se paga después con intereses) y la **falla conocida que daña a usuarios**. La deuda técnica es un préstamo que haces tú, con tu propio código. Una falla que cobra de más a clientes es un préstamo que haces con el dinero de otros que no fueron consultados. Se pueden hacer los dos, pero no con las mismas reglas.

Un caso real muestra cuánto cuesta no decir que no. En la noche del 27 de enero de 1986, antes del lanzamiento del transbordador espacial Challenger, los ingenieros de Morton Thiokol, el fabricante de los cohetes, recomendaron no lanzar con temperaturas por debajo de 53 °F (unos 12 °C), la más baja a la que habían volado los sellos de caucho, y la previsión era de unos 26 °F. Según el informe de la Comisión Rogers, la dirección de la empresa, tras una conferencia con la NASA, revisó la decisión en una reunión aparte y cambió su recomendación a favor del lanzamiento. El ingeniero Roger Boisjoly declaró que se le pidió a un directivo «quitarse el sombrero de ingeniero y ponerse el de gerente». El Challenger se lanzó con el aire a 36 °F (unos 2 °C) y, según la Comisión Rogers, la junta más fría rondaba los 28 °F (unos −2 °C); se desintegró a los 73 segundos, con siete personas a bordo.

*Diagrama: **La noche del 27 de enero de 1986.** Una línea de tiempo con tres carriles: los ingenieros de Thiokol, la dirección de Thiokol y la NASA. Los ingenieros recomiendan no lanzar bajo 53 °F; la NASA objeta; la dirección de Thiokol se reúne aparte y cambia su posición; se envía por fax la recomendación de lanzar. Los puntos marcados son los lugares donde alguien pudo detener el proceso: el cambio de criterio sin datos nuevos y el fax que cierra la discusión.* ([ver el diagrama](https://aaramirez.github.io/etica-de-la-computacion/03-etica-profesional.html#03-diagrama-4))

La lección no es «los directivos son malos»: es que **la fecha había pasado a ser el criterio**, y los datos, la excusa para discutirlo. Es el mismo patrón que se reconstruyó en el capítulo 1 con el Boeing 737 MAX. Un criterio ético para decir que no, que sirve en cualquier equipo, puede resumirse en cinco preguntas: ¿qué tan grave es el daño?; ¿se puede revertir?; ¿quién lo carga (¿quien decidió o quien nunca fue consultado?); ¿qué tan probable es y cuándo ocurrirá?; y ¿se puede detectar y corregir rápido si ocurre?

|  | Therac-25 | Challenger | Pago dividido |
|---|---|---|---|
| Gravedad | Muerte y lesiones | Siete muertes | Un cobro de más (8,50 USD en un pedido medio dividido entre dos) |
| Reversible | No | No | Sí, con un reembolso |
| Quién carga | Pacientes | Tripulación | Una pequeña fracción de quienes pagan |
| Probabilidad | Baja, pero acumulada | Alta con el frío | Segura: con 40.000 pedidos, la probabilidad de cero fallas es de 2 en 1.000 millones |
| Detección | No hubo alerta | Ya se había visto en vuelos | Fácil: cada cobro doble queda registrado |

Con esa tabla, decir que no deja de ser un gesto de rebeldía y pasa a ser una evaluación. Y la respuesta rara vez es «no se lanza»: es «no se lanza **así**». El cálculo del pago dividido es este: con 40.000 pedidos divididos y una falla de 1 en 2.000, se esperan **20 cobros dobles**, con una variación habitual de 11 a 29, que suman unos **170 USD** que hay que devolver. Si el arreglo tarda dos semanas con el mismo volumen, se esperan unos 40; si tarda cuatro, unos 80.

### Práctica (en la terminal): Calcula cuántos cobros dobles esperar con la falla del pago dividido

Necesitas Python 3. Crea un archivo `pago.py` con el programa de abajo y ejecútalo. Es el cálculo del texto: una distribución binomial (*binomial distribution*) con 40.000 intentos y probabilidad de falla de 1 entre 2.000.

```
import math
pedidos, tasa = 40_000, 1 / 2000
esperados = pedidos * tasa
sigma = math.sqrt(pedidos * tasa * (1 - tasa))
p_cero = (1 - tasa) ** pedidos
print(f"esperados: {esperados:.1f}  sigma: {sigma:.1f}  P(0 fallas): {p_cero:.2e}")
```

```
# Windows (PowerShell)
python pago.py

# macOS y Linux
python3 pago.py
```

1. Anota los tres números.
2. Cambia `tasa` a `1 / 20000` (diez veces menos falla) y vuelve a correr.
3. Cambia `pedidos` a `4_000` (una semana normal) y vuelve a correr.

**Qué observar:** con los valores del texto salen 20,0 cobros esperados, una desviación de 4,5 y una probabilidad de cero fallas de unos 2 en 1.000 millones (2,05e-09): no es una posibilidad que «a lo mejor no pase», es una certeza con fecha. Con una falla diez veces menor siguen saliendo 2 cobros esperados y la probabilidad de cero fallas es de solo 13,5 %. Una falla «rara» multiplicada por la escala deja de serlo, que es una de las razones del capítulo 1 por las que los dilemas del software son distintos.

Decir que no tiene una técnica. Lo que funciona, por orden: **verificar y documentar** (reproduce la falla y escribe pasos, frecuencia e impacto en el **ticket**, el registro del problema en la herramienta de seguimiento, o *issue tracker*); **decirlo por escrito**, con cifras y sin adjetivos; **proponer una alternativa**, que es lo que más cambia el resultado (lanzar con el pago dividido limitado a dos personas, activar el reembolso automático de duplicados, retrasar el lanzamiento dos días, o aplicar el arreglo de la llave de idempotencia); y **escalar**, no como amenaza sino como camino previsto, si tu jefe no puede decidir.

*Diagrama: **La escalera de escalamiento.** Seis peldaños: verificar y documentar, hablar con tu jefe, proponer una alternativa, escalar dentro de la empresa (la dirección de tecnología, la abogada de la empresa, el canal de ética), acudir a una autoridad externa y, al final, informar al público. A la derecha, la condición para subir un peldaño: que el anterior no haya resuelto un riesgo real. Cada peldaño sube el costo personal y baja el control sobre lo que ocurre después.* ([ver el diagrama](https://aaramirez.github.io/etica-de-la-computacion/03-etica-profesional.html#03-diagrama-5))

> **Laboratorio interactivo: Escalera de escalamiento: tu jefe pide lanzar con una falla conocida**
>
> Sube la escalera peldaño a peldaño o quédate donde te parezca proporcionado. Elige cómo responde la dirección (escucha o se niega) y qué tan grave es el daño (el del caso, o una variante grave hipotética). Mira cuántas personas resultan afectadas y cuánto te cuesta a ti, al equipo y a la empresa, y compara tu decisión con la de cada marco del capítulo 2.
>
> Los índices no son mediciones: ordenan los costos de cada camino para que los compares. En la variante grave el número de personas es hipotético. Los 20 cobros dobles esperados y los 170 USD salen del cálculo del capítulo (40.000 pedidos divididos y una falla de 1 de cada 2.000).
>
> Se usa en la página: https://aaramirez.github.io/etica-de-la-computacion/03-etica-profesional.html#03-lab-1

## Denunciar: canales internos, prensa y la protección de quien denuncia

**Denunciar** (*whistleblowing*, literalmente «tocar el silbato») es informar de un riesgo o una irregularidad a alguien que puede detenerlo, cuando quien debía hacerlo no lo hizo. Es un peldaño alto de la escalera y no un primer recurso. El código de la ACM, en 1.2, lo admite de manera explícita («puede ser necesario dar la voz de alarma») y a la vez lo pone con cuidado: informar de forma caprichosa o equivocada también daña, así que antes hay que evaluar bien la situación. Entre los canales hay un orden típico:

1. **Canal interno**: tu jefe, el jefe de tu jefe, el área de cumplimiento o ética, el área jurídica, o una línea de denuncia anónima si existe. Ventajas: es rápido, la empresa puede corregir sin daño y conserva tu protección. Debilidad: la empresa decide si te escucha.
2. **Autoridad competente**: un regulador (de protección al consumidor, de datos, de seguridad de productos), una fiscalía o un organismo sectorial. Tiene poder de investigar, pero actúa sobre lo que la ley le permite, no sobre toda falta ética.
3. **Público y prensa**: el último recurso, el que más daña a la empresa y el que menos protege a quien lo usa si lo hace sin base.

*Diagrama: **Los canales de denuncia.** Tres canales encadenados: interno, autoridad competente y público. Las flechas llevan la condición para pasar al siguiente, tomada de la lógica de la Directiva europea 2019/1937: el interno no funcionó o es probable que no funcione; hay riesgo de represalia, de destrucción de pruebas o de encubrimiento; o hay un peligro inminente o manifiesto para el interés público. Abajo, lo que hay que guardar en cada paso: fecha, a quién se dijo, qué se dijo y qué respondió.* ([ver el diagrama](https://aaramirez.github.io/etica-de-la-computacion/03-etica-profesional.html#03-diagrama-6))

La **protección de quien denuncia** (*whistleblower protection*) es dispar y depende del país. En Estados Unidos, la ley Sarbanes-Oxley (2002) protege contra represalias a empleados de empresas que cotizan en bolsa que informan de ciertos fraudes, y otras leyes cubren sectores concretos. En la Unión Europea, la **Directiva 2019/1937** protege a quienes informan de infracciones del derecho de la Unión en áreas como la protección del consumidor, la privacidad y los datos personales o la seguridad de las redes y sistemas de información, y los Estados debían trasponerla antes del 17 de diciembre de 2021. Esa protección distingue tres vías (interna, externa y divulgación pública) y fija condiciones para la última. Dos advertencias importan: la protección cubre sobre todo **infracciones de la ley**, no cualquier escrúpulo ético; y en muchos países de la región el marco es parcial. Esto no es asesoría legal: ante una situación real conviene consultar a una persona abogada, a un sindicato o a una asociación profesional.

Los casos que se recuerdan muestran el costo. Roger Boisjoly, el ingeniero de Thiokol, recibió en 1988 el premio de libertad y responsabilidad científica de la AAAS (la asociación estadounidense para el avance de la ciencia) por su advertencia, y las fuentes difieren en cómo terminó su carrera en la empresa: lo que sí consta es que habló ante la comisión y que su historia se estudia desde entonces como un caso de integridad profesional. En computación, Frances Haugen, exgerente de producto de Facebook, entregó documentos internos a la prensa y declaró el 5 de octubre de 2021 ante un subcomité del Senado de Estados Unidos sobre lo que la empresa sabía de los efectos de sus productos en menores. Las dos historias se discuten (hay quien las ve como actos de valor y quien discute si faltó contexto), y esa discusión es parte de lo que el capítulo quiere que veas: denunciar es una decisión de juicio, no de reflejo.

Hay una práctica sensata, sea cual sea el caso: **documenta en el momento** (qué viste, cuándo, qué dijiste y a quién), **llévate solo lo necesario** (una copia de lo que sostiene tu denuncia, no una base de datos con datos de personas: eso podría ser una violación en sí misma, y el principio 2.8 pide acceder a recursos solo con autorización o cuando lo exige el bien público), **usa el canal interno primero** salvo que haya motivo para no hacerlo, y **consulta** antes de dar el paso externo.

## Responsabilidad cuando el software falla: quién responde

Cuando el software falla, la pregunta «¿quién es el responsable?» parece simple y no lo es. Hay varias capas: quien escribió el código, quien lo revisó, quien decidió la fecha, la empresa que lo vende, quien lo operó, y el regulador que debía vigilarlo. Dennis Thompson llamó a esto, desde 1980 y para el gobierno, el **problema de las muchas manos** (*the problem of many hands*): cuando muchas personas contribuyen a un resultado, parece que nadie lo hizo. Helen Nissenbaum lo aplicó al software en 1996: los sistemas son tan complejos y repartidos que es fácil que cada quien se sienta una pieza más.

El caso más claro de lo que pasa en la práctica es el atropello de Tempe. El 18 de marzo de 2018, un vehículo de prueba de Uber, un Volvo XC90 con su sistema de conducción automatizada activado y una conductora de respaldo (*safety driver*) a bordo, atropelló y mató a Elaine Herzberg, de 49 años, que cruzaba una calle oscura en Tempe, Arizona. La **NTSB** (*National Transportation Safety Board*, junta nacional de seguridad del transporte de Estados Unidos) señaló, en 2019, como causa probable que la conductora no vigilaba la calle por estar distraída con su teléfono, y como factores que contribuyeron la evaluación de riesgos de seguridad de Uber, la supervisión de los conductores de respaldo y el control insuficiente por parte del estado. La fiscalía decidió no presentar cargos penales contra Uber, y en 2023 la conductora se declaró culpable de poner en peligro a otra persona y recibió tres años de libertad vigilada.

*Diagrama: **Quién respondió en Tempe (2018).** Cuatro eslabones de la cadena: la conductora de respaldo, el sistema que clasificaba lo que veía, la empresa que lo desplegó y la autoridad que lo permitió. A cada uno le corresponde una columna con lo que señaló la investigación y lo que ocurrió después, con una nota sobre quién terminó respondiendo penalmente. El diagrama no emite un veredicto: muestra por qué la pregunta de la responsabilidad tiene varias respuestas parciales.* ([ver el diagrama](https://aaramirez.github.io/etica-de-la-computacion/03-etica-profesional.html#03-diagrama-7))

Hay tres cosas útiles de este caso. Primera: la **responsabilidad jurídica** (quién paga o va a la cárcel) y la **responsabilidad moral** (quién pudo y debió actuar) no coinciden. En Tempe, quien respondió penalmente fue la persona más cercana al hecho, y quienes diseñaron el sistema y su supervisión no. Segunda: el código de la ACM asigna parte de la responsabilidad a quienes dirigen: 3.1 pone el bien público como preocupación central, y 3.7 pide cuidado especial con los sistemas que pasan a la infraestructura de la sociedad. Tercera: casi todas las licencias de software dicen «tal cual» (*as is*, sin garantía) y eso protege al autor de una demanda, pero no borra la pregunta ética de cuánto cuidado se puso.

Una frase frecuente es «solo hice lo que me pidieron», el argumento que el capítulo 1 vio en los juicios de Volkswagen. Obedecer una orden no traslada la responsabilidad: quien la da responde de darla y quien la ejecuta sabiendo el riesgo, de ejecutarla. El código no pide desobedecer a ciegas, sino agotar lo que está en tu mano (verificar, documentar, proponer, escalar) y dejar constancia de tu objeción: la responsabilidad se reparte, no desaparece.

Para el equipo de pagos de Reparto Ejemplo la respuesta práctica es modesta y completa: **el código de cada pago lo respalda quien lo escribió**, que lo prueba; **la revisión lo respalda quien lo revisa**; **la fecha de lanzamiento la respalda quien la fija**; y **el riesgo conocido lo respalda quien lo oculta**. Que haya muchas manos no significa que ninguna responda: significa que cada una responde de lo suyo. Eso incluye documentar lo que pasó y lo que se dijo, porque cuando algo sale mal, la pregunta no es solo qué hiciste sino qué sabías.

> **Laboratorio interactivo: Aplica el código de la ACM: seis casos breves**
>
> Para cada uno de seis casos de Reparto Ejemplo, marca los principios del código de la ACM de 2018 que crees que toca. Al revisar verás cuáles son centrales, cuáles son defendibles como complementarios y cuáles no aplican, con la razón en cada caso. Varios principios pueden tocar un mismo caso: eso es lo que el propio código advierte.
>
> El código no es un algoritmo: varios principios pueden aplicar a un mismo caso, y la lista de «centrales» es una lectura de referencia, no la única posible. Lo importante es que puedas justificar por qué marcaste cada uno.
>
> Se usa en la página: https://aaramirez.github.io/etica-de-la-computacion/03-etica-profesional.html#03-lab-2

> **Un caso real.** Un fabricante de cohetes, una agencia espacial y una noche de enero. Los ingenieros dijeron con datos que no se debía volar bajo 53 °F; la dirección de su empresa revisó la decisión sin ellos, bajo la presión de un cliente importante, y la reversó. Nadie quería matar a nadie, y la fecha ya era el criterio. La lección no es que los ingenieros siempre tienen razón, sino que una objeción técnica documentada, escrita y fechada deja un rastro: hace que quien decide sepa que decidió, y por eso el código pide dejar constancia.

> **En la práctica.** **Dónde vive esto hoy.** Los equipos de software convierten la ética en procesos concretos: revisión de código obligatoria antes de combinar un cambio, pruebas de concurrencia y de carga en **integración continua** (*continuous integration*, que corre las pruebas de forma automática con cada cambio), lanzamientos graduales con **banderas de funcionalidad** (*feature flags*) para apagar una función sin volver a desplegar, y reembolsos automáticos en el flujo de pago. En el camino de la denuncia, las grandes empresas tienen líneas de ética o de cumplimiento, a menudo con atención anónima, y la Directiva europea de 2019 exige canales internos de denuncia a las empresas con 50 o más personas empleadas. En la formación profesional, la ACM mantiene en `ethics.acm.org` el código, casos de estudio y materiales para enseñarlo, y el código de ingeniería de software de la IEEE-CS y la ACM es la base de muchos programas universitarios de ingeniería.

## La idea clave

Ser profesional es tener, además de un contrato con quien te paga, un pacto con quienes usan lo que haces y no pueden verificarlo. Los códigos de la ACM y de ingeniería de software dan el vocabulario: competencia, honestidad, evitar el daño, declarar los conflictos, evaluar riesgos y poner el bien público primero. Decir que no se hace con datos y alternativas, por escrito y subiendo la escalera solo cuanto haga falta; denunciar es el último peldaño y exige juicio y protección legal. Y cuando el software falla, la responsabilidad no se disuelve entre las muchas manos: cada una responde por lo suyo. La obligación con el público está por encima de la obligación con el empleador cuando hay riesgo de daño.

## Pruébate

### Pruébate

- **¿Por qué se dice que el código de la ACM «no es un algoritmo»?**
  Respuesta: Porque varios principios pueden aplicar a la vez y a veces chocan; el código da un vocabulario y una prioridad (el bien público), pero la decisión es un juicio que hay que justificar.
- **Un compañero te pide revisar la herramienta de monitoreo que él mismo eligió, y su proveedor es una empresa de su familia. ¿Qué principio toca y qué se hace?**
  Respuesta: Toca 1.3 (ser franca sobre conflictos reales o percibidos) y el principio de juicio independiente. Se revela, quien decide cambia y se deja constancia.
- **Con 40.000 pedidos divididos y una falla de 1 en 2.000, ¿cuántos cobros dobles se esperan y por qué «con suerte no pasa» no es una opción?**
  Respuesta: Se esperan 20 (variación habitual de 11 a 29); la probabilidad de cero fallas es de unos 2 en 1.000 millones.
- **¿Cuándo permite el código de la ACM revelar información confidencial?**
  Respuesta: Cuando es evidencia de una violación de la ley, de las reglas de la organización o del propio código, y entonces solo a las autoridades apropiadas y tras pensar si es coherente con el código (1.7).
- **¿Por qué el último peldaño de la escalera no es el primero, aunque el daño sea real?**
  Respuesta: Porque cada peldaño sube el costo personal y baja el control sobre el resultado, y la empresa debe tener la oportunidad de corregir; se salta solo si el riesgo es grave, inminente o hay motivos para creer que lo interno no funcionará.
- **En el atropello de Tempe, ¿por qué la responsabilidad penal y la moral no coincidieron?**
  Respuesta: Se imputó penalmente a la persona más cercana al hecho, mientras que la investigación señaló también fallas de evaluación de riesgos y de supervisión de la empresa y del estado.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un código de ética «aspiracional» frente a uno «de cumplimiento» y cuál de los dos es el de la ACM?
   Pista: busca «aspirational vs regulatory code of ethics professional».
2. ¿Qué es la deuda técnica y quién acuñó la metáfora?
   Pista: busca «Ward Cunningham debt metaphor».
3. ¿Qué dice el informe de la Comisión Rogers sobre la cultura de seguridad de la NASA y cómo se la llamó después?
   Pista: busca «normalization of deviance Vaughan».
4. ¿Qué es un «sistema de gestión de calidad» según ISO 9001 y cómo se relaciona con la responsabilidad de una empresa de software?
   Pista: busca «ISO 9001 software quality management».

## Para saber más

### Para saber más

- [ACM, Código de Ética y Conducta Profesional (2018)](https://ethics.acm.org/code-of-ethics/) · el texto completo con sus pautas, en inglés
- [IEEE-CS y ACM, Código de ética de la ingeniería de software](https://www.computer.org/education/code-of-ethics) · los ocho principios de 1999, en inglés
- [Comisión Rogers, informe sobre el Challenger, capítulo 4](https://www.nasa.gov/history/rogersrep/v1ch4.htm) · las temperaturas del lanzamiento, en inglés
- [Comisión Rogers, informe sobre el Challenger, capítulo 5](https://www.nasa.gov/history/rogersrep/v1ch5.htm) · la teleconferencia del 27 de enero de 1986, en inglés
- [NTSB, investigación del atropello en Tempe (2018)](https://www.ntsb.gov/investigations/Pages/HWY18FH010.aspx) · el informe oficial, en inglés
- [Wikipedia, «Sarbanes–Oxley Act»](https://en.wikipedia.org/wiki/Sarbanes%E2%80%93Oxley_Act) · la ley estadounidense de 2002 que incluye protección contra represalias, en inglés
- [Wikipedia, «Roger Boisjoly»](https://en.wikipedia.org/wiki/Roger_Boisjoly) · el ingeniero que advirtió sobre los sellos, en inglés
