# Ética y sociedad de la computación

> Marcos éticos aplicados, ética profesional, propiedad intelectual y licencias de software, privacidad y vigilancia, poder de las plataformas, trabajo y automatización, accesibilidad, divulgación de vulnerabilidades y sostenibilidad, con casos reales.

Autor: Alexander A. Ramírez M.. Licencia: CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es). Sitio: https://aaramirez.github.io/etica-de-la-computacion/

---

# Tabla de contenido

*Los 12 capítulos con sus secciones y sus laboratorios.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/etica-de-la-computacion/temario.html.

El material de Computación está en proceso de curado: puede tener errores.

## Parte 1 · Cómo razonar

Por qué la computación tiene dilemas propios y las herramientas para pensarlos con método.

### 01. Por qué la computación necesita ética

Casos en que el software hizo daño sin que nadie lo quisiera, y por qué la tecnología no es neutral.

- Therac-25 (1985-1987): una condición de carrera que mató pacientes
- El escándalo Horizon del correo británico: cuando se le cree al sistema y no a las personas
- Volkswagen (2015): código escrito para engañar a la prueba de emisiones
- Boeing 737 MAX: un sensor, un software y una decisión de negocio
- La tecnología no es neutral: los valores que quedan en el diseño
- Escala y opacidad: lo que hace distintos los dilemas del software
- La empresa del curso: una app de reparto con tres fundadores

**Laboratorios**

- La cadena del daño: en cada caso, ordena las decisiones que llevaron al desastre y marca dónde alguien pudo detenerlo

**La idea clave:** El software encarna decisiones: alguien las tomó, aunque nadie las haya escrito como decisiones.

### 02. Marcos éticos aplicados

Consecuencias, deberes, virtudes, contratos y cuidado: cinco lentes para mirar el mismo dilema.

- Ética, ley y costumbre: tres cosas distintas
- Consecuencialismo y utilitarismo: el mayor bien para el mayor número
- Deontología: deberes, derechos y la regla de Kant
- Ética de la virtud: qué haría un buen profesional
- Contractualismo y el velo de la ignorancia de Rawls
- Ética del cuidado y las relaciones
- Un método para analizar casos: hechos, partes afectadas, opciones, marcos y decisión

**Laboratorios**

- El mismo dilema, cinco lentes: elige una opción para la app de reparto y mira cómo la juzga cada marco
- El velo de la ignorancia: diseña la política de propinas sin saber si serás cliente, repartidor o restaurante, y mira el resultado al revelarse tu papel

**La idea clave:** Un buen argumento ético nombra a todos los afectados y resiste la mirada de más de un marco.

### 03. Ética profesional y códigos de conducta

Lo que la profesión se exige a sí misma, cuándo decir que no y qué pasa con quien denuncia.

- Qué es una profesión y qué le debe al público
- El código de ética de la ACM (2018) y el código de ingeniería de software de la IEEE-CS y la ACM
- Competencia, honestidad y no hacer daño
- Conflictos de interés y lealtades divididas
- Decir que no: plazos, presiones y fechas de lanzamiento
- Denunciar: canales internos, prensa y la protección de quien denuncia
- Responsabilidad cuando el software falla: quién responde

**Laboratorios**

- Escalera de escalamiento: tu jefe pide lanzar con una falla conocida; elige cada paso y mira las consecuencias para ti, el equipo y los usuarios
- Aplica el código de la ACM: marca qué principios toca cada uno de seis casos breves

**La idea clave:** La obligación con el público está por encima de la obligación con el empleador cuando hay riesgo de daño.

## Parte 2 · Lo que se crea y de quién es

Quién es dueño del software y bajo qué condiciones se comparte.

### 04. Propiedad intelectual y licencias de software

Derechos de autor, patentes, secretos y marcas aplicados al software, y las licencias libres y abiertas.

- Derechos de autor sobre el código: qué protegen y qué no
- Patentes de software y el debate sobre su existencia
- Secretos comerciales, marcas e ingeniería inversa
- Oracle contra Google (2021): ¿se puede proteger una API?
- Software libre y código abierto: la FSF, la OSI y sus diferencias
- Licencias permisivas (MIT, Apache, BSD) y con *copyleft* (GPL, AGPL), y su compatibilidad
- DRM y el derecho a modificar lo que compraste
- Los derechos de autor del entrenamiento de modelos están en IA responsable

**Laboratorios**

- Compatibilidad de licencias: combina dependencias de la app de reparto y mira bajo qué licencia puedes publicar el resultado, o si no puedes
- Permitido o no: decide si cada uno de ocho usos de un código ajeno respeta su licencia y compara con la explicación

**Prácticas**

- Lista las licencias de las dependencias de un proyecto propio con `npx license-checker` o `pip-licenses`. Qué observar: si alguna licencia con *copyleft* obliga a algo que no esperabas

**La idea clave:** Usar código ajeno es aceptar su licencia: se lee antes de depender de él.

### 05. El código abierto como bien común

Quién mantiene la infraestructura que todos usan, quién se beneficia y quién paga.

- La tragedia de los comunes y el software
- Heartbleed y OpenSSL (2014): dos personas sosteniendo la seguridad de la web
- left-pad (2016): once líneas que rompieron miles de proyectos
- Desgaste de los mantenedores y la puerta trasera de xz (2024)
- Empresas que usan sin devolver, cambios de licencia y bifurcaciones
- Financiar los comunes: fundaciones, patrocinios y fondos públicos
- Wikipedia, OpenStreetMap y los datos abiertos

**Laboratorios**

- El árbol de dependencias de la app de reparto: mira cuántos paquetes tienen un solo mantenedor y quién los financia

**Prácticas**

- Revisa en el repositorio público de una dependencia que uses el número de personas que contribuyeron en el último año. Qué observar: cuánto depende tu proyecto de unas pocas personas

**La idea clave:** La infraestructura compartida necesita quien la sostenga: usarla crea una obligación, aunque la licencia no la pida.

## Parte 3 · Personas y poder

Lo que el software le hace a la privacidad, al mercado, al trabajo y a quien queda fuera.

### 06. Privacidad y vigilancia

Por qué importa la privacidad aunque no tengas nada que esconder, y quién vigila a quién.

- Teorías de la privacidad: el derecho a estar solo y la integridad contextual de Nissenbaum
- «No tengo nada que esconder» y sus respuestas
- Metadatos: lo que dicen sin el contenido
- Vigilancia estatal: las revelaciones de Snowden (2013)
- Capitalismo de vigilancia: rastreo, perfiles y publicidad dirigida
- Las guerras del cifrado: ¿una puerta trasera solo para los buenos?
- Privacidad desde el diseño en la app de reparto (las leyes y su aplicación están en Protección de datos)

**Laboratorios**

- Lo que dicen los metadatos: un mes de pedidos de la app de reparto, sin contenido, y lo que se infiere de una persona
- Integridad contextual: el mismo dato en seis flujos distintos; decide cuáles violan las normas del contexto

**Prácticas**

- Abre las herramientas del navegador en un sitio de noticias que visites y mira la pestaña de red. Qué observar: cuántos dominios de terceros reciben una petición mientras lees

**La idea clave:** La privacidad depende del contexto: un dato apropiado en un flujo puede ser una violación en otro.

### 07. Plataformas, mercados y poder

Efectos de red, moderación de contenido, diseño manipulador y quién pone las reglas en Internet.

- Efectos de red y por qué el ganador se queda con casi todo
- La plataforma como intermediario y como competidor
- Moderación de contenido: escala, errores y libertad de expresión
- Responsabilidad de los intermediarios: la sección 230 y la Ley de Servicios Digitales europea
- Patrones oscuros y diseño persuasivo
- Competencia, interoperabilidad y portabilidad
- Los algoritmos de recomendación desde la equidad están en IA responsable

**Laboratorios**

- Efectos de red: simula dos apps de reparto que compiten y mira cuándo una se queda con todo el mercado
- Caza de patrones oscuros: recorre el flujo de cancelación de la suscripción de la app y marca cada truco

**La idea clave:** Quien diseña la plataforma diseña las reglas para todos los que dependen de ella.

### 08. Trabajo, automatización y economía de plataformas

Qué pasa con el trabajo cuando el software lo coordina, lo mide o lo reemplaza.

- De los luditas a hoy: la historia de la automatización y el empleo
- Qué tareas se automatizan y qué empleos cambian
- Trabajo por plataforma: repartidores, conductores y trabajadores independientes
- Gestión por algoritmo: asignar, calificar y desactivar
- Vigilancia laboral y teletrabajo
- El trabajo invisible detrás del software: etiquetado, moderación y soporte
- Respuestas: regulación, sindicatos digitales y diseño con los trabajadores

**Laboratorios**

- El tablero del repartidor: cambia las reglas de asignación y de tarifa de la app y mira el ingreso por hora y la carga de cada repartidor

**La idea clave:** Cuando un algoritmo administra personas, sus reglas son condiciones de trabajo y deben poder explicarse y discutirse.

### 09. Accesibilidad, inclusión y brecha digital

Quién queda fuera del software y por qué incluirlo es una obligación, no un extra.

- La brecha digital: acceso, habilidades y uso
- El modelo social de la discapacidad
- Diseño universal y la curva de la acera
- Idioma, alfabetización, conectividad y dispositivos viejos
- Accesibilidad como derecho: la ley y los casos judiciales
- Cuando lo digital es la única puerta: trámites, bancos y salud
- Diseñar e implementar la accesibilidad está en Interacción humano-computador y en Páginas web

**Laboratorios**

- La app de reparto con otros ojos: recórrela con baja visión, solo con teclado, con un lector de pantalla y con una conexión lenta, y mira dónde se queda cada persona

**La idea clave:** Diseñar para los extremos mejora el producto para todos.

## Parte 4 · Riesgos y responsabilidades

Las decisiones sobre seguridad y sobre el planeta, y el informe que une todo el curso.

### 10. Seguridad, hacking y divulgación responsable

Cuándo atacar un sistema es ético, qué hacer con una vulnerabilidad encontrada y el dilema del doble uso.

- Ética del hacking: autorización, alcance y las leyes de acceso no autorizado
- Divulgación coordinada, completa o ninguna: el debate
- Recompensas por fallas y puerto seguro para investigadores
- Herramientas de doble uso y el mercado de vulnerabilidades
- Programas espía comerciales: el caso Pegasus
- *Ransomware*: ¿pagar o no pagar?
- La seguridad técnica está en Seguridad informática

**Laboratorios**

- Encontraste una falla en la app de reparto de la competencia: decide cada paso (reportar, a quién, cuándo publicar) y mira las consecuencias de cada camino

**La idea clave:** Divulgación coordinada: avisar al dueño, dar un plazo razonable y publicar para proteger a los usuarios.

### 11. Sostenibilidad: energía, materiales y residuos

La huella física de lo digital, de la mina al vertedero, y lo que puede hacer quien escribe software.

- La nube tiene peso: energía y agua de los centros de datos
- Minerales, cadenas de suministro y condiciones de trabajo
- Residuos electrónicos y a dónde van
- Obsolescencia programada y el derecho a reparar
- Software eficiente: el costo de cada consulta, cada imagen y cada actualización
- Medir la huella de carbono de un servicio

**Laboratorios**

- La huella de la app de reparto: cambia la región de la nube, el tamaño de las imágenes y la frecuencia de rastreo GPS, y mira la energía y las emisiones por pedido

**La idea clave:** Lo digital es material: cada decisión de diseño tiene un costo en energía y en recursos.

### 12. Caso integrador: el informe ético de la app de reparto

Aplicar todo el curso a una decisión de lanzamiento real de la empresa ficticia.

- La decisión: lanzar el rastreo continuo de repartidores y clientes
- Partes afectadas y sus intereses
- Privacidad, trabajo, accesibilidad, seguridad y sostenibilidad, uno por uno
- Opciones y su análisis con los marcos del curso
- La recomendación y cómo defenderla ante la dirección
- Llevar el método a tu propio trabajo

**Laboratorios**

- Arma el informe ético paso a paso: cada respuesta cambia los riesgos señalados y la recomendación final

**La idea clave:** Una decisión ética se documenta: quién gana, quién pierde, qué se consideró y por qué se eligió.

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

---

# Propiedad intelectual y licencias de software

*Antes de una ronda de inversión, Adriana Castillo, la directora de tecnología de Reparto Ejemplo, pide un inventario de lo que la app usa y de bajo qué condiciones. El inventario trae una sorpresa: el generador de recibos en PDF del servidor usa Ghostscript, que se distribuye bajo una licencia de red (la AGPL-3.0, *GNU Affero General Public License*, licencia pública general Affero de GNU), y la app de repartidores incluye una biblioteca de códigos de barras bajo GPL-3.0 (*GNU General Public License*, licencia pública general de GNU). Nadie las eligió pensando en la licencia; alguien las instaló porque funcionaban. Este capítulo explica qué protege la ley sobre el código, por qué se puede compartir y bajo qué condiciones, y cómo leer una licencia antes de depender de ella.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/etica-de-la-computacion/04-propiedad-intelectual-y-licencias.html.

El material de Computación está en proceso de curado: puede tener errores.

## Derechos de autor sobre el código: qué protegen y qué no

El [capítulo 3](https://aaramirez.github.io/etica-de-la-computacion/03-etica-profesional.html) incluyó entre los principios de la ACM (*Association for Computing Machinery*, asociación de maquinaria computacional) el 1.5: respetar el trabajo necesario para producir ideas, programas y obras. Este capítulo es esa idea con un nombre jurídico, la **propiedad intelectual** (*intellectual property*), y sus consecuencias para quien escribe y usa software. Hay cuatro instrumentos, cada uno con su lógica, que el software usa a la vez.

> **Imagínalo así.** Piensa en un libro de cocina. La **receta** (qué se hace y en qué orden) la puede usar cualquiera: nadie es dueño de «dorar la cebolla antes de agregar el arroz». Lo que sí tiene dueño es el **texto** con que esa autora la cuenta, y la fotografía del plato. Cocinar su receta es libre; fotocopiar su libro, no. El software funciona igual: la idea de «dividir una cuenta entre amigos» es de todos; el texto de tu programa que la implementa es tuyo.

Los **derechos de autor** (*copyright*) protegen **obras originales**, y en casi todo el mundo el programa de computador se trata como una **obra literaria**: lo dicen dos tratados posteriores al Convenio de Berna (1886), que es la base de esos derechos pero no menciona el software: el acuerdo ADPIC (*TRIPS*, aspectos de los derechos de propiedad intelectual relacionados con el comercio) de la Organización Mundial del Comercio (artículo 10.1, 1994) y el Tratado sobre Derecho de Autor de la OMPI (*WIPO*, Organización Mundial de la Propiedad Intelectual; artículo 4, 1996) protegen los programas como obras literarias en el sentido de Berna. Tres rasgos importan:

- **Nacen solos.** Al escribir y fijar el código ya tienes los derechos; no hace falta registro ni el símbolo ©. Registrarlos ayuda a probarlos y, en algunos países, a reclamar.
- **Protegen la expresión, no la idea.** La ley de Estados Unidos (17 U.S.C. §102(b)) excluye de la protección «cualquier idea, procedimiento, proceso, sistema, método de operación, concepto o principio». La Directiva europea 2009/24/CE sobre programas de computador dice lo mismo: protege la expresión de un programa en cualquier forma, no las ideas y principios que subyacen a cualquiera de sus elementos. Por eso cualquiera puede escribir otro programa que haga lo mismo, mientras no copie el texto.
- **Duran décadas.** El mínimo de Berna es la vida de la autora más 50 años; Estados Unidos y la Unión Europea usan 70. Para obras hechas por empresas, plazos propios.

Una consecuencia directa: el pago al repartidor de Reparto Ejemplo (1,80 USD base más 0,45 USD por kilómetro) es una **idea** que nadie puede monopolizar con derechos de autor; las 40 líneas que la calculan en el servidor son **expresión**, y copiarlas sin permiso sí infringe. En medio hay zonas grises: cuando una forma de escribir algo es la única razonable (la doctrina de la **fusión**, *merger*) o es la que impone el entorno (*scènes à faire*, en francés, «escenas obligadas»), tampoco se protege.

*Diagrama: **Idea y expresión.** De izquierda a derecha, qué tan protegible es cada cosa por derechos de autor. A la izquierda, lo que nadie puede monopolizar: la idea (dividir una cuenta), el algoritmo, el método de pago al repartidor, los formatos de archivo y los lenguajes de programación (la Corte de Justicia de la Unión Europea lo confirmó en el caso SAS Institute contra World Programming, 2012). Al centro, la zona gris: interfaces y nombres de funciones. A la derecha, lo que sí protege: el texto del código fuente y objeto, la documentación y los elementos gráficos.* ([ver el diagrama](https://aaramirez.github.io/etica-de-la-computacion/04-propiedad-intelectual-y-licencias.html#04-diagrama-1))

La licencia entra ahí. Si el código es tuyo, nadie más puede copiarlo, modificarlo ni distribuirlo sin tu permiso, y el permiso es una **licencia** (*license*): un contrato en que defines qué pueden hacer otros y bajo qué condiciones. Sin licencia, el valor por omisión es «todos los derechos reservados»: GitHub lo dice así en su documentación, sin licencia las leyes de derechos de autor aplican por defecto, es decir, que nadie puede reproducir, distribuir ni crear obras derivadas de tu código. Es el error más común de quien comparte código en internet: creer que «público» quiere decir «libre».

## Patentes de software y el debate sobre su existencia

Una **patente** (*patent*) da a quien la obtiene el derecho exclusivo, por unos 20 años desde la solicitud, de impedir que otros fabriquen, usen o vendan una **invención**. A diferencia del derecho de autor, no nace sola: se solicita, la examina una oficina y se concede si la invención es nueva, implica una actividad inventiva (no obvia) y tiene aplicación industrial. A cambio, la solicitud se publica y la invención queda descrita para todos.

El software pone a prueba esa lógica. ¿Un método de ordenar números es una invención o una operación matemática? Los sistemas jurídicos responden de modos distintos:

- **Estados Unidos** no excluye el software por principio, pero la Corte Suprema ha ido fijando límites: las ideas abstractas no son patentables. En *Alice Corp. contra CLS Bank* (2014), la Corte, por unanimidad, dijo que implementar una idea abstracta (la liquidación con intermediario) en un computador genérico no la vuelve patentable, y fijó una prueba de dos pasos que desde entonces anuló muchas patentes de software.
- **Europa** excluye por texto los «programas de ordenador *como tales*» (Convenio sobre la Patente Europea, artículo 52). En la práctica se conceden patentes de invenciones con efecto técnico que usan software. En 2005, el Parlamento Europeo rechazó una directiva que habría armonizado la patentabilidad de las «invenciones implementadas en ordenador»: 648 votos a favor de rechazarla, 14 en contra y 18 abstenciones.
- **Otros países de la región** tienen reglas propias, a menudo con exclusiones parecidas a las europeas.

El debate es de fondo. Quienes defienden las patentes de software dicen que financian la investigación y protegen a las pequeñas empresas. Quienes se oponen dicen que el software se construye sobre ideas ajenas, que las patentes de «obviedades» sirven a las empresas que solo las usan para demandar, los llamados **troles de patentes** (*patent trolls*), y que el derecho de autor ya protege lo que merece protección. Ambas posiciones tienen argumentos serios; tu empresa debe saber en qué jurisdicción opera.

La práctica para un equipo es sobria: pregunta a la persona abogada de la empresa antes de lanzar algo cuya novedad sea técnica y valiosa, no copies un método descrito en una patente vigente y recuerda que una patente solo vale en el país donde se concedió.

## Secretos comerciales, marcas e ingeniería inversa

Un **secreto comercial** (*trade secret*) es información valiosa precisamente porque no se conoce y que su dueño protege con medidas razonables. No hay registro ni plazo: dura mientras siga secreta. El algoritmo con que Reparto Ejemplo asigna pedidos a repartidores, que ninguna patente cubre y ningún derecho de autor impide reimplementar, vale porque no es público. Su protección es contractual y práctica: confidencialidad y control de acceso. La ley castiga el robo (Directiva 2016/943 en la Unión Europea; Ley de Secretos Comerciales de 2016 en Estados Unidos), pero no impide que otra empresa llegue sola al mismo resultado.

Aquí aparece la **ingeniería inversa** (*reverse engineering*): estudiar un producto terminado, por ejemplo desensamblar un programa, para entender cómo funciona. En general es lícita cuando se obtuvo el producto legítimamente, pero los contratos pueden restringirla y las leyes que protegen las medidas tecnológicas (ver más abajo) añaden límites. Dos reglas lo ilustran. En Estados Unidos, en *Sega contra Accolade* (1992), un tribunal de apelaciones concluyó que desensamblar código para acceder a lo necesario para hacer juegos compatibles puede ser uso justo. En la Unión Europea, la Directiva de programas de computador (artículo 6) permite la **descompilación** (*decompilation*) cuando es indispensable para lograr la **interoperabilidad** (*interoperability*, que dos programas trabajen juntos) con otro programa, y con límites: no para competir copiando.

La **marca** (*trademark*) protege otra cosa: lo que distingue a un producto en el mercado, su nombre, su logo, un eslogan. Su fin no es premiar un esfuerzo creativo sino evitar la confusión de quien compra. Importa al software libre más de lo que parece: el código de Firefox se puede copiar y modificar, pero la marca «Firefox» y su logo tienen política propia, y por eso existen versiones del navegador que cambiaron de nombre al modificarlo. «Reparto Ejemplo» es una marca de la empresa; quien copie su código libre bajo una licencia permisiva no puede por eso llamar a su app igual.

*Diagrama: **Cuatro instrumentos, cuatro lógicas.** Una tabla con una columna por instrumento: derechos de autor, patentes, secretos comerciales y marcas. En las filas: qué protege, cómo se obtiene, cuánto dura y un ejemplo de la app de Reparto Ejemplo. El software suele usar los cuatro a la vez: el código está protegido por derechos de autor; un método técnico, quizá por una patente; el algoritmo de asignación, como secreto; y el nombre, como marca.* ([ver el diagrama](https://aaramirez.github.io/etica-de-la-computacion/04-propiedad-intelectual-y-licencias.html#04-diagrama-2))

## Oracle contra Google (2021): ¿se puede proteger una API?

Una **API** (*Application Programming Interface*, interfaz de programación de aplicaciones) es el conjunto de nombres, formas y reglas con que un programa pide cosas a otro: el nombre de una función, los datos que recibe y lo que devuelve. Cuando la app de repartidores llama a la función que calcula una ruta, usa una API. La pregunta jurídica es si esa **interfaz**, aparte de la **implementación** que hace el trabajo, tiene derechos de autor.

El caso más famoso de la historia del software lo planteó así. Cuando Google construyó Android, quiso que los millones de programadores que conocían el lenguaje Java pudieran escribir aplicaciones sin aprender otra cosa. Para ello copió unas 11.500 líneas de la **declaración** de la API de Java SE, propiedad de Oracle: nombres, firmas y organización de paquetes y clases, no el código que hace el trabajo, que escribió por su cuenta. Oracle demandó en 2010. En 2012 un juez federal consideró que la API no era protegible; en 2014 el tribunal de apelaciones especializado en patentes lo revocó (sí es protegible); en 2016 un jurado concluyó que había uso justo; en 2018 el tribunal de apelaciones lo revocó de nuevo.

*Diagrama: **Once años de litigio.** Una línea de tiempo de 2010 a 2021 con los seis hitos: la demanda de Oracle (2010), la sentencia de primera instancia, a favor de Google (2012), la revocación (2014), el veredicto del jurado, uso justo (2016), la segunda revocación (2018) y el fallo de la Corte Suprema (5 de abril de 2021), que da la razón a Google por seis votos contra dos. Cada flecha lleva quién gana ese tramo.* ([ver el diagrama](https://aaramirez.github.io/etica-de-la-computacion/04-propiedad-intelectual-y-licencias.html#04-diagrama-3))

El 5 de abril de 2021 la Corte Suprema de Estados Unidos resolvió, por seis votos contra dos, que lo hecho por Google fue **uso justo** (*fair use*, la doctrina que permite ciertos usos de obras protegidas sin permiso, juzgados caso por caso). Ponderó que el código copiado era unas 11.500 líneas de unos 2,86 millones de líneas de toda la API (el 0,4 %), que Google lo había reutilizado para que los programadores aplicaran lo que ya sabían, y que el propósito era crear una plataforma nueva. Lo que **no** hizo la Corte fue decidir si las API tienen derechos de autor: lo dio por supuesto «para efectos del argumento» y resolvió por el uso justo. La opinión de la mayoría fue de Breyer; los jueces Thomas y Alito disintieron, y Barrett no participó.

Para quien escribe software, el caso deja tres cosas. La interoperabilidad tiene peso: reimplementar una interfaz para que programas existentes sigan funcionando fue un propósito que la Corte consideró favorable. El resultado fue un fallo sobre **hechos** concretos (cantidad, propósito, efecto en el mercado de Oracle) y no una regla general; lo seguro es que una API pública no es un campo libre para copiar. Y la disputa duró más de diez años: lo que para un equipo pequeño sería un riesgo existencial fue, para dos empresas enormes, un costo de litigio. Nada de lo anterior es asesoría legal; sirve para saber qué preguntar.

## Software libre y código abierto: la FSF, la OSI y sus diferencias

Las licencias que siguen nacen de una experiencia concreta. En los años setenta, el software venía con el código y se compartía entre quienes lo usaban; con la llegada del software propietario, se empezó a vender solo el ejecutable con prohibición de copiarlo. En 1983 Richard Stallman, programador del laboratorio de inteligencia artificial del MIT (*Massachusetts Institute of Technology*), anunció el proyecto **GNU** («GNU no es Unix», un juego de palabras recursivo) para escribir un sistema operativo hecho solo de software que los usuarios pudieran estudiar y compartir, y en 1985 fundó la **FSF** (*Free Software Foundation*, Fundación para el Software Libre). La FSF define el **software libre** (*free software*, libre como en «libertad», no «gratis») por **cuatro libertades**: ejecutarlo para cualquier propósito (libertad 0), estudiar cómo funciona y cambiarlo, lo que exige el código fuente (1), redistribuir copias (2) y distribuir copias de tus versiones modificadas (3).

En 1998, tras la decisión de Netscape de publicar el código de su navegador, un grupo de personas (entre ellas Bruce Perens y Eric Raymond) acuñó el término **código abierto** (*open source*) y fundó la **OSI** (*Open Source Initiative*, Iniciativa por el Código Abierto). Quisieron presentar la idea a las empresas con argumentos prácticos, calidad y colaboración, y no con la bandera ética de la libertad. La OSI mantiene la **Definición de Código Abierto** (*Open Source Definition*, OSD), una lista de diez criterios (redistribución libre, código fuente incluido, obras derivadas permitidas, sin discriminación de personas o de usos, entre otros) y aprueba las licencias que los cumplen.

Las dos definiciones coinciden en casi todas las licencias concretas, y el consenso técnico es que casi todo el software libre es código abierto y viceversa. La diferencia es de énfasis: para la FSF, la libertad del usuario es el valor central y tiene una dimensión moral; para la OSI, el desarrollo abierto es una metodología con ventajas prácticas. Una frase de uso común las junta: **FOSS** o **FLOSS** (*free/libre and open source software*, software libre y de código abierto), útil cuando no importa la diferencia. Lo que ni una ni otra significan es «gratis» ni «sin dueño»: el autor conserva sus derechos de autor y concede por licencia lo que decide conceder.

### Práctica (en el navegador): Compara tres licencias en `choosealicense.com`

Entra en `https://choosealicense.com/appendix/`, que lista las licencias más usadas con sus permisos, condiciones y limitaciones, y abre MIT, Apache-2.0 y GPL-3.0. Luego abre `https://spdx.org/licenses/` y busca el **identificador SPDX** (*Software Package Data Exchange*) de cada una: es el código corto, como `MIT` o `Apache-2.0`, que los repositorios y las herramientas usan para nombrar una licencia sin ambigüedad.

1. Para cada licencia anota qué **permite** (uso comercial, modificar, distribuir, uso de patentes) y qué **exige** (aviso de licencia, divulgar el código fuente, indicar cambios).
2. Busca el identificador SPDX de la AGPL-3.0 y de la licencia BSD (*Berkeley Software Distribution*, distribución de software de Berkeley, la universidad donde nació) de dos cláusulas.
3. Abre el repositorio de una biblioteca que uses y localiza su archivo `LICENSE`: ¿coincide su texto con el identificador SPDX que declara?

**Qué observar:** MIT y Apache-2.0 exigen conservar el aviso, y la segunda añade una concesión explícita de patentes y la obligación de indicar los cambios; la GPL-3.0 añade que, si distribuyes el programa, quienes lo reciban deben poder obtener el código fuente bajo la misma licencia. Los identificadores son `MIT`, `Apache-2.0`, `GPL-3.0-only` (o `GPL-3.0-or-later`), `AGPL-3.0-only` (o `-or-later`) y `BSD-2-Clause`. En el repositorio verás el texto que da nombre a la licencia: es lo que vale, no el nombre que le pone un README.

## Licencias permisivas (MIT, Apache, BSD) y con *copyleft* (GPL, AGPL), y su compatibilidad

Las licencias libres y abiertas se ordenan por lo que **exigen a cambio** de conceder los permisos. Las **permisivas** (*permissive*) piden poco: conservar el aviso de derechos de autor y el texto de la licencia. Las de ***copyleft*** («izquierdo de autor», un juego con *copyright*) usan los derechos de autor para exigir que **las obras derivadas** se compartan con las mismas libertades. El copyleft es un candado puesto al revés: en lugar de impedir que otros usen la obra, impide que otros la vuelvan cerrada.

Esto sucede en la mezcla de código de Reparto Ejemplo. Estas son las dependencias del inventario de Adriana, con su licencia verificada en el repositorio de cada proyecto:

| Dependencia | Para qué se usa | Licencia | Tipo |
|---|---|---|---|
| `react` | La interfaz web (panel de restaurantes y app de clientes) | MIT | Permisiva |
| `leaflet` | Los mapas del seguimiento del pedido | BSD-2-Clause | Permisiva |
| `express` | El servidor de la API en Node.js | MIT | Permisiva |
| Apache Kafka | La mensajería entre servicios | Apache-2.0 | Permisiva, con patentes |
| PostgreSQL | La base de datos de pedidos y pagos | Licencia PostgreSQL | Permisiva |
| `osrm-backend` | El cálculo de rutas | BSD-2-Clause | Permisiva |
| Ghostscript | Genera en el servidor los recibos en PDF | AGPL-3.0 (o licencia comercial de Artifex) | Copyleft de red |
| Una biblioteca de lectura de códigos de barras | Dentro de la app móvil de repartidores | GPL-3.0 | Copyleft fuerte |

Las seis primeras piden conservar avisos, y Kafka, una de las seis, añade tres cosas bajo Apache-2.0. Debes incluir el aviso de licencia y el archivo `NOTICE` (los avisos de atribución que el proyecto pide conservar) e indicar los cambios que hagas. La licencia no te da permiso de usar las marcas del autor. Y recibes una concesión expresa de las **patentes** que el autor tenga sobre lo licenciado. Las dos últimas filas son otra cosa.

*Diagrama: **El espectro de las licencias.** Cuatro familias de izquierda a derecha según lo que exigen: dominio público y permisivas (avisar), de copyleft débil como la LGPL (*Lesser GPL*, GPL menor) y la MPL (*Mozilla Public License*, licencia pública de Mozilla) (compartir los cambios hechos a la biblioteca o al archivo), de copyleft fuerte como la GPL (compartir todo el programa derivado cuando se distribuye) y de copyleft de red como la AGPL (también cuando se ofrece como servicio). Debajo de cada familia, las dependencias de Reparto Ejemplo que le corresponden.* ([ver el diagrama](https://aaramirez.github.io/etica-de-la-computacion/04-propiedad-intelectual-y-licencias.html#04-diagrama-4))

**GPL.** Si distribuyes un programa que la contiene o se une a él formando una obra derivada, debes ofrecer el código fuente de **todo** el programa a quienes lo reciban, bajo la misma licencia, con sus cuatro libertades. «Distribuir» es entregar copias: una app en una tienda lo es, y el choque es conocido: en 2011 el reproductor VLC, bajo GPL, salió de la App Store de Apple tras la queja de uno de sus desarrolladores por el conflicto entre la licencia y las condiciones de la tienda. Por eso la biblioteca de códigos de barras GPL-3.0 dentro de la app de repartidores obliga: o se publica la app bajo GPL-3.0, o se saca esa biblioteca, o se la reemplaza por otra de licencia permisiva, o se pide una licencia comercial al titular, si la ofrece. Ejecutar un programa GPL en tu propio servidor, sin entregarlo a nadie, no obliga a publicar nada: la GPL se activa al distribuir. La GPL-3.0 (2007) añadió, entre otras cosas, una cláusula contra la «tivoización»: quien venda un aparato de consumo con software GPL debe dar los medios para instalar versiones modificadas.

**AGPL (2007).** Es la GPL con una cláusula para el mundo del servicio en red. Su sección 13 dice que, si modificas el programa, tu versión debe ofrecer a **todos los usuarios que interactúan con ella por la red** la oportunidad de obtener el código fuente correspondiente. Un servicio web puede ser usado por millones sin que nadie reciba una copia, y la GPL no se activaría; la AGPL cierra ese hueco para el software que se modifica. Ghostscript, en la ruta de generación de recibos del backend de Reparto Ejemplo, es el caso: ofrecido por Artifex bajo AGPL-3.0 o con una licencia comercial. Si se invoca sin modificar como programa aparte desde el servidor, el resto del código no queda cubierto por la AGPL; si se enlaza como biblioteca dentro del mismo programa, o si se modifica y se ofrece por la red, las obligaciones crecen. La frontera entre «programa aparte» y «parte del mismo programa» la define el uso: es lo que la FSF discute con ejemplos, los tribunales no la han resuelto de manera uniforme, y es el tipo de duda que tu equipo jurídico debería responder y no tu intuición.

La **compatibilidad** es la pregunta de si dos códigos con licencias distintas pueden unirse en un mismo programa y qué licencia lleva el resultado. Las reglas básicas, con la salvedad de que cada caso concreto exige leer las licencias y, si el riesgo es alto, consultar:

- Lo **permisivo** (MIT, BSD, PostgreSQL) cabe dentro de casi todo, y el resultado puede ser propietario, con los avisos.
- **Apache-2.0** cabe dentro de la GPL-3.0 y la AGPL-3.0; la FSF y la Fundación Apache lo dicen así. No cabe en la GPL-2.0-only (una versión anterior): la FSF la considera incompatible por las cláusulas de patentes y de indemnización de Apache.
- **GPL-3.0** y **AGPL-3.0** pueden combinarse entre sí (la sección 13 de cada una lo permite), y el resultado lleva los términos de ambas en la parte que le corresponde.
- Una obra con **GPL o AGPL enlazada** no puede publicarse como propietaria. Tu propio código puede seguir bajo MIT o Apache (son compatibles), pero el conjunto que distribuyes debe ir bajo GPL-3.0 (o AGPL-3.0): así lo exige el copyleft.

*Diagrama: **Quién cabe dentro de quién.** Flechas dirigidas «puede incluirse en» entre las licencias: de MIT y BSD hacia Apache-2.0, de Apache-2.0 a GPL-3.0 y de GPL-3.0 a AGPL-3.0. Un nodo aparte, «Propietaria», recibe flechas solo de las permisivas. GPL-2.0-only queda separada: no recibe a Apache-2.0. La figura se lee de las licencias que menos exigen a las que más.* ([ver el diagrama](https://aaramirez.github.io/etica-de-la-computacion/04-propiedad-intelectual-y-licencias.html#04-diagrama-5))

Una forma práctica de ordenarlo es una secuencia de preguntas: ¿tiene licencia? Si no, no se puede usar. Si la tiene, ¿es permisiva o de copyleft? ¿Lo distribuyes o lo ofreces por la red? ¿Va dentro de tu programa o aparte? Cada respuesta cierra un camino o agrega una obligación.

*Diagrama: **¿Puedo usar este código?** Un árbol de decisión de cuatro preguntas. Sin licencia: no, se pide permiso o se elige otro. Con licencia permisiva: sí, conservando avisos. Con copyleft: depende de si lo distribuyes o lo ofreces como servicio y de si va dentro de tu programa o aparte. Cada hoja termina en una acción: avisar, publicar el conjunto bajo la misma licencia, ofrecer el código modificado, o no obligar a nada.* ([ver el diagrama](https://aaramirez.github.io/etica-de-la-computacion/04-propiedad-intelectual-y-licencias.html#04-diagrama-6))

> **Laboratorio interactivo: Compatibilidad de licencias: combina las dependencias de Reparto Ejemplo**
>
> Marca qué dependencias incluyes, cómo se integran (dentro de tu programa o como programa aparte) y bajo qué licencia quieres publicar el resultado. El laboratorio calcula la licencia mínima que arrastra tu mezcla, te dice si puedes publicar bajo la que elegiste o por qué no, y lista las obligaciones de cada dependencia. Prueba con Ghostscript enlazada, con Ghostscript aparte y con la biblioteca de barras GPL-3.0 en la app y en tu servidor.
>
> Es un modelo simplificado de las reglas generales (distribución, enlace y servicio en red) para razonar, no asesoría legal. Qué cuenta como «programa aparte» depende de cómo se comuniquen los componentes y es discutido; ante la duda, se consulta a una persona abogada o se elige una dependencia permisiva.
>
> Se usa en la página: https://aaramirez.github.io/etica-de-la-computacion/04-propiedad-intelectual-y-licencias.html#04-lab-1

### Práctica (en la terminal): Lista las licencias de las dependencias de un proyecto

Necesitas Node.js y `npm` (para `license-checker`) o Python 3 (para `pip-licenses`). Hazlo en una carpeta de prueba, no en un proyecto con datos sensibles: es solo lectura. Si tienes un proyecto propio, úsalo; si no, crea uno con dos paquetes populares.

```
mkdir prueba-licencias
cd prueba-licencias
npm init -y
npm install express leaflet
npx license-checker --summary
npx license-checker --csv
```

Si trabajas en Python, hazlo dentro de un entorno virtual:

```
# Windows (PowerShell)
python -m venv venv
venv\Scripts\pip install pip-licenses requests
venv\Scripts\pip-licenses --order=license --format=markdown

# macOS y Linux
python3 -m venv venv
venv/bin/pip install pip-licenses requests
venv/bin/pip-licenses --order=license --format=markdown
```

1. Mira el resumen: ¿cuántas licencias distintas hay y cuál domina?
2. Busca en la lista cualquier licencia que no sea MIT, BSD, ISC (*Internet Systems Consortium*, una licencia permisiva muy corta) o Apache.
3. Para cualquier paquete con una licencia que no reconozcas, busca su identificador en `https://spdx.org/licenses/` y lee qué exige.

**Qué observar:** con `express` y `leaflet`, el resumen muestra entre 60 y 70 entradas, casi todas MIT, con unas pocas ISC, BSD-2-Clause y BSD-3-Clause (el número exacto cambia con las versiones). En el entorno de Python con `requests` aparece una de **copyleft débil**: `certifi` bajo **MPL-2.0**, que exige compartir los cambios hechos a *sus* archivos pero no obliga a publicar tu programa. Ninguna lectura rápida del nombre lo revela: por eso se mira la lista antes de depender.

## DRM y el derecho a modificar lo que compraste

Hasta aquí, quien tiene el código está del lado del autor. Pero hay un lado B: cuando compras un producto con software dentro (un teléfono, un tractor, un lector de libros), ¿puedes repararlo, modificarlo o abrirlo? Las **medidas tecnológicas de protección** o **DRM** (*Digital Rights Management*, gestión de derechos digitales) son candados técnicos (cifrado, firmas, bloqueos de región) que limitan lo que puedes hacer con una obra o un dispositivo. En Estados Unidos, la sección 1201 de la ley **DMCA** (*Digital Millennium Copyright Act*, 1998) prohíbe **eludirlos** aunque el fin sea legítimo, y cada tres años la Oficina de Derechos de Autor concede **exenciones** limitadas (por ejemplo, para reparar ciertos aparatos). La Unión Europea tiene una prohibición parecida en su directiva de 2001 sobre derecho de autor en la sociedad de la información, con excepciones propias.

Lo que está en juego es la idea de **propiedad**. Cuando «compras» un libro electrónico, a menudo compras una licencia revocable. En julio de 2009, Amazon borró de los lectores Kindle de sus clientes, de forma remota, copias de *1984* y *Rebelión en la granja* de George Orwell, porque la empresa que las había subido a su tienda no tenía los derechos, y reembolsó el precio. Su fundador y director ejecutivo, Jeff Bezos, pidió disculpas por una solución «estúpida, irreflexiva y dolorosamente alejada de nuestros principios». Una demanda terminó en un acuerdo en el que Amazon prometió no retirar libros de los aparatos de manera unilateral en el futuro. Lo que vale como enseñanza no es la anécdota: es que un candado que el proveedor controla permite que el producto cambie después de comprarlo.

Hay respuestas. El **derecho a reparar** (*right to repair*) es el conjunto de leyes que obligan a los fabricantes a ofrecer piezas, manuales y herramientas, y a no impedir con candados de software que otros reparen. La Directiva (UE) 2024/1799 sobre la reparación de bienes, adoptada en junio de 2024, obliga a los Estados a aplicarla a partir del 31 de julio de 2026 e impone a los fabricantes reparar productos de varias categorías. Las licencias libres son la otra respuesta: la GPL-3.0 incluye la cláusula de instalación que se mencionó, y quien compra un aparato con software GPL puede exigir lo necesario para instalar su propia versión. Para quien construye, la pregunta práctica es una decisión de diseño: ¿el producto se puede reparar, actualizar o dejar funcionando si la empresa desaparece? El [capítulo 11](https://aaramirez.github.io/etica-de-la-computacion/11-sostenibilidad.html) retoma el derecho a reparar desde el costo ambiental, y el [capítulo 5](https://aaramirez.github.io/etica-de-la-computacion/05-comunes-digitales.html) trata de lo que ocurre cuando las licencias cambian.

## Los derechos de autor del entrenamiento de modelos están en IA responsable

La pregunta de si entrenar un modelo con obras protegidas es uso permitido, y quién es autor de lo que genera un modelo, es de otro curso y no se desarrolla aquí. Está en el capítulo [Derechos de autor](https://aaramirez.github.io/ia-responsable/04-derechos-de-autor.html) de IA responsable.

> **Laboratorio interactivo: Permitido o no: ocho usos de un código ajeno**
>
> Para cada uno de ocho usos de un código con licencia, decide si respeta la licencia. Al revisar, el laboratorio muestra qué dice la licencia y por qué. Aquí hay consenso: las licencias son contratos con condiciones claras, y un uso o las cumple o no las cumple.
>
> Cada caso supone que el código viene de un proyecto real con la licencia indicada, en su versión estándar, y que no tienes un acuerdo aparte con el titular. Las licencias son contratos con condiciones claras, y por eso aquí hay respuesta; qué cuenta como «programa aparte» o «obra derivada» en casos de frontera es discutible y no se pregunta.
>
> Se usa en la página: https://aaramirez.github.io/etica-de-la-computacion/04-propiedad-intelectual-y-licencias.html#04-lab-2

> **Un caso real.** **Artifex contra Hancom (2016-2017).** Artifex Software, la empresa que desarrolla Ghostscript, ofrece el programa bajo AGPL o con una licencia comercial de pago. En 2016 demandó en California a Hancom, una empresa surcoreana, por incorporar Ghostscript en su procesador de textos sin comprar la licencia comercial y sin cumplir la AGPL: según la demanda, no avisó a los usuarios ni distribuyó el código fuente. Hancom pidió que se desestimara el caso; en 2017, la magistrada Jacqueline Scott Corley lo rechazó y consideró suficientemente alegado que existía un contrato: quien usa el programa sin obtener una licencia comercial acepta los términos de la AGPL. Las partes llegaron después a un acuerdo confidencial, de modo que no hay una sentencia de fondo; pero el auto se cita desde entonces como señal de que las licencias libres se hacen cumplir ante un tribunal, también como contratos. Lección: la licencia es un compromiso que alguien en la empresa debe conocer antes de enviar el producto.

> **En la práctica.** **Dónde vive esto hoy.** Los equipos llevan un inventario de licencias dentro del proceso de desarrollo. Las herramientas comunes son `license-checker` y `pip-licenses`, escáneres de composición de software (como FOSSA, Black Duck o Snyk, ejemplos del mercado) y la lista de materiales de software o **SBOM** (*Software Bill of Materials*), que usa formatos como SPDX y CycloneDX (de OWASP, *Open Worldwide Application Security Project*). En los repositorios, los archivos llevan la cabecera `SPDX-License-Identifier: MIT`, y la especificación **REUSE** (*reutilizar*) de la Free Software Foundation Europe ayuda a que cada archivo declare su licencia y su autor. Los proyectos que reciben contribuciones piden un **DCO** (*Developer Certificate of Origin*, certificado de origen) o un **CLA** (*Contributor License Agreement*, acuerdo de licencia de contribuyente) para saber de quién es cada línea. Y las empresas que dependen del código abierto tienen una oficina de programas de código abierto (*Open Source Program Office*, OSPO) que fija la política: qué licencias se aceptan, quién aprueba una excepción.

## La idea clave

El derecho de autor protege la expresión del código y no la idea, las patentes son discutidas, el secreto protege lo que no se publica, y la marca protege el nombre. Casi todo el software que se comparte lo hace por licencia: las permisivas piden avisos, el copyleft pide compartir lo derivado, la AGPL lo extiende al servicio en red, y mezclarlas tiene reglas de compatibilidad que se deben verificar, porque el código ajeno no es una piedra sino un contrato. Lo que compras con software dentro depende de tu licencia y de los candados que te pongan. Usar código ajeno es aceptar su licencia: se lee antes de depender de él.

## Pruébate

### Pruébate

- **¿Por qué el método de pago al repartidor (1,80 USD más 0,45 USD por km) no se protege con derechos de autor pero su código sí?**
  Respuesta: Los derechos de autor protegen la expresión (el texto del código), no las ideas, métodos o procesos; cualquiera puede implementar el mismo método con su propio código.
- **Un repositorio público no tiene archivo de licencia. ¿Puedes copiar su código en tu producto?**
  Respuesta: No: sin licencia aplican los derechos de autor por omisión y nadie puede reproducir, distribuir ni crear obras derivadas sin permiso. Se pide permiso o se elige otra biblioteca.
- **¿Qué decidió la Corte Suprema de Estados Unidos en Google contra Oracle (2021)?**
  Respuesta: Que copiar unas 11.500 líneas de declaración de la API de Java fue uso justo, por seis votos contra dos. No decidió si las API tienen derechos de autor: lo dio por supuesto para efectos del argumento.
- **¿Qué obliga la sección 13 de la AGPL-3.0 y en qué se diferencia de la GPL?**
  Respuesta: Si modificas el programa, debes ofrecer el código fuente de tu versión a todos los usuarios que interactúan con ella por la red; la GPL solo se activa al distribuir copias.
- **La app de repartidores incluye una biblioteca GPL-3.0 y se publica en una tienda de aplicaciones. ¿Qué opciones tiene el equipo?**
  Respuesta: Publicar toda la app bajo GPL-3.0 con su código fuente, reemplazar la biblioteca por una de licencia permisiva, sacarla de la app (por ejemplo, mover esa función al servidor), o conseguir una licencia comercial.
- **¿Qué diferencia hay entre software libre y código abierto?**
  Respuesta: Casi ninguna en las licencias que aprueban; es de énfasis: la FSF habla de libertad del usuario (cuatro libertades) y la OSI de una metodología de desarrollo, con la Definición de Código Abierto.
- **¿Por qué se dice que Apache-2.0 es compatible con GPL-3.0 pero no con GPL-2.0-only?**
  Respuesta: La FSF considera que las cláusulas de patentes y de indemnización de Apache son restricciones adicionales que la GPL-2.0 no permite; la GPL-3.0 las acepta.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. La Corte ponderó la cantidad copiada, el propósito y el efecto en el mercado de Oracle. ¿Cuál es el cuarto factor del uso justo y cómo se ponderan entre sí?
   Pista: busca «fair use four factors 17 U.S.C. 107».
2. ¿Qué es la «excepción de classpath» (*classpath exception*) y por qué se añade a la GPL en proyectos como OpenJDK?
   Pista: busca «GPL classpath exception».
3. ¿En qué se diferencian las licencias Creative Commons CC BY y CC BY-SA, y por qué se usan para documentación y datos más que para código?
   Pista: busca «Creative Commons BY vs BY-SA software».
4. En la práctica, ¿qué debe hacer una persona que contribuye a un proyecto con DCO y qué en uno con CLA?
   Pista: busca «DCO Signed-off-by git commit -s» y «CLA assistant».
5. ¿Qué son los «derechos morales» del autor y por qué no se pueden ceder en muchos países de la región?
   Pista: busca «moral rights droit moral Berne artículo 6bis».

## Para saber más

### Para saber más

- [Google LLC v. Oracle America, Inc., 593 U.S. ___ (2021)](https://www.law.cornell.edu/supremecourt/text/18-956) · el texto del fallo de la Corte Suprema, en inglés
- [Alice Corp. v. CLS Bank International (2014)](https://www.law.cornell.edu/supremecourt/text/13-298) · el fallo que fijó la prueba de dos pasos para patentes de software, en inglés
- [Fundación Apache, «Apache License v2.0 and GPL Compatibility»](https://www.apache.org/licenses/GPL-compatibility.html) · por qué Apache-2.0 cabe en GPL-3.0 y no al revés, en inglés
- [choosealicense.com](https://choosealicense.com/) · guía de GitHub para entender y elegir licencias, en inglés
- [SPDX, lista de licencias](https://spdx.org/licenses/) · los identificadores de licencias que usan las herramientas, en inglés
- [Open Source Initiative, la Definición de Código Abierto](https://opensource.org/osd) · los diez criterios, en inglés
- [Ghostscript, licencias](https://ghostscript.com/licensing/) · las opciones AGPL y comercial que ofrece Artifex, en inglés

---

# El código abierto como bien común

*La app web de Reparto Ejemplo declara 48 dependencias; al instalarlas, el equipo descubre que son 1.240 paquetes, y que 410 de ellos los sostiene una sola persona. Nadie decidió depender de esas personas: ocurrió una instalación tras otra. Este capítulo cuenta tres casos reales en que la infraestructura compartida falló (Heartbleed, left-pad y xz), mira lo que dicen de quién la mantiene y quién la paga, y deja una pregunta incómoda: si usar es gratis, ¿qué se le debe a quien lo sostiene?*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/etica-de-la-computacion/05-comunes-digitales.html.

El material de Computación está en proceso de curado: puede tener errores.

## La tragedia de los comunes y el software

En el capítulo 4 aprendiste bajo qué licencia puedes usar el código de otras personas. Una licencia dice qué *puedes* hacer; no dice qué le *debes* a quien lo escribió. Este capítulo trata de esa segunda pregunta, y empieza con una imagen de 1968.

> **Imagínalo así.** Un pastizal abierto a todo un pueblo. Cada pastor piensa: «una vaca más mía rinde mucho y el daño al pasto se reparte entre todos». Todos razonan igual, el pasto se acaba y nadie lo quiso. El software abierto invierte la escena con un giro: usar una biblioteca **no la gasta** (copiarla no le quita nada a nadie), pero sí gasta algo que no se ve, el tiempo y la atención de quienes la mantienen. Cada empresa piensa «alguien más lo cuidará», y ese alguien suele ser una persona sin sueldo.

El ecólogo Garrett Hardin llamó a esto la **tragedia de los comunes** (*tragedy of the commons*) en un artículo de *Science* de 1968. Un **bien común** (*commons*) es un recurso que muchos pueden usar y que nadie posee del todo. La economía lo describe con dos preguntas: ¿es **rival** (*rival*: si yo lo uso, queda menos para ti)? y ¿es **excluible** (*excludable*: se puede impedir que alguien lo use)? Un pastizal es rival y difícil de excluir; una biblioteca de software abierta no es rival (todos pueden copiarla) ni excluible (su licencia lo prohíbe). Ese tipo de recurso, el **bien público** (*public good*), tiene un problema clásico: el **polizón** (*free rider*), quien se beneficia sin contribuir, porque contribuir es un costo individual y el beneficio es de todos.

Hardin proponía como salidas la privatización o el control del Estado. La economista Elinor Ostrom, Nobel de Economía en 2009, demostró con décadas de estudio de pastos, bosques y sistemas de riego que hay una tercera: comunidades que se organizan con **reglas claras** (quién usa, cuánto y cómo), **vigilancia entre pares**, **sanciones graduadas** y **gestión local**. Muchas comunidades de software abierto funcionan así. Lo que no logran siempre es que quienes usan el código desde fuera de la comunidad, miles de empresas que nunca escriben un mensaje, se sientan parte de ella.

*Diagrama: **El pasto común, en versión digital.** Una biblioteca abierta la usan muchas empresas y personas; cada una gana valor y supone que otra cuidará la biblioteca. Quienes la mantienen son pocos y reciben cada vez más peticiones sin pago. El resultado es desgaste, mantenimiento atrasado y, a veces, una falla grave o un traspaso a manos desconocidas, que vuelve a perjudicar a todos los que usan. Abajo, las tres salidas de Ostrom.* ([ver el diagrama](https://aaramirez.github.io/etica-de-la-computacion/05-comunes-digitales.html#05-diagrama-1))

La app de **Reparto Ejemplo** vive de esos comunes. Su web usa `react` (MIT), `leaflet` (BSD-2-Clause) y `express` (MIT); en el servidor, Apache Kafka, PostgreSQL y `osrm-backend` (rutas); y todo sobre sistemas operativos, compiladores y bibliotecas de cifrado que nadie en la empresa escribió. Tú, que entras como desarrolladora al equipo, haces una pregunta sencilla: «¿de quién depende todo esto?». La respuesta del capítulo es que depende de más personas de las que se imagina, y de menos de las que debería.

### Práctica (en la terminal): Mide cuántos paquetes entran cuando instalas uno solo

Necesitas Node.js con `npm` (comprueba con `node --version`). Crearás una carpeta de prueba, instalarás `express` (una de las dependencias de la app de reparto) y mirarás lo que llegó. Todo es de solo lectura sobre paquetes públicos; borra la carpeta cuando termines.

```
mkdir prueba-dependencias
cd prueba-dependencias
npm init -y
npm install express
npm ls --all
npm fund
npm view express maintainers
```

1. Anota cuántos paquetes dice `npm install` que agregó y compara con el único que pediste.
2. En `npm ls --all` busca un paquete que no conozcas y míralo en `https://www.npmjs.com/package/` seguido de su nombre.
3. Mira cuántos de los paquetes que pide `npm fund` tienen una página de patrocinio y cuántos nombres de mantenedores muestra `npm view`.

**Qué observar:** pediste un paquete y llegaron alrededor de sesenta (el número cambia con la fecha, porque las versiones cambian). Cada uno es una persona o un equipo con licencia, con un historial y con un futuro incierto. `npm fund` muestra que solo una parte de ellos pide dinero de forma visible: es la punta del problema del capítulo, que el lab 05-1 amplía a las 1.240 dependencias de Reparto Ejemplo.

## Heartbleed y OpenSSL (2014): dos personas sosteniendo la seguridad de la web

Casi todo lo que haces en Internet con candado (un banco, un correo, un pedido de comida) usa **TLS** (*Transport Layer Security*, seguridad de la capa de transporte, el protocolo que cifra la conexión). Y gran parte de los servidores lo implementaban con **OpenSSL** (una biblioteca de cifrado de código abierto). El cifrado en sí se explica en [Protección de datos](https://aaramirez.github.io/proteccion-de-datos/03-que-es-cifrar.html); aquí interesa quién mantenía el programa.

En marzo de 2012 se incorporó a OpenSSL (versión 1.0.1) la extensión **Heartbeat** (*latido*): una forma de que cliente y servidor comprobaran que la conexión seguía viva, enviándose un mensaje y su eco. El código que la implementaba tenía un error de memoria: no comprobaba si la longitud que el mensaje *decía* tener coincidía con la que *tenía*. Un cliente podía mandar un mensaje de un byte y declarar que medía 64 KB, y el servidor respondía con 64 KB leídos de su memoria, lo que hubiera allí. Podían ser contraseñas, cookies de sesión o incluso las **claves privadas** del servidor. El error recibió el identificador **CVE-2014-0160** (*Common Vulnerabilities and Exposures*, el catálogo público de vulnerabilidades) y el nombre comercial Heartbleed.

*Diagrama: **Heartbleed: un latido de 1 byte que pide 64 KB.** De arriba abajo corre el tiempo. En el paso ①, el cliente envía un mensaje de latido que trae 1 byte pero declara 64 KB. En el ②, el servidor no comprueba que el largo declarado coincida con el recibido. En el ③, responde con 64 KB: el byte del cliente más lo que hubiera en su memoria. En el ④, el cliente lee contraseñas, cookies de sesión o claves privadas, y puede repetir la petición. Abajo, la corrección de la versión 1.0.1g.* ([ver el diagrama](https://aaramirez.github.io/etica-de-la-computacion/05-comunes-digitales.html#05-diagrama-7))

La cronología es corta. El investigador Neel Mehta, de Google, avisó en privado al proyecto el 1 de abril de 2014, y por su cuenta la firma finlandesa Codenomicon lo había encontrado el 3 de abril. El 7 de abril se hizo público junto con la versión corregida (1.0.1g). Los primeros recuentos estimaron que cerca del 17 % de los servidores web seguros, unos 500.000, eran vulnerables, y miles tardaron semanas en actualizarse.

Lo que importa para este capítulo es lo que se supo después sobre cómo se sostenía el proyecto. Las «dos personas» del título eran dos Steve: Stephen Henson, el único integrante del equipo que trabajaba en OpenSSL a tiempo completo, y Steve Marquess, presidente de la fundación del proyecto, que gestionaba los contratos y pedía públicamente más financiamiento. El resto eran voluntarios con otros empleos. Sus responsables explicaron que las donaciones eran del orden de unos 2.000 USD al año; uno de ellos, Ben Laurie, lo describió como un proyecto «completamente sin financiamiento». El error mismo lo había escrito un voluntario externo, y lo había revisado una sola persona, Henson. Es el cuadro del pastor y su vaca: el mundo entero dependía de esa revisión.

Las reacciones muestran los dos lados. Hubo quien culpó al código (OpenSSL tenía fama de difícil de leer, y de ese descontento nació LibreSSL, la bifurcación del proyecto OpenBSD, y más tarde BoringSSL, de Google). Hubo quien culpó a las empresas que, durante años, usaron OpenSSL sin pagarle. Ambas cosas son ciertas, y la segunda dio lugar a algo nuevo: el 24 de abril de 2014 la Linux Foundation anunció la **Core Infrastructure Initiative** (iniciativa para la infraestructura crítica), un fondo de varias empresas para sostener proyectos así, con OpenSSL como primer candidato. No es un final feliz de forma automática: la pregunta que quedó es por qué hizo falta un desastre para financiar lo que ya era evidente.

> **Un caso real.** **Un error pequeño en un proyecto sin presupuesto.** Heartbleed no fue obra de nadie con mala intención: fue una comprobación de límites que faltó en código que escribió un voluntario y revisó una persona. Lo que lo hizo grave fue la escala (cientos de miles de servidores usaban la biblioteca) y la falta de revisión (el proyecto no tenía quién pudiera dedicarle más). Distintas partes lo cuentan distinto: para unos es un problema de calidad del código en C, para otros de financiamiento, y para los usuarios, de cuánto confiaban sin saberlo. El estudio técnico de cómo se explota y se corrige está en [Seguridad informática](https://aaramirez.github.io/seguridad-informatica/11-cadena-de-suministro.html).

## left-pad (2016): once líneas que rompieron miles de proyectos

Si Heartbleed fue una falla de memoria, el siguiente caso es casi cómico por lo pequeño. **npm** es el registro público donde la comunidad de JavaScript publica sus paquetes; con `npm install` se bajan los que un proyecto declara en su **manifiesto** (*manifest*, el archivo `package.json` que lista las dependencias). Una **dependencia transitiva** (*transitive dependency*) es la dependencia de una dependencia: nadie la eligió, pero llega con las otras.

El 22 de marzo de 2016, Azer Koçulu, un programador independiente, retiró de npm sus 273 paquetes. Había un conflicto de fondo: una empresa de mensajería, Kik, tenía una marca llamada «Kik» y reclamó el nombre de uno de sus paquetes pequeños, también llamado `kik`. Koçulu se negó; npm, que arbitró, le dio el nombre a la empresa. Koçulu, molesto, dijo que ya no quería ser parte de npm y retiró todo, incluido `left-pad`: una función de **once líneas** que rellena un texto a la izquierda con espacios o ceros (alinear números, por ejemplo).

Miles de proyectos que dependían de `left-pad` de forma transitiva dejaron de compilar, entre ellos herramientas muy usadas como Babel y Webpack, de las que dependen a su vez aplicaciones de empresas conocidas. En unas dos horas npm restauró manualmente la versión desde una copia de seguridad, y cambió su política: un paquete ya no se puede retirar pasadas 24 horas si otros dependen de él. Los mantenedores de Babel y de otros proyectos lanzaron correcciones que quitaban la dependencia.

El caso se discutió sobre todo como un debate de diseño: ¿es razonable que haya paquetes de once líneas y que un ecosistema dependa de cientos de ellos? Los críticos dicen que es fragilidad; los defensores, que reutilizar es justo lo que se busca. Pero el debate ético está en otro lado. Koçulu tenía derecho a retirar lo suyo (la licencia se lo permitía), la empresa tenía derecho a defender su marca, npm tenía derecho a arbitrar, y quienes dependían de `left-pad` no habían pactado nada con nadie. **Ninguna de las partes violó una regla escrita, y aun así miles de proyectos fallaron.** Es lo que pasa en los comunes: las reglas están pensadas para cada actor y no para el conjunto.

*Diagrama: **La cadena de dependencias de la app (cifras simuladas).** Arriba la app web; debajo, 48 dependencias directas, las que el equipo escribió en el manifiesto; debajo, los niveles de dependencias transitivas, hasta 1.240 paquetes en total. De ellos, 410 (33 %) tienen un solo mantenedor activo y 31 reciben algún financiamiento. Una falla en un paquete profundo sube por la cadena y llega a la app sin avisar.* ([ver el diagrama](https://aaramirez.github.io/etica-de-la-computacion/05-comunes-digitales.html#05-diagrama-2))

Esa cadena es la de Reparto Ejemplo, y por eso el capítulo la simula. La app web depende directamente de 48 paquetes; con todos los transitivos, de **1.240**. Si un paquete en lo más hondo del árbol desaparece, o cambia de dueño, o publica una versión con algo escondido, nadie del equipo lo verá hasta que la compilación falle, o hasta que no falle y el problema esté dentro. Una nota sobre la ley: lo que un proyecto abierto *no* promete (la mayoría de las licencias dice «tal cual, sin garantía») significa que cuando falla no hay a quién reclamar.

Otro episodio del mismo tipo, más reciente: en enero de 2022, el autor de las bibliotecas `colors` y `faker` publicó versiones con ciclos infinitos o vacías, en protesta, según dijo, porque empresas que las usaban no las financiaban. Aquí el daño no fue un accidente sino una decisión de quien mantenía. Ver caso por caso qué se debe al autor y qué a los usuarios es un buen ejercicio para los cinco marcos.

## Desgaste de los mantenedores y la puerta trasera de xz (2024)

La palabra de esta sección es **desgaste** (*burnout*): cansancio profundo de quien trabaja mucho, sin apoyo ni reconocimiento. En el software abierto, el desgaste tiene una forma típica. Alguien escribe algo útil por gusto; el proyecto crece; llegan miles de reportes, peticiones y exigencias («¿cuándo sale la versión nueva?»); el trabajo se vuelve una obligación sin sueldo y sin descanso. Un dato inquietante lo resume: se llama **factor autobús** (*bus factor*) al número de personas que tendrían que ser atropelladas por un autobús para que un proyecto quede sin quien lo entienda. En muchos proyectos esenciales vale 1.

El caso que lo muestra con más crudeza es **xz**. **XZ Utils** es un programa y una biblioteca (`liblzma`) de compresión de datos, presente en casi todas las distribuciones de Linux. Su mantenedor desde hacía años, Lasse Collin, trabajaba solo. En 2022, desde cuentas nuevas, aparecieron mensajes en la lista de correo exigiendo que publicara más rápido y sumara a otra persona; Collin respondió, públicamente, que su capacidad estaba limitada por problemas de salud mental de largo plazo y que era un proyecto de pasatiempo sin pago. Una cuenta llamada **Jia Tan** llevaba desde octubre de 2021 enviando parches útiles, y en 2022 y 2023 fue ganando permisos hasta publicar versiones por sí misma.

El 24 de febrero y el 9 de marzo de 2024 se publicaron las versiones 5.6.0 y 5.6.1, que escondían una **puerta trasera** (*backdoor*: acceso secreto a un sistema). El código malicioso estaba disfrazado de archivos de prueba y lo activaba el script de compilación, de modo que no aparecía en el código fuente que alguien leyera a simple vista. Al compilarse en ciertas distribuciones, `liblzma` quedaba enlazada con el servidor de acceso remoto `sshd` (SSH, *Secure Shell*), y un atacante que tuviera una clave privada específica podría ejecutar órdenes en la máquina sin contraseña.

Lo descubrió Andres Freund, un ingeniero que trabajaba en el sistema PostgreSQL y que probaba una distribución de desarrollo de Debian: notó que las conexiones por SSH gastaban más procesador y tardaban unos cientos de milisegundos de más. Lo reportó en privado el 28 de marzo y lo publicó el 29 de marzo de 2024. El defecto recibió el identificador **CVE-2024-3094** y la calificación máxima, **CVSS** 10 (*Common Vulnerability Scoring System*, escala de 0 a 10 de gravedad). Casi ninguna distribución estable había alcanzado esas versiones, y por eso no hubo un desastre de escala mundial.

*Diagrama: **Tres casos, tres maneras de fallar un bien común.** Heartbleed (abril de 2014): una falta de comprobación en un proyecto con un solo desarrollador de tiempo completo. left-pad (marzo de 2016): un autor retira 273 paquetes y, con ellos, una pieza de 11 líneas de la que dependían miles de compilaciones. xz (marzo de 2024): una cuenta gana confianza durante unos dos años y deja una puerta trasera. En los tres, quien lo sostenía era una persona o muy pocas.* ([ver el diagrama](https://aaramirez.github.io/etica-de-la-computacion/05-comunes-digitales.html#05-diagrama-3))

La lección técnica y la ética son distintas. Técnicamente, fue una **ingeniería social** (*social engineering*: manipular a personas, no máquinas, para lograr acceso) a largo plazo, paciente y bien planeada. Éticamente, la pregunta es qué había alrededor del mantenedor: un proyecto crítico para millones de sistemas se sostenía en una persona agotada que aceptó ayuda de quien se ofreció a dársela. **No se sabe con certeza quién estaba detrás de Jia Tan**; hay hipótesis, pero ninguna confirmada con una fuente pública, y el curso no las da por hechas. Lo verificable es la cadena de decisiones y los puntos donde pudo detenerse:

*Diagrama: **La cadena del ataque a xz y dónde pudo detenerse.** Un solo mantenedor bajo presión pública; una cuenta nueva que contribuye parches útiles durante más de un año; permisos de mantenedor en 2023; las versiones 5.6.0 y 5.6.1 con código malicioso en archivos de prueba, activado en la compilación; las distribuciones en desarrollo la empaquetan; alguien nota el retraso y avisa. Debajo de cada paso, un punto de control: más mantenedores, revisión de nuevos mantenedores, revisión del script de compilación, compilaciones reproducibles (*reproducible builds*: compilar el mismo código y obtener siempre el mismo programa, byte a byte), esperar antes de adoptar versiones recientes y medir tiempos en las pruebas continuas.* ([ver el diagrama](https://aaramirez.github.io/etica-de-la-computacion/05-comunes-digitales.html#05-diagrama-4))

Para tu trabajo en Reparto Ejemplo, lo práctico no es la culpa de nadie sino la lista de controles: fijar las versiones (y esperar unos días antes de adoptar una recién publicada), registrar de dónde viene cada dependencia, mirar si el proyecto tiene más de un mantenedor y, para los críticos, mirar quién publica y cómo. Cómo se analizan en detalle las cadenas de suministro (la lista de materiales de software o SBOM, *Software Bill of Materials*; las firmas; las compilaciones reproducibles) está en [Seguridad informática](https://aaramirez.github.io/seguridad-informatica/11-cadena-de-suministro.html), y cómo se divulga una falla de este tipo en el capítulo 10, [Seguridad, hacking y divulgación responsable](https://aaramirez.github.io/etica-de-la-computacion/10-seguridad-y-divulgacion.html).

### Práctica (en la terminal): Cuenta cuántas personas sostienen una dependencia

Necesitas `git` (comprueba con `git --version`). Clonarás solo el historial (sin los archivos) de `left-pad`, que es público y chico, y pedirás cuántas personas han hecho commits en el último año y en toda su historia. Cambia la dirección por la de una dependencia que uses de verdad.

```
git clone --filter=blob:none --no-checkout https://github.com/left-pad/left-pad.git left-pad
cd left-pad
git shortlog -sn --since=1.year.ago HEAD
git shortlog -sn HEAD
git log -1 --format=%ad
```

1. La primera lista cuenta commits por persona en el último año; la segunda, en toda la historia.
2. Anota la fecha del último commit.
3. Repite con una dependencia directa de uno de tus proyectos (la dirección está en su `package.json` o en su página de npm).

**Qué observar:** `left-pad` no tiene ningún commit en el último año, y en toda su historia pocas personas pusieron la mayor parte de los cambios. Eso no es un defecto: es un paquete terminado. Pero muestra qué dato mirar (cuánta gente, cuán reciente) y qué *no* dice: un proyecto con una sola persona activa puede estar sano o a punto de cerrar.

## Empresas que usan sin devolver, cambios de licencia y bifurcaciones

Hasta aquí el problema era de pocas personas sin recursos. Hay un segundo, el contrario: **empresas con recursos que construyen un negocio sobre el trabajo de otras**. Y un tercero, cuando la empresa que creó el proyecto siente que otras gigantes se llevan lo que ella sembró.

La reacción de varias empresas fue **cambiar la licencia** de un proyecto que antes era abierto, para impedir que otras lo ofrecieran como servicio. Se ven en casos públicos (cada uno con su versión de lo ocurrido):

- **Elastic** (Elasticsearch y Kibana): en enero de 2021 pasó de la licencia Apache 2.0 a una doble licencia, la SSPL (*Server Side Public License*, que obliga a quien ofrece el programa como servicio a publicar también el código de su plataforma) y la Elastic License, que restringen ofrecer el producto como servicio. Amazon respondió con una **bifurcación** (*fork*, una copia del código que sigue su propio camino) llamada OpenSearch. En 2024 Elastic volvió a ofrecer una opción abierta (la AGPL, *Affero General Public License*).
- **HashiCorp** (Terraform): en agosto de 2023 cambió a la BSL (*Business Source License*, licencia de fuente empresarial), que deja leer y usar el código pero prohíbe ofrecerlo como producto competidor, y pasados unos años (hasta cuatro) se convierte en una licencia abierta; no es abierta según la OSI (*Open Source Initiative*). La respuesta fue la bifurcación **OpenTofu**, bajo la Linux Foundation.
- **Redis**: en marzo de 2024 pasó a las licencias RSALv2 (*Redis Source Available License*, que permite usar y modificar el código pero no venderlo como servicio gestionado) y SSPL, y la comunidad y la Linux Foundation lanzaron la bifurcación **Valkey**. En mayo de 2025 Redis añadió la AGPL a su versión 8.

Se les llama **fuente disponible** (*source-available*): puedes leer el código, pero la licencia limita usos y por eso no cumple la definición de código abierto de la OSI (ver [capítulo 4](https://aaramirez.github.io/etica-de-la-computacion/04-propiedad-intelectual-y-licencias.html)). Las partes tienen argumentos que merecen respeto. La empresa creadora dice: «invertimos años y nos ven como un recurso; las nubes ganan con nuestro trabajo». Las nubes y la comunidad dicen: «ustedes eligieron una licencia abierta y la gente construyó sobre esa promesa». Hay un punto en que ambas coinciden: la licencia sola no resuelve la reciprocidad.

*Diagrama: **Cambio de licencia y bifurcación: el ciclo, con casos reales.** Un proyecto abierto se vuelve popular; otras empresas lo ofrecen como servicio y la creadora siente que no recibe nada; la creadora cambia la licencia; la comunidad bifurca la última versión abierta y la mantiene bajo una fundación; a veces, la creadora regresa a una licencia abierta. Elastic, HashiCorp y Redis recorrieron este camino entre 2021 y 2025.* ([ver el diagrama](https://aaramirez.github.io/etica-de-la-computacion/05-comunes-digitales.html#05-diagrama-5))

Un caso que no tiene que ver con licencias: en diciembre de 2021 la falla Log4Shell en la biblioteca de registros Apache Log4j afectó a millones de sistemas y obligó a un pequeño equipo de voluntarios a trabajar contra el reloj. Otra vez, un uso gigantesco sobre un soporte diminuto.

**¿Se le debe algo a quien mantiene un proyecto abierto?** Con los marcos del capítulo [2, Marcos éticos aplicados](https://aaramirez.github.io/etica-de-la-computacion/02-marcos-eticos.html) se obtienen cinco respuestas que se complementan:

| Marco | Qué dice sobre aportar a lo que se usa |
|---|---|
| Consecuencias | Si cae un paquete crítico, el daño lo sufren los usuarios de la app; aportar es un seguro barato frente a un daño grande. |
| Deberes | Una regla universal «usar sin aportar nunca» destruiría lo que se usa: no puede quererse para todos. Hay un deber de reciprocidad. |
| Virtud | La gratitud y la justicia piden devolver; quien usa sin devolver, aunque no viole nada, no es ejemplo de ninguna. |
| Contrato | Detrás del velo de la ignorancia, nadie sabe si será quien usa o quien mantiene: elegiría una regla que no deje a los mantenedores sin apoyo. |
| Cuidado | Las dependencias son relaciones entre personas: quien depende cuida a quien lo sostiene, sobre todo si es frágil. |

Ninguna de las cinco dice cuánto ni a quién. Eso es una decisión, y es la de la siguiente sección.

## Financiar los comunes: fundaciones, patrocinios y fondos públicos

Hay cuatro caminos, que ninguno resuelve solo el problema:

- **Fundaciones y consorcios**: la Apache Software Foundation, la Linux Foundation, la Python Software Foundation o la Eclipse Foundation reúnen aportes de empresas y personas y dan un gobierno neutral a proyectos. De ese tipo es la Core Infrastructure Initiative de 2014. Su riesgo: las empresas que más aportan pueden pesar más en las decisiones.
- **Patrocinio individual**: plataformas como **GitHub Sponsors** y **Open Collective** permiten pagar a una persona o a un proyecto. Llega directo, pero es poco y desigual: pocos proyectos famosos concentran casi todo.
- **Contratos de soporte**: servicios como Tidelift cobran a las empresas por garantías de mantenimiento y reparten parte a quienes mantienen. Convierte al mantenedor en proveedor, con obligaciones.
- **Fondos públicos**: el **Sovereign Tech Agency** de Alemania (nació como Sovereign Tech Fund en 2022, con fondos del Parlamento) invierte en infraestructura abierta de la que depende la economía: ha financiado, por ejemplo, a OpenSSH (acceso remoto seguro), a PyPI (*Python Package Index*, el registro público de paquetes de Python) y a GNOME y KDE (dos entornos de escritorio de Linux, la interfaz gráfica que se ve en pantalla). En la Unión Europea hay programas de la misma familia, como los fondos NGI (*Next Generation Internet*). Su riesgo es depender de las prioridades políticas de un país.

*Diagrama: **Cuatro maneras de pagar por lo común.** Fundaciones y consorcios (dinero estable, riesgo de que manden las empresas grandes); patrocinio individual (llega directo, pero es poco y desigual); contratos de soporte (ingreso a cambio de un servicio, con obligaciones); fondos públicos (escala y foco en lo crítico, con riesgo político). Los proyectos mejor sostenidos suelen combinar dos o tres.* ([ver el diagrama](https://aaramirez.github.io/etica-de-la-computacion/05-comunes-digitales.html#05-diagrama-6))

Además del dinero existe lo que **no** es dinero y también cuenta: tiempo del equipo para revisar y mantener (ceder horas de trabajo a un proyecto del que se depende), informes de error bien escritos, pruebas y documentación. En 2016 la investigadora Nadia Eghbal publicó para la Fundación Ford *Roads and Bridges* (caminos y puentes), un informe sobre «el trabajo invisible» de la infraestructura digital, que usa la imagen de las carreteras: nadie las valora hasta que se cierran.

Aquí entra tu laboratorio. Adriana Castillo, la directora de tecnología, te pide una propuesta: «tenemos un presupuesto pequeño para sostener lo que usamos; ¿a quién se lo damos?». El lab te deja elegir una estrategia sobre el árbol simulado de la app, ver qué paquetes críticos quedan sin respaldo y mirar cómo juzgaría cada marco tu regla.

> **Laboratorio interactivo: El árbol de dependencias de la app de reparto: mira cuántos paquetes tienen un solo mantenedor y quién los financia**
>
> Cada punto es un paquete de los 1.240 del árbol simulado: rojo si lo sostiene una sola persona, verde si alguien lo financia. Pulsa uno para ver cuántos paquetes quedarían sin mantenimiento si su mantenedor se va. Después fija un presupuesto con el deslizador, elige una estrategia (no patrocinar, los más usados, los frágiles críticos o al azar) y mira a quién afecta, con la lectura de los cinco marcos.
>
> El árbol es simulado (semilla fija): el número de paquetes, de mantenedores únicos y de financiados coincide con las cifras del capítulo, pero ningún paquete real tiene los nombres ni las relaciones de aquí. «Alcance» es la cantidad de paquetes que dependen de él, directa o indirectamente. El dinero no garantiza que una persona agotada siga ni que alguien revise lo que publica: reduce un riesgo, no lo elimina.
>
> Se usa en la página: https://aaramirez.github.io/etica-de-la-computacion/05-comunes-digitales.html#05-lab-1

Al probarlo notarás que **no hay una regla única «correcta»**: «los más usados» es fácil de explicar y deja a los frágiles; «los frágiles críticos» reduce más el riesgo y exige un criterio que alguien debe defender; el azar no juzga a nadie y casi no mueve el riesgo. Y notarás algo más: aun con dinero, un mantenedor agotado sigue agotado. El dinero ayuda a un humano a seguir; no remplaza a un equipo.

### Práctica (en el navegador): Mira cómo se financia un proyecto de la lista de dependencias

Abre en el navegador `https://opencollective.com/express` (una de las dependencias de la app) y, en otra pestaña, `https://scorecard.dev/viewer/?uri=github.com/expressjs/express` (los *OpenSSF Scorecards*, una revisión automática de prácticas de seguridad de un proyecto, entre ellas si está mantenido). No hace falta registro.

1. En Open Collective, busca cuánto dinero ha recibido el proyecto en el último año, cuánto gastó y en qué.
2. En Scorecard, mira la puntuación de «Maintained» y «Contributors».
3. Repite con una dependencia directa de uno de tus proyectos que sea chica.

**Qué observar:** los proyectos grandes y conocidos suelen tener una página de apoyo con ingresos visibles; los chicos, a veces ninguna. Compara el ingreso con la cantidad de proyectos que dependen de ellos. La puntuación de Scorecard es una señal (no una garantía): mira qué comprueba cada punto antes de fiarte de la cifra.

## Wikipedia, OpenStreetMap y los datos abiertos

Los comunes digitales no son solo código. **Wikipedia** (2001) es una enciclopedia escrita por voluntarios bajo la licencia Creative Commons de atribución y compartir igual; la sostiene la Fundación Wikimedia, financiada sobre todo por donaciones de muchas personas pequeñas, con una regla notable: no tiene publicidad. **OpenStreetMap** (OSM, *OpenStreetMap*; fundado en 2004 por Steve Coast) es un mapa del mundo construido por mapeadores voluntarios, con licencia **ODbL** (*Open Database License*, licencia de base de datos abierta), que obliga a citar al proyecto y a compartir con la misma licencia las bases derivadas. Y los **datos abiertos** (*open data*) son los que gobiernos y organismos publican para que cualquiera los reutilice: calendarios, presupuestos, transporte, calidad del aire.

Reparto Ejemplo vive de eso sin que se note. Para calcular una ruta, `osrm-backend` usa datos de OpenStreetMap; los mapas de la app web se dibujan con `leaflet` sobre mapas de la comunidad. Ahí aparece un deber concreto que la licencia sí exige: **la atribución** («© colaboradores de OpenStreetMap»), y las condiciones de la ODbL si la empresa publica una base derivada. Y aparece uno que la licencia no exige pero la ética sí sugiere: la comunidad que corrige los mapas de Ciudad Ejemplo (una calle nueva en El Prado, un sentido mal marcado en San Rafael) es la que hace que las rutas sean correctas. Las políticas de uso de los servidores de la comunidad, además, limitan el uso intensivo: una empresa con 120.000 pedidos al día no puede apoyarse en servidores voluntarios sin acuerdo, y debe alojar los suyos o pagar a un proveedor.

Estos tres ejemplos muestran lo que Ostrom describió: **los comunes funcionan cuando tienen reglas, vigilancia, comunidad y un modelo de sostén**. También muestran su fragilidad: dependen de que muchas personas aporten y pocas se aprovechen, y de que el gobierno del proyecto no quede capturado por unos pocos. El «dato abierto» tiene su propio dilema, que se tratará en el capítulo 6, [Privacidad y vigilancia](https://aaramirez.github.io/etica-de-la-computacion/06-privacidad-y-vigilancia.html): lo que se abre, también puede cruzarse para identificar personas.

> **En la práctica.** **Dónde vive esto hoy.** Para medir la salud de una dependencia se usan los *OpenSSF Scorecards* (`scorecard.dev`), el repositorio del proyecto (contribuidores, actividad, `SECURITY.md`) y el propio registro: `npm fund`, `npm view` y `pip-licenses`. Para sostener proyectos se usan GitHub Sponsors, Open Collective, Tidelift, los fondos de fundaciones y los programas públicos como el Sovereign Tech Agency. Todos son ejemplos públicos del mercado: ninguno es necesario para aplicar la idea, que empieza por mirar el árbol y decidir una regla.

## La idea clave

Una licencia dice lo que puedes hacer; no dice lo que le debes a quien lo sostiene. Heartbleed (un proyecto con un solo desarrollador de tiempo completo), left-pad (once líneas de las que dependían miles de compilaciones) y xz (un mantenedor agotado y una puerta trasera) muestran que la infraestructura compartida falla por quién la mantiene tanto como por cómo está escrita. La tragedia de los comunes no es inevitable (Ostrom), pero pide reglas, vigilancia y un modelo de sostén: fundaciones, patrocinio, contratos y fondos públicos. La infraestructura compartida necesita quien la sostenga: usarla crea una obligación, aunque la licencia no la pida.

## Pruébate

### Pruébate

- **¿Por qué una biblioteca de software abierto es un «bien público» y qué problema clásico produce?**
  Respuesta: No es rival (copiarla no la gasta) ni excluible (la licencia permite usarla), así que cada usuario gana sin pagar y es un polizón en potencia; lo que se desgasta es el tiempo de quien mantiene.
- **La app declara 48 dependencias y al instalarlas aparecen 1.240 paquetes. ¿Cómo se llaman las 1.192 restantes y por qué importan?**
  Respuesta: Son dependencias transitivas, las de las dependencias. Nadie del equipo las eligió, pero su falla o cambio de dueño llega a la app.
- **¿Qué tuvo en común el estado de OpenSSL antes de Heartbleed, left-pad y xz?**
  Respuesta: En los tres, el bien común dependía de una persona o de muy pocas, sin presupuesto ni respaldo; eso convirtió un error, un conflicto o un ataque en un problema para miles.
- **¿Qué es un «código abierto» según la OSI y por qué una licencia como la SSPL o la BSL no lo es?**
  Respuesta: La definición de la OSI exige, entre otras cosas, no discriminar a personas ni usos; las licencias SSPL y BSL restringen usos (por ejemplo, ofrecerlo como servicio), así que son «fuente disponible».
- **Una empresa dice «no violamos ninguna licencia al no aportar nada». ¿Es un buen argumento ético?**
  Respuesta: Es un argumento legal, no ético: la licencia fija lo permitido; la ética pregunta por consecuencias, reciprocidad y cuidado, y los cinco marcos señalan alguna obligación de devolver.
- **Con 6.000 USD al año y patrocinios de 600 USD, ¿a quién eliges, y qué pierdes con tu elección?**
  Respuesta: No hay respuesta única: «los frágiles críticos» reduce más el riesgo pero deja a los poco visibles fuera de tu criterio; «los más usados» es más fácil de defender y puede dejar sin apoyo a un único mantenedor crítico.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué herramientas estiman el factor autobús (*truck factor*) de un repositorio público y qué datos del historial usan para calcularlo?
   Pista: busca «truck factor GitHub repositories».
2. ¿Cómo funcionan las compilaciones reproducibles y cómo habrían ayudado a detectar la puerta trasera de xz?
   Pista: busca «reproducible builds xz backdoor».
3. ¿Qué es una lista de materiales de software (SBOM) y qué formatos existen?
   Pista: busca «SBOM SPDX CycloneDX».
4. Ostrom enunció ocho principios y el capítulo da cuatro ideas. ¿Cuáles son los otros y cuáles se aplican a un proyecto de software?
   Pista: busca «Ostrom eight principles governing the commons».
5. ¿Qué es la Open Source Pledge y a qué se compromete una empresa que la firma?
   Pista: busca «Open Source Pledge per developer».

## Para saber más

### Para saber más

- [Wikipedia, «Heartbleed»](https://en.wikipedia.org/wiki/Heartbleed) · cronología, financiamiento de OpenSSL y la iniciativa que siguió, en inglés
- [Heartbleed.com](https://heartbleed.com/) · la explicación original del error, en inglés
- [npm, «Kik, left-pad, and npm»](https://blog.npmjs.org/post/141577284765/kik-left-pad-and-npm) · la versión de npm sobre el caso left-pad, en inglés
- [Russ Cox, «Timeline of the xz open source attack»](https://research.swtch.com/xz-timeline) · la cronología con las fuentes, en inglés
- [Andres Freund, aviso a Openwall (29 mar. 2024)](https://www.openwall.com/lists/oss-security/2024/03/29/4) · el reporte original de quien descubrió la puerta trasera, en inglés
- [Ford Foundation, «Roads and Bridges»](https://www.fordfoundation.org/work/learning/research-reports/roads-and-bridges-the-unseen-labor-behind-our-digital-infrastructure/) · el trabajo invisible de la infraestructura digital, en inglés
- [Sovereign Tech Agency](https://www.sovereign.tech/) · un fondo público de infraestructura abierta, en inglés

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
