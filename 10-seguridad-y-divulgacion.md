---
titulo: "Seguridad, hacking y divulgación responsable"
curso: "Ética y sociedad de la computación"
posicion: "Capítulo 10 de 12"
url: https://aaramirez.github.io/etica-de-la-computacion/10-seguridad-y-divulgacion.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Seguridad, hacking y divulgación responsable

*Estás pidiendo una cena en la app de la competencia, miras en la pestaña de red qué envía el teléfono y notas algo: el número de tu pedido va en la dirección, y si lo cambias en uno, el servidor devuelve el pedido de otra persona, con su nombre, su dirección y su teléfono. Nadie te dio permiso para probar eso y nadie te lo prohibió. Lo que hagas en los próximos minutos y en los próximos meses es una decisión ética con consecuencias legales, laborales y humanas. Este capítulo recorre la ética del hacking, el debate sobre divulgar fallas, las recompensas y el puerto seguro, el mercado donde las fallas se venden, el caso Pegasus y la pregunta incómoda del ransomware.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/etica-de-la-computacion/10-seguridad-y-divulgacion.html.

El material de Computación está en proceso de curado: puede tener errores.

## Ética del hacking: autorización, alcance y las leyes de acceso no autorizado

Un cerrajero puede abrir tu puerta en dos minutos. Si tú lo llamaste, es un servicio; si lo hace de noche sin que lo sepas, es un delito, aunque use las mismas herramientas y no se lleve nada. Lo que cambia no es la técnica, es la **autorización** (*authorization*): el permiso de quien es dueño de lo que se toca.

> **Imagínalo así.** Probar la seguridad de un sistema se parece a probar la cerradura de una casa ajena. La técnica es idéntica para quien ayuda y para quien roba; lo que las separa es el permiso, el alcance (qué puertas y hasta dónde) y lo que se hace con lo encontrado. Un permiso verbal dado por alguien que no es el dueño no cuenta.

De ahí salen las tres preguntas con las que un profesional decide si una prueba es ética:

1. **¿Tengo autorización?** Una prueba de penetración (*penetration test*, un ataque simulado y pagado) se hace con un contrato firmado. Un programa de recompensas publica reglas y da permiso a quien las siga.
2. **¿Cuál es el alcance?** (*scope*) Qué sistemas, qué técnicas y en qué fechas. Probar el servidor vecino que no estaba en la lista ya es fuera de alcance.
3. **¿Qué es lo mínimo necesario?** Basta demostrar que la falla existe, no explotarla a fondo ni llevarse datos de personas.

La cultura del oficio usa los «sombreros» (*hat colors*): blanco para quien ayuda, negro para quien ataca por provecho y gris para el espacio intermedio. Sirven como atajo para una charla, pero esconden lo importante: lo que decide si algo es ético no es la intención que uno declara sino la autorización, el alcance y el daño. Quien se llama «de sombrero blanco» y descarga los datos de miles de personas hizo daño, aunque tuviera buenas intenciones.

*Diagrama: **De la autorización al delito: cuatro situaciones con la misma técnica.** De arriba abajo: con contrato y alcance escrito (prueba de penetración), con un programa público y su puerto seguro, sin permiso pero sin daño y avisando (zona gris, con riesgo legal) y sin permiso, con daño o con provecho (delito). A la derecha, tres preguntas que se contestan en cada caso: autorización, alcance y daño. La técnica no cambia; el permiso, el alcance y lo que se hace con lo encontrado, sí.* ([ver el diagrama](https://aaramirez.github.io/etica-de-la-computacion/10-seguridad-y-divulgacion.html#10-diagrama-1))

La ley, además, no siempre distingue. Muchos países castigan el **acceso no autorizado** (*unauthorized access*): la Ley de Fraude y Abuso Informático de Estados Unidos (*Computer Fraud and Abuse Act*, CFAA, de 1986), la Ley de Uso Indebido de Computadores del Reino Unido (*Computer Misuse Act*, 1990) y, a escala internacional, el Convenio de Budapest sobre la ciberdelincuencia del Consejo de Europa (2001), que pide a sus partes tipificar el acceso ilícito. Muchas de esas normas hablan de acceder «sin autorización» o «excediendo» la que se tiene, y los tribunales han discutido qué significa. En 2021, en *Van Buren contra Estados Unidos*, la Corte Suprema de ese país limitó el alcance de «exceder el acceso autorizado» en la CFAA, y en mayo de 2022 el Departamento de Justicia anunció que no acusaría, como regla general, la investigación de seguridad de buena fe. Una política de fiscales no es una ley, ni protege en otros países, y por eso el criterio profesional es no apoyarse en ella como escudo.

> **Un caso real.** En octubre de 2021 una persona del diario *St. Louis Post-Dispatch*, en Estados Unidos, notó que una página pública del Departamento de Educación de Misuri exponía en el código fuente HTML (lo que el navegador ya recibe; basta con «ver código fuente») los números de seguridad social de más de 100.000 docentes. Avisó al estado y, según el diario, esperó a que lo corrigieran para publicar. El gobernador la acusó de «hackear» y prometió perseguirla; sin embargo, en febrero de 2022 el fiscal del condado decidió no presentar cargos. El caso se cuenta con dos lecturas: para las organizaciones de prensa y muchos profesionales, ver el código que tu navegador ya recibió no es intrusión y castigar a quien avisa desalienta a quienes avisan; para el estado, nadie debía mirar ahí. Lo que enseña es que **el mismo acto puede leerse como servicio o como delito según quién tenga el poder de acusar**, y que la persona que avisa corre un riesgo que no corre quien deja la falla abierta.

En el hilo del curso, la falla que encuentras en la app de la competencia nos va a acompañar todo el capítulo. **Rápido Ejemplo** es la otra app de reparto del mercado. Al pedir una cena como cliente normal, ves en la pestaña de red de las herramientas de desarrollo una petición `GET /api/pedidos/48213` (`/api/` es la ruta de la **interfaz de programación**, *application programming interface*, API, con la que la app habla con el servidor). Cambias el número una vez, por el de un pedido de prueba que creaste tú con una segunda cuenta, y el servidor te lo entrega. Pruebas con tu propio pedido y con el de prueba, y paras: no abres el de ninguna otra persona. Es una **referencia directa insegura a objetos** (*insecure direct object reference*, IDOR): el servidor entrega el recurso a quien conozca su número sin comprobar que sea suyo. La explicación técnica está en [Seguridad informática, capítulo 7](https://aaramirez.github.io/seguridad-informatica/07-inyeccion-y-web.html) y aquí no se repite. Lo que importa en este curso es qué hacer *ahora*: a esa altura ya estás en la zona gris que la sección describió, porque cambiaste el número sin permiso, y cada paso adicional empeora tu posición. La regla práctica del oficio es *probar lo mínimo, parar y no mirar datos de nadie más*.

## Divulgación coordinada, completa o ninguna: el debate

Sabes la falla. Alguien tiene que arreglarla, y alguien más, los usuarios, tiene que saber que existe. ¿Quién se entera primero, y cuándo? Hay tres posturas, con la historia de varias décadas de discusión detrás:

- **Divulgación completa** (*full disclosure*): publicar todo de inmediato, con detalles. Sus defensores dicen que los atacantes quizá ya la conocen, que la presión pública obliga a arreglar y que los usuarios deben poder defenderse. Sus críticos, que entrega un arma a quien no la tenía antes de que exista el parche.
- **Ninguna divulgación** (*non-disclosure*, o seguridad por oscuridad): no decir nada, o solo al dueño, sin plazo. Evita dar armas, pero no hay presión para corregir, y si el dueño no hace nada, los usuarios siguen en riesgo sin saberlo.
- **Divulgación coordinada** (*coordinated vulnerability disclosure*, CVD): se avisa en privado al dueño, se le da un plazo razonable para corregir y se publica una vez corregida, o al vencer el plazo si no se corrige, para proteger a los usuarios. Es hoy la práctica más extendida y la que recomiendan organismos como el CERT/CC (*Computer Emergency Response Team Coordination Center*, centro de coordinación de equipos de respuesta a emergencias informáticas), la CISA de Estados Unidos (*Cybersecurity and Infrastructure Security Agency*) y el centro de ciberseguridad del Reino Unido (NCSC, *National Cyber Security Centre*).

*Diagrama: **Tres posturas sobre divulgar una falla.** Barras con los días que los usuarios quedan expuestos sin saberlo o sin parche. Divulgación completa: la falla es pública desde el día 0 y el parche llega después, así que los atacantes tienen ventaja. Ninguna divulgación: nadie sabe, no hay presión para corregir y la exposición puede ser indefinida. Coordinada: se avisa en privado, el parche llega en un plazo razonable y se publica con la corrección o al vencer el plazo. Los días son de ejemplo, no mediciones.* ([ver el diagrama](https://aaramirez.github.io/etica-de-la-computacion/10-seguridad-y-divulgacion.html#10-diagrama-2))

El plazo es la parte discutida. El equipo Project Zero de Google, que busca fallas en productos de todo el mundo, publica su política, y la cambió hace poco. Hasta noviembre de 2026 regía «90+30»: 90 días desde el aviso al fabricante y 30 más si el arreglo ya había salido, para que los usuarios actualizaran. Desde el 13 de noviembre de 2026 rige «Full X»: publica los detalles a los 90 días del aviso, haya o no parche, y el parche ya no da 30 días extra. Ese plazo baja a 60 días el 2 de febrero de 2027 y a 30 días el 3 de enero de 2028; las fallas que ya se explotan activamente siguen en 7 días. El motivo declarado es que la inteligencia artificial acelera el descubrimiento de fallas, de modo que guardar el secreto vale menos. El CERT/CC, el centro de coordinación de la Universidad Carnegie Mellon, usa 45 días; otros programas usan 120. No hay un número correcto: debe ser lo bastante largo para que un equipo realista arregle y lo bastante corto para que no se vuelva excusa. El proceso lo regulan dos normas internacionales de ISO (*International Organization for Standardization*, Organización Internacional de Normalización) e IEC (*International Electrotechnical Commission*, Comisión Electrotécnica Internacional), la ISO/IEC 29147 (cómo divulgar) y la ISO/IEC 30111 (cómo gestionar y arreglar). Cada falla recibe un identificador **CVE** (*Common Vulnerabilities and Exposures*, vulnerabilidades y exposiciones comunes), por ejemplo `CVE-2014-0160` para Heartbleed del [capítulo 5](https://aaramirez.github.io/etica-de-la-computacion/05-comunes-digitales.html), y una puntuación de gravedad **CVSS** (*Common Vulnerability Scoring System*, sistema común de puntuación de vulnerabilidades) de 0 a 10.

La coordinación también tiene costos. En el caso de las fallas de los procesadores conocidas como **Meltdown y Spectre**, Jann Horn, de Project Zero, avisó a Intel, AMD y ARM (la empresa británica que diseña procesadores) en junio de 2017, y los fabricantes y sistemas operativos prepararon correcciones en secreto con la fecha de publicación fijada para el 9 de enero de 2018. Tras una nota de prensa del 2 de enero, los investigadores publicaron el 3 de enero. Hubo críticas: a algunos proyectos, como OpenBSD, no se les avisó a tiempo, y el secreto de tantos meses dejó a millones de usuarios expuestos sin saberlo. El proceso funcionó a medias, y es un buen ejemplo de que «coordinar» no es una receta sino una negociación.

*Diagrama: **El ciclo de la divulgación coordinada.** Cuatro participantes: la persona que encontró la falla (tú), la empresa dueña (Rápido Ejemplo), un coordinador opcional (un CERT nacional) y los usuarios. Mensajes numerados: 1) verificar lo mínimo y parar; 2) buscar el canal oficial en `security.txt`; 3) enviar el reporte cifrado con un plazo de 90 días; 4) acuse de recibo en unos 7 días; 5) si no hay respuesta a los 14 días, insistir o pedir coordinación; 6) el coordinador contacta a la empresa; 7) la empresa corrige; 8) se publica el aviso con un CVE; 9) los usuarios se protegen y actualizan. A la derecha, la línea de días: 0, 7, 14 y 90.* ([ver el diagrama](https://aaramirez.github.io/etica-de-la-computacion/10-seguridad-y-divulgacion.html#10-diagrama-3))

### Práctica (en el navegador): Calcula la gravedad CVSS de la falla de Rápido Ejemplo

Vas a usar la calculadora pública del FIRST (*Forum of Incident Response and Security Teams*), sin registro y sin enviar nada a ninguna empresa. Abre `https://www.first.org/cvss/calculator/3.1`.

1. Marca estos valores (los de la falla del capítulo): vector de ataque «Network», complejidad «Low», privilegios requeridos «Low» (hace falta una cuenta), interacción de usuario «None», alcance «Unchanged», confidencialidad «High», integridad «None» y disponibilidad «None».
2. Anota la puntuación y el vector, que debe ser `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:N/A:N` con 6,5 (media).
3. Cambia «Privileges Required» a «None» (si no hiciera falta ni cuenta) y mira cuánto sube (debe llegar a 7,5).

**Qué observar:** la puntuación mide la *gravedad técnica*, no el daño humano: 6,5 suena «media» aunque aquí lo expuesto sean el teléfono y la dirección de una persona. Por eso el número ayuda a priorizar, pero no reemplaza preguntar a quién afecta.

### Práctica (en la terminal): Calcula los plazos de una divulgación coordinada

Con Python (se descarga gratis de python.org) vas a calcular las fechas clave de tu reporte. Guarda el programa en un archivo `plazos.py`; no instala nada.

```
from datetime import date, timedelta
aviso = date(2026, 3, 2)  # el día que enviaste el reporte
for nombre, dias in (("Acuse esperado", 7), ("Recordatorio", 14), ("Plazo de 90 días", 90)):
    print(f"{nombre}: {aviso + timedelta(days=dias):%d/%m/%Y}")
```

```
# Windows (PowerShell)
python --version
python plazos.py

# macOS y Linux
python3 --version
python3 plazos.py
```

1. Compara las fechas con las de la figura del ciclo: 9/3, 16/3 y 31/5.
2. Cambia la fecha del aviso por hoy y escribe en tu calendario el recordatorio y el plazo.
3. Mira si alguna de las fechas cae en fin de semana o festivo en tu país: ¿pedirías más tiempo?

**Qué observar:** un plazo solo sirve si se escribe, con fecha, en el reporte. Una divulgación sin fechas se convierte en espera indefinida (que es «ninguna divulgación») o en sorpresa (que es «completa»).

## Recompensas por fallas y puerto seguro para investigadores

Muchas empresas dejaron de esperar a que alguien se atreva y abrieron una puerta: pagan por las fallas. Un **programa de recompensas por fallas** (*bug bounty program*) publica qué sistemas están dentro del alcance, qué técnicas se permiten y cuánto se paga según la gravedad. Netscape lanzó uno en 1995; Google, en 2010; el Departamento de Defensa de Estados Unidos hizo el piloto «Hack the Pentagon» en 2016. Plataformas como HackerOne, Bugcrowd e Intigriti intermedian entre empresas e investigadores.

Lo que más pesa para quien investiga no es el dinero sino la **cláusula de puerto seguro** (*safe harbor*): la promesa de la empresa de no demandar ni denunciar a quien actúe de buena fe dentro de las reglas. Sin ella, el investigador arriesga una demanda por avisar. El proyecto disclose.io publica textos modelo y la ley va en el mismo sentido: la política del Departamento de Justicia de 2022 y las guías de ciberseguridad del Reino Unido, entre otros, reconocen la investigación de buena fe.

Para saber *cómo* y *a quién* avisar sin un programa, existe una convención pequeña y práctica: el archivo **`security.txt`** ([RFC 9116](https://www.rfc-editor.org/rfc/rfc9116), *Request for Comments*, documento de estándares de Internet, publicado en abril de 2022), un texto en la dirección `/.well-known/security.txt` de un sitio, que dice a qué correo escribir (`Contact`), hasta cuándo es válido (`Expires`), dónde está la política (`Policy`) y qué idioma prefieren. Rápido Ejemplo tiene uno, pero no tiene programa de recompensas: es decir, hay un canal, no hay pago y no hay una promesa escrita de puerto seguro. Eso importa para tu decisión: tu reporte llega a alguien, pero nada te protege de una reacción hostil.

### Práctica (en la terminal): Lee un `security.txt` y una política de divulgación reales

Solo lees dos páginas públicas que sus dueños publican para que cualquiera las lea; no pruebas nada contra ningún sitio.

```
# Windows (PowerShell)
curl.exe -s https://www.google.com/.well-known/security.txt

# macOS y Linux
curl -s https://www.google.com/.well-known/security.txt
```

1. Identifica los campos `Contact`, `Expires` y `Policy` y abre el enlace de la política en el navegador.
2. Abre la política de Project Zero, `https://googleprojectzero.blogspot.com/p/vulnerability-disclosure-policy.html`, y busca el plazo actual, qué pasa si el arreglo sale antes o si el plazo vence sin arreglo y qué pide a quien reporta.
3. Elige otro sitio que uses y mira su `security.txt` cambiando el dominio en la dirección (solo leer). Si no existe, anótalo.

**Qué observar:** cuántos sitios tienen un canal claro (muchos no tienen ninguno) y qué dice la política sobre el puerto seguro. Un sitio sin `security.txt` no es un sitio al que te dan permiso: es un sitio donde no sabes a quién avisar, y eso hace tu decisión más difícil.

El dinero también puede torcer el proceso. En octubre de 2016, atacantes accedieron a datos de unos 57 millones de cuentas de Uber, y la empresa les pagó 100.000 dólares a través de su programa de recompensas, con un compromiso de confidencialidad, en lugar de avisar a los afectados y a los reguladores. Se supo en noviembre de 2017, con una nueva dirección. Joe Sullivan, entonces jefe de seguridad, fue condenado por un jurado en octubre de 2022 por obstruir un proceso de la Comisión Federal de Comercio y por encubrir un delito, y en mayo de 2023 recibió tres años de libertad condicional y 200 horas de servicio comunitario (la fiscalía pedía 15 meses de cárcel). La comunidad de seguridad discutió mucho la sentencia: para unos fue una señal necesaria contra ocultar brechas; para otros, un riesgo para quienes responden a incidentes. Hay consenso en lo que el caso muestra: **una recompensa es un pago por avisar, no por callar**.

## Herramientas de doble uso y el mercado de vulnerabilidades

Un escáner de red como Nmap (que averigua qué equipos y servicios hay en una red), un analizador de tráfico como Wireshark (que muestra los paquetes que pasan por ella) o un marco de pruebas como Metasploit (que reúne ataques ya hechos para probar defensas) sirven igual a quien defiende y a quien ataca. Son herramientas de **doble uso** (*dual-use*): como un cuchillo de cocina, su ética está en quién las usa y para qué, no en el programa. Prohibirlas desarmaría a los defensores, que las necesitan para probar sus propios sistemas, mientras que los atacantes las seguirían teniendo.

El dilema es más agudo con las propias fallas. Una **vulnerabilidad de día cero** (*zero-day*, aquella para la que el fabricante todavía no tiene parche) vale dinero. Hay tres destinos posibles para quien la encuentra:

- **Reportarla al fabricante**, gratis o por una recompensa que suele ser modesta, para que se arregle y los usuarios queden protegidos.
- **Venderla a un corredor** (*exploit broker*) legal, que publica listas de precios que llegan a millones de dólares por un ataque completo contra un teléfono. El comprador final suele ser un gobierno, y el vendedor no controla el uso. La falla se queda sin arreglar mientras se usa.
- **Venderla en el mercado negro** a delincuentes.

Los gobiernos intentaron regular parte de esto con controles de exportación: el Arreglo de Wassenaar incluyó en 2013 los «programas de intrusión» y la vigilancia de redes. Los investigadores criticaron que el texto era tan amplio que podía alcanzar a quien comparte pruebas de concepto (*proof of concept*, programas mínimos que demuestran que una falla existe) con colegas. Cada país lo aplica a su manera.

> **Un caso real.** En marzo de 2017, Microsoft publicó el parche MS17-010 (el boletín de seguridad número 10 de Microsoft en 2017) para una falla en el protocolo de archivos compartidos de Windows. En abril, un grupo llamado Shadow Brokers filtró herramientas atribuidas a la Agencia de Seguridad Nacional de Estados Unidos (NSA, *National Security Agency*), entre ellas un ataque que usaba esa falla, conocido como EternalBlue. El 12 de mayo de 2017, el gusano **WannaCry** lo usó para cifrar equipos en cientos de miles de computadores de unos 150 países, entre ellos los de hospitales del servicio de salud británico. Quienes no habían instalado el parche de marzo quedaron expuestos. La discusión que dejó es el dilema del doble uso a escala de Estado: ¿es legítimo que una agencia guarde fallas durante años sin avisar para poder espiar, sabiendo que alguien más puede encontrarlas o robarlas? Según la prensa, la NSA sí avisó a Microsoft cuando supo del robo de sus herramientas, y por eso el parche de marzo salió antes de la filtración de abril; lo que se discute es el tiempo que la falla estuvo guardada antes de ese aviso. Quienes lo defienden hablan de seguridad nacional y de procesos internos que sopesan cada caso; quienes lo critican, entre ellos Microsoft, de un riesgo que recae sobre todos los usuarios. No hay consenso, y el caso mantiene viva la pregunta de quién responde por el daño de un arma que se pierde.

*Diagrama: **Tres destinos de una vulnerabilidad.** En el centro, la falla descubierta. A la izquierda, reportarla al dueño: se corrige, los usuarios quedan protegidos y el pago es bajo o nulo. Al centro, venderla a un corredor legal: pago alto, uso por compradores que el vendedor no controla y falla sin corregir mientras tanto. A la derecha, el mercado negro: pago por delitos. Abajo, la pregunta que decide: ¿quedan protegidos los usuarios?* ([ver el diagrama](https://aaramirez.github.io/etica-de-la-computacion/10-seguridad-y-divulgacion.html#10-diagrama-4))

*Diagrama: **Del parche de marzo a WannaCry.** Línea del tiempo de 2017: 14 de marzo, Microsoft publica el parche MS17-010; abril, Shadow Brokers filtra herramientas atribuidas a la NSA, entre ellas EternalBlue; 12 de mayo, WannaCry usa esa falla para cifrar equipos en unos 150 países. Un punto marca dónde pudo haberse avisado antes (cuando la agencia conoció la falla) y otro dónde pudo haberse evitado el daño (instalar el parche entre marzo y mayo).* ([ver el diagrama](https://aaramirez.github.io/etica-de-la-computacion/10-seguridad-y-divulgacion.html#10-diagrama-5))

## Programas espía comerciales: el caso Pegasus

**Pegasus** es un programa espía (*spyware*) de la empresa israelí NSO Group (su nombre sale de las iniciales de sus fundadores, Niv, Shalev y Omri) que, una vez instalado en un teléfono, puede leer mensajes, activar el micrófono y la cámara y seguir la ubicación, sin que su dueño lo note. La empresa lo vende a gobiernos y dice que lo hace para combatir el terrorismo y el crimen grave, con revisión de sus clientes.

La historia pública empieza en agosto de 2016, cuando el laboratorio Citizen Lab (Universidad de Toronto) y la firma Lookout analizaron un mensaje de texto con un enlace que recibió Ahmed Mansoor, un defensor de derechos humanos de los Emiratos Árabes Unidos. Descubrieron que el enlace instalaba un programa que aprovechaba tres fallas desconocidas del iPhone, y Apple las corrigió. En julio de 2021, el «Proyecto Pegasus» (*Pegasus Project*), una investigación de la organización Forbidden Stories, Amnistía Internacional y 17 medios, analizó una lista filtrada de unos 50.000 números de teléfono y halló rastros del programa en teléfonos de periodistas, activistas y políticos. NSO negó que la lista fuera de personas vigiladas y dijo que su tecnología se usa contra criminales. En noviembre de 2021, el Departamento de Comercio de Estados Unidos incluyó a NSO en su lista de entidades, lo que limita sus compras de tecnología estadounidense. En un juicio iniciado por WhatsApp, un tribunal federal de California decidió en diciembre de 2024 que NSO violó las leyes de acceso a computadores, y en mayo de 2025 un jurado fijó 167 millones de dólares de daños punitivos. En octubre de 2025, la jueza Phyllis Hamilton dictó una orden permanente que prohíbe a NSO atacar a WhatsApp y redujo los daños punitivos a unos 4 millones de dólares (un tope de 9 a 1 sobre los 444.719 dólares compensatorios).

Hay argumentos de ambos lados, y vale la pena escucharlos. Quien defiende a la industria dice que una herramienta de interceptación legal ayuda a perseguir el terrorismo, que los gobiernos que la compran serían capaces de conseguir otra y que la empresa no controla cómo se usa. Quien la critica dice que vender una herramienta tan poderosa a gobiernos con malos antecedentes de derechos humanos hace a la empresa cómplice de lo que ocurre; que el mismo día cero que sirve para espiar a un criminal sirve para espiar a un periodista; y que mientras se usa, la falla queda sin parche para cientos de millones de personas. La pregunta ética no es si existe la vigilancia legal, sino quién decide a quién se vende, cómo se comprueba el uso y qué responsabilidad le queda al fabricante. Los efectos sobre la privacidad de quien es vigilado están en el [capítulo 6](https://aaramirez.github.io/etica-de-la-computacion/06-privacidad-y-vigilancia.html).

## *Ransomware*: ¿pagar o no pagar?

El **ransomware** (*ransomware*, «secuestro de datos») es un programa que cifra los archivos de una organización y pide un rescate a cambio de la clave. Hoy casi siempre es de «doble extorsión» (*double extortion*): además de cifrar, los atacantes roban los datos y amenazan con publicarlos, de modo que tener copias de seguridad ya no basta. La defensa técnica está en [Seguridad informática, capítulo 12](https://aaramirez.github.io/seguridad-informatica/12-deteccion-y-respuesta.html); aquí interesa la decisión.

En mayo de 2021, el grupo DarkSide infectó a Colonial Pipeline, el mayor oleoducto de combustible refinado de Estados Unidos, y la empresa detuvo preventivamente sus operaciones. Pagó el mismo día unos 75 bitcoins, unos 4,4 millones de dólares, para recibir la clave. En junio, el Departamento de Justicia anunció que había recuperado 63,7 de esos bitcoins siguiendo el rastro en la cadena de bloques; al cambio de ese día valían unos 2,3 millones de los 4,4 pagados, algo más de la mitad, porque el bitcoin había bajado. Se pagó para reabrir un servicio esencial, y parte del dinero se recuperó por otra vía: el caso sirve para los dos lados del argumento.

El debate se ordena así:

- **A favor de pagar**: puede haber vidas en juego (un hospital), no hay otra forma de recuperar datos sin copia y el daño de no pagar recae sobre inocentes (pacientes, empleados).
- **En contra de pagar**: financia al crimen y garantiza más ataques, no asegura que los datos se recuperen ni que no se publiquen y, en algunos países, puede ser ilegal si el destinatario está sancionado (la Oficina de Control de Activos Extranjeros de Estados Unidos (OFAC, *Office of Foreign Assets Control*), advirtió en 2020 y 2021 sobre ese riesgo), y algunos estados de ese país lo prohíben a entidades públicas.
- **Lo que casi todas las guías recomiendan**: no pagar, y hacerlo, si se paga, con asesoría legal y avisando a las autoridades. Son recomendaciones, no una ley universal.

Para el equipo que construye software, la ética del ransomware se decide *antes del ataque*: copias de seguridad que funcionen y se prueben, un plan de respuesta, y las decisiones que se toman en frío, cuando no hay presión de reloj, son mucho mejores que las que se toman con la producción caída.

*Diagrama: **Pagar o no pagar: las preguntas en orden.** 1) ¿Hay vidas o servicios esenciales en riesgo? Si sí, se activa el plan de emergencia y se avisa a las autoridades. 2) ¿Se puede restaurar desde copias sin pagar? Si sí, se restaura. 3) ¿Pagar es legal y el destinatario no está sancionado? Se consulta a asesoría legal. 4) ¿Los datos robados exponen a terceros? Pagar no asegura el borrado. 5) Se decide, se documenta quién decidió y por qué, y se avisa a los afectados y a los reguladores.* ([ver el diagrama](https://aaramirez.github.io/etica-de-la-computacion/10-seguridad-y-divulgacion.html#10-diagrama-6))

## La seguridad técnica está en Seguridad informática

Este capítulo trata de decisiones: a quién avisar, cuándo publicar, qué comprar, a quién vender, si pagar. El *cómo funcionan* las fallas y las defensas tiene su propio curso, [Seguridad informática](https://aaramirez.github.io/seguridad-informatica/): el IDOR en el [capítulo 7](https://aaramirez.github.io/seguridad-informatica/07-inyeccion-y-web.html), la cadena de suministro (donde cae la puerta trasera de xz) en el [capítulo 11](https://aaramirez.github.io/seguridad-informatica/11-cadena-de-suministro.html) y la respuesta a incidentes y ransomware en el [capítulo 12](https://aaramirez.github.io/seguridad-informatica/12-deteccion-y-respuesta.html). Las leyes de notificación de brechas están en [Protección de datos, capítulo 14](https://aaramirez.github.io/proteccion-de-datos/14-brechas-de-datos.html). Los dilemas de quien debe decir que no a su jefe están en el [capítulo 3, Ética profesional](https://aaramirez.github.io/etica-de-la-computacion/03-etica-profesional.html), y la lista de verificación de cómo documentar una decisión como esta, en el [capítulo 12](https://aaramirez.github.io/etica-de-la-computacion/12-caso-integrador.html).

El código de ética de la ACM (2018) toca este capítulo en varios puntos: evitar el daño (1.2), respetar la privacidad (1.6), «acceder a los recursos de cómputo y comunicación solo cuando se esté autorizado o cuando lo exija el bien público» (2.8) y, al encontrar un riesgo, informarlo a quien corresponda (2.5). El laboratorio te da la decisión completa.

> **Laboratorio interactivo: Encontraste una falla en Rápido Ejemplo: decide cada paso y mira qué pasa con los usuarios, contigo y con la confianza**
>
> Recorre cinco momentos: qué haces tras confirmar la falla, a quién avisas, qué incluye el reporte, qué haces si pasan 14 días sin respuesta y qué haces el día 90. En cada uno elige una opción: el laboratorio acumula tres medidas (días de exposición para los usuarios, riesgo para ti y confianza con la empresa), dibuja tu camino como un árbol de decisiones y, al final, te dice a qué práctica se parece tu camino y cómo lo ve cada marco. Aquí sí hay consenso profesional sobre el mejor camino; lo que ves es qué ganas y qué pierdes con los otros. Hay un botón «Reiniciar».
>
> Los días y los puntajes son de ejemplo para comparar caminos, no predicciones. La corrección depende de lo que hagas: con canal oficial y reporte claro se arregla hacia el día 45; los atajos la apuran a costa de exponer a los usuarios o de ponerte en riesgo.
>
> Se usa en la página: https://aaramirez.github.io/etica-de-la-computacion/10-seguridad-y-divulgacion.html#10-lab-1

Cuando termines, compara con el [capítulo 2](https://aaramirez.github.io/etica-de-la-computacion/02-marcos-eticos.html). El consecuencialista sumará los días de exposición de los usuarios y el riesgo de cada camino. El deontólogo preguntará si cumpliste los deberes de no acceder a lo que no es tuyo y de avisar a quien puede arreglarlo. La virtud pide prudencia (parar a tiempo), honestidad y valentía (avisar aunque la empresa sea tu competencia). El contractualista usa el velo: si no supieras si eres una usuaria de Rápido, un investigador o su dueño, ¿qué regla elegirías? Y el cuidado mira a la persona cuyo teléfono y dirección están en juego y a quien tendría que dar explicaciones.

## La idea clave

Divulgación coordinada: avisar al dueño, dar un plazo razonable y publicar para proteger a los usuarios. Lo que separa una prueba ética de un delito no es la técnica sino la autorización, el alcance y el daño; lo que separa una divulgación responsable de una imprudente es que cada paso tenga un destinatario, una fecha y un propósito de proteger. Las herramientas y las fallas tienen doble uso, el dinero puede convertir un aviso en un silencio comprado y la decisión de pagar o no un rescate se prepara antes del ataque. Y, aunque el mundo discute plazos, sí hay consenso en lo central: no tomar más datos de los necesarios, avisar al dueño por un canal que le llegue y no usar la falla como arma ni como chantaje.

## Pruébate

### Pruébate

- **¿Qué distingue a una prueba de seguridad ética de un ataque, si la técnica es la misma?**
  Respuesta: La autorización del dueño, el alcance acordado y el daño mínimo. La intención declarada («soy de sombrero blanco») no basta.
- **¿Qué es la divulgación coordinada y qué plazo usa Project Zero?**
  Respuesta: Avisar en privado al dueño, darle un plazo razonable para corregir y publicar para proteger a los usuarios. Project Zero publica a los 90 días del aviso, haya o no parche (hasta noviembre de 2026 daba 30 días más si el arreglo ya había salido, y su plazo baja a 60 días en 2027).
- **¿Por qué «ninguna divulgación» no es una solución segura?**
  Respuesta: Porque sin plazo ni publicación no hay presión para corregir, y los usuarios siguen en riesgo sin saberlo.
- **¿Qué es el puerto seguro y qué es `security.txt`?**
  Respuesta: El puerto seguro es la promesa de no denunciar a quien investigue de buena fe dentro de las reglas. `security.txt` es un archivo en `/.well-known/` que dice a quién y cómo avisar de una falla; no incluye por sí solo el puerto seguro.
- **¿Qué enseña el caso Uber sobre las recompensas?**
  Respuesta: Que son un pago por avisar, no por callar: Uber pagó 100.000 dólares por su programa para ocultar una brecha y su jefe de seguridad fue condenado en 2022 por encubrirla.
- **¿Por qué el dilema de EternalBlue es de doble uso?**
  Respuesta: Porque la misma falla sirve para espiar y para atacar: si una agencia la guarda durante años sin avisar, puede ser robada y usada contra todos, como ocurrió con WannaCry.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el «Proceso de Equidades de Vulnerabilidades» (*Vulnerabilities Equities Process*) de Estados Unidos y cómo decide si una falla se guarda o se avisa?
   Pista: busca «Vulnerabilities Equities Process charter 2017».
2. ¿Qué es un «día cero» de tipo *zero-click* y por qué es tan valioso?
   Pista: busca «zero-click exploit FORCEDENTRY».
3. ¿Qué campos debe llevar un reporte de vulnerabilidad y qué plazos de respuesta proponen las normas ISO/IEC 29147 y 30111 al fabricante?
   Pista: busca «ISO 29147 30111 vulnerability disclosure handling».
4. ¿Qué es la «ley de acceso no autorizado» de tu país y qué dice sobre la investigación de seguridad de buena fe?
   Pista: busca el nombre de tu ley de delitos informáticos más «acceso ilícito a sistemas».
5. ¿Cómo funciona el rastreo de una transacción de bitcoin que permitió recuperar parte del rescate de Colonial Pipeline?
   Pista: busca «blockchain analysis tracing ransomware payments».

## Para saber más

### Para saber más

- [Project Zero, política de divulgación de vulnerabilidades](https://googleprojectzero.blogspot.com/p/vulnerability-disclosure-policy.html) · el plazo de 90 días y sus razones, en inglés
- [RFC 9116, «A File Format to Aid in Security Vulnerability Disclosure»](https://www.rfc-editor.org/rfc/rfc9116) · el estándar de security.txt, en inglés
- [NCSC del Reino Unido, «Vulnerability reporting»](https://www.ncsc.gov.uk/information/vulnerability-reporting) · cómo funciona el proceso, en inglés
- [Meltdown y Spectre](https://meltdownattack.com/) · el sitio de los investigadores con el artículo y las preguntas frecuentes, en inglés
- [Citizen Lab, «The Million Dollar Dissident»](https://citizenlab.ca/2016/08/million-dollar-dissident-iphone-zero-day-nso-group-uae/) · el análisis de 2016 sobre Mansoor y Pegasus, en inglés
- [Forbidden Stories, «About the Pegasus Project»](https://forbiddenstories.org/about-the-pegasus-project/) · la investigación de 2021, en inglés
- [Departamento de Justicia de EE. UU., política de cargos bajo la CFAA (2022)](https://www.justice.gov/opa/pr/department-justice-announces-new-policy-charging-cases-under-computer-fraud-and-abuse-act) · investigación de buena fe, en inglés
- [Departamento de Justicia de EE. UU., recuperación del rescate de Colonial Pipeline](https://www.justice.gov/archives/opa/pr/department-justice-seizes-23-million-cryptocurrency-paid-ransomware-extortionists-darkside) · el comunicado oficial, en inglés
- [KCUR, «Gov. Parson escalates effort to prosecute reporter who found state security flaw»](https://www.kcur.org/politics-elections-and-government/2021-10-21/gov-parson-escalates-regrettable-effort-to-prosecute-reporter-who-found-state-security-flaw) · el caso de Misuri, en inglés
- [Código de ética de la ACM (2018)](https://ethics.acm.org/code-of-ethics/) · los principios 1.2, 1.6, 2.5 y 2.8
