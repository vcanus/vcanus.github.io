---
lang: es
title: "DeepVi"
description: "Plataforma industrial de visión — de la evaluación a la interpretación"
date: 2019-10-03
weight: 2
header_transparent: false
fa_icon: false
icon: "assets/images/icons/deepvi-icon.svg"
thumbnail: "/assets/images/gen/services/deepvi-thumb.webp"
image: "/assets/images/gen/services/deepvi-hero.webp"

hero:
  enabled: true
  heading: "DeepVi"
  sub_heading: "De la evaluación a la interpretación — una plataforma industrial de visión en la que la medición y la IA trabajan en un mismo lugar"
  text_color: "#ffffff"
  background_color: ""
  background_gradient: true
  background_image_blend_mode: false # "overlay", "multiply", "screen"
  background_image: "/assets/images/gen/services/deepvi-hero.webp"
  fullscreen_mobile: false
  fullscreen_desktop: false
  height: 660px
  buttons:
    enabled: true
    list:
      - text: "Probar DeepVi Beta"
        url: "https://www.deepvi.app/?utm_source=vcanus_home&utm_medium=product_hero"
        external: true
        fa_icon: false
        size: large
        outline: false
        style: "light"
---

**DeepVi** le lleva de la adquisición con cámara hasta el dictamen y le permite **empezar en planta de inmediato**. La clasificación, la detección y la segmentación vienen con **una configuración de entrenamiento ya preparada** — cargue sus datos y comience — y la medición dimensional está en la misma pantalla. **No se detiene en el dictamen** — leer lo visible como atributos y contrastarlo con condiciones escritas ocurre en la misma plataforma. Seis etapas, hasta el mantenimiento del modelo, se ejecutan dentro de un solo producto.

<img src="/assets/images/gen/services/deepvi-overview.svg" alt="DeepVi de un vistazo — tres formas de analizar imágenes, seis etapas, mantenimiento del modelo" style="display:block; width:100%; height:auto; max-width:1100px; margin:1.5rem auto; border-radius:10px;">

## Qué falla hoy

- **Personas** — quienes mejor conocen los criterios de inspección están en planta, pero el modelo se subcontrata.
- **Datos** — el entrenamiento necesita muestras de defectos. Los defectos son escasos, y de una pieza nueva no hay ninguno archivado.
- **Tiempo** — la exactitud disminuye a medida que cambian los equipos y las piezas. Es difícil saber cuándo reentrenar.
- **La medición, aparte** — los instrumentos de medición y la inspección con IA son sistemas separados, así que alguien concilia ambos a mano.

## Tres formas de analizar una imagen

Lo que cambia es **en qué se apoya el dictamen** — una imagen de referencia, un modelo entrenado o un modelo de visión y lenguaje. DeepVi dispone de los tres, y **se eligen y se combinan según la pieza y el proceso.**

### 1. Basado en imagen de referencia — una pieza conforme es el patrón

Se evalúa frente a una **imagen de referencia de una pieza conforme**. Aquí se encuadran **la medición, la alineación y la detección de anomalías**.

- **Calibración de cámara** — se fotografía el patrón de calibración, se introduce la especificación, se supera la comprobación de calidad y se obtiene la calibración. Los píxeles se convierten en dimensiones reales. Debe superar la comprobación de calidad antes de poder usarse. Se conserva en versiones, con una designada para planta
- **Align** — posición y rotación corregidas respecto a marcas fiduciales. **El desajuste se expresa como una cifra**, y todas las imágenes de prueba deben superar el umbral para aprobar. Las zonas que interfieren en la alineación, como texto o reflejos, se marcan como exclusiones
- **Herramientas de inspección** — mediciones de distancia, ángulo, radio y región de plantilla, evaluadas como OK/NG frente a un valor nominal con límites superior e inferior. El nominal se toma de la imagen de referencia o se introduce directamente
- **Lectura de códigos** — DataMatrix, QR y códigos de barras en el mismo lugar
- **Recetas** — las configuraciones de medición se conservan en versiones. Una receta se considera verificada cuando supera por completo la validación previa

- **Detección de anomalías** — **parte únicamente de imágenes conformes.** Sin recopilar muestras de defectos
- **Evaluación por área** — el área y la ubicación de los defectos se reúnen y se evalúan como proporción frente a un área admisible. La misma idea de tolerancia que en la medición
- **Junto con la alineación** — un mismo flujo de trabajo alinea primero y busca anomalías después, de modo que una pieza colocada torcida se evalúa igualmente con el mismo patrón
<div style="display:flex; gap:1rem; flex-wrap:wrap; justify-content:center; align-items:flex-start; margin:1.5rem auto; max-width:780px;">
<img src="/assets/images/gen/services/deepvi-inspection.jpg" alt="Receta de inspección — cada medición tiene un nominal y una tolerancia, y se evalúa como OK/NG" style="flex:1 1 300px; max-width:380px; height:auto; margin:0; border-radius:8px;">
<img src="/assets/images/gen/services/deepvi-anomaly.jpg" alt="Detección de anomalías — cada pieza evaluada frente a un área admisible" style="flex:1 1 300px; max-width:380px; height:auto; margin:0; border-radius:8px;">
</div>

### 2. Modelos entrenados — entrenados con sus propios datos

Se evalúa mediante **un modelo entrenado con datos de su planta**. Aquí se encuadran **la clasificación, la detección y la segmentación**.

- **Empiece ya y modifíquelo sobre la marcha** — la clasificación, la detección y la segmentación vienen con **una configuración de entrenamiento ya preparada.** Se elige un conjunto de datos y se ejecuta; las épocas, el tamaño de lote, la tasa de aprendizaje y la parada temprana se ajustan en pantalla. La propia configuración se reorganiza **en el flujo de trabajo, sin tocar el código** — se añaden o se sustituyen nodos para construirla de otro modo.

<div style="display:flex; gap:1rem; flex-wrap:wrap; justify-content:center; align-items:flex-start; margin:1.5rem auto; max-width:780px;">
<img src="/assets/images/gen/services/deepvi-training.jpg" alt="Entrenamiento — épocas, tamaño de lote, tasa de aprendizaje y parada temprana ajustados en pantalla sobre una configuración ya preparada" style="flex:1 1 300px; max-width:380px; height:auto; margin:0; border-radius:8px;">
<img src="/assets/images/gen/services/deepvi-models.jpg" alt="Gestión de modelos — los modelos entrenados se acumulan en una lista con versión, conjunto de datos y estado" style="flex:1 1 300px; max-width:380px; height:auto; margin:0; border-radius:8px;">
</div>
- **Clasificación, detección, segmentación** — indica qué es, localiza dónde está y extrae el contorno. Familias de modelos adecuadas a cada tarea, a las que se siguen añadiendo otras

<div style="display:flex; gap:1rem; flex-wrap:wrap; justify-content:center; align-items:flex-start; margin:1.5rem auto; max-width:780px;">
<img src="/assets/images/gen/services/deepvi-detection.jpg" alt="Detección — objetivos localizados en el flujo de la cámara, con registro de los tiempos de preprocesado, inferencia y posprocesado" style="flex:1 1 300px; max-width:380px; height:auto; margin:0; border-radius:8px;">
<img src="/assets/images/gen/services/deepvi-segmentation.jpg" alt="Segmentación — contornos de defectos extraídos, con registro de la confianza y del tiempo de procesamiento" style="flex:1 1 300px; max-width:380px; height:auto; margin:0; border-radius:8px;">
</div>

### 3. Modelos de visión y lenguaje — contraste con las condiciones que usted ha escrito

Aquí no se entrena nada: se invoca un **modelo de visión y lenguaje (VLM)** tal cual. Los modelos del apartado 2 se instruyen con sus datos; un modelo de visión y lenguaje **se usa sin instruirlo**. Toma lo visible como una descripción y lo contrasta con **las condiciones que usted ha escrito.**

- **Lectura en forma de atributos** — el modelo de visión y lenguaje lee la imagen y la descompone en **el estado de cada parte**. En una persona: cabeza, gafas, prenda superior, prenda inferior, calzado y lo que lleva consigo
- **Puede residir en su planta** — en el despliegue se decide si se ejecuta en sus propios servidores o en un **servicio externo**. Si se mantiene en la empresa, las imágenes nunca salen de la planta.
- **No ralentiza la inspección** — la interpretación se gestiona aparte de la inspección y no bloquea su flujo.
- **La ausencia como condición** — «una persona que no lleva casco» se escribe **como la propia condición**. Tres tipos: debe estar presente, debe estar ausente y qué aspecto tiene
- **Historial de revisiones** — las condiciones se guardan y se les da seguimiento. Si se cambia una condición, el contraste se ejecuta de nuevo con ella

<img src="/assets/images/gen/services/deepvi-interpretation.svg" alt="Análisis con modelo de visión y lenguaje — se localizan y se siguen los objetivos, se elige un fotograma representativo, se lee en forma de atributos y después se contrasta con las condiciones escritas" style="display:block; width:100%; height:auto; max-width:980px; margin:1.5rem auto;">

> **Reparto del trabajo** — no se usa un modelo donde basta una imagen de referencia, ni se pide a una descripción escrita que haga el trabajo de un modelo. Las dimensiones conocidas las garantiza la medición, el aspecto desconocido lo cubre la detección de anomalías, y las condiciones que solo existen en palabras van al modelo de visión y lenguaje. En lugar de forzar un único método a hacerlo todo, **se elige el método adecuado** para cada tarea.

## Seis etapas que se cierran en un ciclo

| Etapa | Qué hace |
|---|---|
| Almacenamiento | Carga masiva y gestión de carpetas desde la web. Los conjuntos de datos hacen referencia a los originales, por lo que añadir más no ocupa más almacenamiento |
| Conjunto de datos | Etiquetado de clasificación, detección y segmentación en una sola herramienta. Segmentación asistida por IA y etiquetado automático, entrada y salida en formatos estándar |
| Entrenamiento | Ejecución, pausa y reanudación por nodo, y ajuste de parámetros. Curvas de pérdida y métricas de evaluación en una sola pantalla |
| Align · Inspección | La configuración de medición del apartado 1 anterior |
| Inferencia | Se evalúa a partir de un flujo de cámara o de archivos. El resultado, las coordenadas, la marca de tiempo y el tiempo de procesamiento se registran y pueden consultarse |
| Revisión | Los resultados se examinan y se reetiquetan. Las aprobaciones, los rechazos con motivo y los descartes pasan al historial |

- Los datos corregidos en la revisión vuelven al conjunto de datos y se usan en el siguiente entrenamiento — **un ciclo en el que una evaluación errónea se convierte en mejores datos de entrenamiento**
- El dictamen (OK/NG, clase, coordenadas, puntuación de anomalía) activa **el control de equipos, el registro de datos y las alertas** como condición en el flujo de trabajo

<div style="display:flex; gap:1rem; flex-wrap:wrap; justify-content:center; align-items:flex-start; margin:1.5rem auto; max-width:780px;">
<img src="/assets/images/gen/services/deepvi-labeling.jpg" alt="Conjunto de datos — etiquetado de clasificación, detección y segmentación en una sola herramienta, hasta los puntos que forman un contorno" style="flex:1 1 300px; max-width:380px; height:auto; margin:0; border-radius:8px;">
<img src="/assets/images/gen/services/deepvi-review.jpg" alt="Revisión — los resultados se examinan y se aprueban o se rechazan; lo que se corrige pasa a ser los siguientes datos de entrenamiento" style="flex:1 1 300px; max-width:380px; height:auto; margin:0; border-radius:8px;">
</div>

## El modelo mantiene por sí mismo su exactitud

- **Calificación** — el modelo en producción se califica de forma continua frente a los resultados revisados. La exhaustividad y la precisión se leen **por clase**, de modo que también se aprecia el caso en que la cifra global parece correcta pero se está pasando por alto un tipo de defecto.
- **Reentrenamiento automático** — se inicia por sí solo cuando se prolonga un tramo por debajo del umbral fijado
- **Comparación de candidatos** — el resultado no entra directamente en producción; pasa a ser un candidato. Se **compara con el modelo actual sobre las mismas imágenes** y solo se promueve si es mejor
- **Vigilancia de reversión** — también se vigila tras la promoción. Si la exactitud baja, se vuelve al modelo anterior.
- **Historial** — cada transición se registra con su hora, su desencadenante, su resultado y su motivo
- **Control manual** — la promoción y el reentrenamiento automáticos pueden detenerse cada uno por separado. También se admite la promoción sujeta a un paso de aprobación

<img src="/assets/images/gen/services/deepvi-monitoring.jpg" alt="Monitorización de modelos — la exhaustividad se recupera a lo largo de las generaciones, y las promociones y los reentrenamientos quedan en el historial" style="display:block; width:100%; height:auto; max-width:760px; margin:1.5rem auto; border-radius:8px;">

## Despliegue y operación

- **Inferencia junto a la máquina, entrenamiento en el centro** — en planta solo reside la evaluación; el entrenamiento y la gestión de modelos permanecen en el servidor
- **On-premises, nube, red aislada** — se instala íntegramente en la empresa para que las imágenes nunca salgan de la planta
- **Permisos e historial por rol** — los permisos de pantalla se dividen por rol; las aprobaciones, los rechazos y las transiciones de modelo se conservan como historial
- **Aceleración por NPU** — una NPU en un equipo edge dedicado a la inferencia atiende más cámaras con el mismo hardware. El modelo de visión y lenguaje que se emplea en la interpretación **se reparte entre varias NPU** para adelantar la respuesta.
- **Integración con equipos** — el dictamen pasa directamente al control de equipos, al registro de datos y a las alertas

## Qué cambia

| Hoy | Con DeepVi |
|---|---|
| La inspección con IA requiere a alguien que sepa manejar modelos | Ya hay una configuración de entrenamiento preparada — se cargan los datos y se empieza |
| El entrenamiento espera a que se acumulen muestras de defectos | Parte únicamente de imágenes conformes |
| La inspección dimensional y la inspección con IA están separadas | Ambas se evalúan dentro de un mismo flujo de trabajo |
| Un modelo se degrada y la caída es difícil de advertir | Se califica de forma continua en producción frente a los resultados revisados |
| El reentrenamiento espera a que alguien lo programe | Se inicia automáticamente cuando cae por debajo del umbral |
| Sustituir un modelo es difícil de deshacer | Se compara sobre las mismas imágenes y se revierte si empeora |
| El etiquetado, el entrenamiento y la inspección se dispersan en varias herramientas | Seis etapas se ejecutan dentro de un solo producto |
| Alguien traslada el dictamen a mano | El dictamen se convierte en control de equipos, en un registro, en una alerta |
| Las condiciones escritas en palabras se comprueban a simple vista | Se leen en forma de atributos y se contrastan automáticamente |
| Las imágenes salen de las instalaciones | Se instala en un servidor de planta y todo concluye dentro de la planta |

## Dónde encaja

- **Semiconductores y displays** — defectos superficiales en chips y encapsulados, estado del bonding, dimensiones y planitud de los pines de conexión, defectos puntuales y de línea y partículas extrañas en paneles
- **Ensamblaje electrónico** — inspección del montaje de placas, inspección de pines de conectores, estado de la soldadura
- **Mecanizado y trabajo del metal** — medición de forma y posición en piezas mecanizadas, verificación del ensamblaje
- **Seguridad industrial** — comprobación de equipos de protección, cumplimiento de la indumentaria reglamentaria
- **Agricultura inteligente y logística** — cuantificación del crecimiento, clasificación de artículos, seguimiento, conteo, detección de cruce de línea y de permanencia

## Funciona con

- **[TSLoom](/services/tsloom/)** — las señales de los equipos y los datos de proceso, junto con la evaluación visual, en un mismo flujo de trabajo. El fundamento de un dictamen se conserva junto a su contexto de proceso.
- **[VURT-X](/services/vurtx/)** — las coordenadas detectadas se trasladan hasta el movimiento del robot.

## Próximos pasos

Sugerimos empezar con imágenes que ya tenga.

- **Beta en la nube** — suba sus imágenes y ejecute el etiquetado, el entrenamiento y la evaluación tal cual
- **Instalación en planta** — incluidas las redes aisladas; hablemos

Indíquenos qué quiere observar y en qué máquina, y empezaremos por determinar cuál de los tres enfoques encaja.
