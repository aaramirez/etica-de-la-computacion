---
titulo: "Tabla de contenido"
curso: "Ética y sociedad de la computación"
url: https://aaramirez.github.io/etica-de-la-computacion/temario.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
