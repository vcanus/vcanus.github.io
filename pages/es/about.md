---
lang: es
layout: basic
title: "Nosotros"
date: 2018-11-28T15:15:34+10:00
header_transparent: false
permalink: "/about/"
description: "Convertimos los datos en soluciones inteligentes"
image: "/assets/images/gen/content/content-5.webp"

hero:
  enabled: false
  heading: "Acerca de VCANUS"
  sub_heading: "Convertimos los datos en soluciones inteligentes"
  background_image: false
  background_image_blend_mode: false
  full_height_mobile: false
  buttons:
    enabled: false
    list:
      - text: "Comprar ahora"
        url: "https://www.zerostatic.io/theme/jekyll-advance/"
        external: true
        fa_icon: false
        size: large
# 본문 첫 문단을 큰 글씨로
lead_paragraph: true

# 연혁 노선 — 기록은 _data/history.yml
history:
  enabled: true
  heading: "Trayectoria"

# 연혁 아래의 작은 링크 (눈에 띄지 않게 한 줄)
related:
  text: "Mensaje del CEO"
  url: "/team/"

# 끝의 문의 띠 (버튼 글자는 i18n.yml 의 ui.contact)
outro:
  heading: "Del concepto a la realidad, construimos soluciones inteligentes junto a usted."
  button_url: "/contact/"
---

VCANUS desarrolla productos en los que la adquisición, el preprocesado, la evaluación y el control de equipos se ofrecen como nodos. Las funciones necesarias se seleccionan y se conectan, y el resultado opera en planta tal como se ha ensamblado; al ampliar el alcance, no es necesario rediseñar la configuración inicial.


## Capacidades principales

Nuestras capacidades se organizan según aquello que trata cada producto.

### 1. Series temporales: de la adquisición a la evaluación
- **Adquisición y procesamiento de datos de alta resolución**: las señales de PLC, CNC, sistemas DAQ, robots e instrumentos de medición se reciben tal cual, sin agregación. Un solo equipo de clase PC procesa y analiza en tiempo real 32 canales de datos a 20 kHz, y almacena 700.000 puntos por segundo o más. ([TSLoom](/services/tsloom/))
- **Predicción y diagnóstico**: las anomalías se detectan aprendiendo únicamente el estado normal y, en los procesos en los que la medición se retrasa, el resultado se predice con antelación. El fundamento de cada evaluación queda registrado.
- **Operación de modelos**: el rendimiento de los modelos en operación se evalúa de forma continua, y solo la versión que ha superado la verificación comparativa pasa a ser candidata a la sustitución.

### 2. Imágenes: de la evaluación a la interpretación
- **Medición, alineación y detección de anomalías**: se evalúa tomando como referencia imágenes de piezas conformes, por lo que la inspección puede iniciarse antes de haber acumulado muestras de defectos. ([DeepVi](/services/deepvi/))
- **Clasificación, detección y segmentación**: los modelos se entrenan con datos de planta, y la configuración del entrenamiento se modifica en el flujo de trabajo sin alterar el código.
- **Modelos de visión y lenguaje**: sin entrenamiento adicional, la imagen se recibe como una descripción y se contrasta con condiciones definidas de antemano.

### 3. Forma y movimiento: de la medición al control
- **Generación de trayectorias**: las trayectorias de mecanizado y de medición se generan a partir de la geometría de diseño y se verifican en pantalla antes de la producción. ([ViaLoom](/services/vialoom/))
- **Generación y comparación de formas**: a partir de los puntos medidos se genera una forma tridimensional y se calcula su desviación respecto al diseño.
- **Control integrado de celdas**: robots, instrumentos de medición y dispositivos de movimiento se controlan directamente desde una vista 3D, y los movimientos unitarios se combinan en una sola secuencia. ([VURT-X](/services/vurtx/))
- **Gemelo digital en tiempo real**: el estado de los equipos y de los sensores se muestra en tiempo real, y las secuencias se verifican mediante simulación antes de su ejecución.

### 4. Equipos de medición e inspección
- **Medición de forma 3D**: digitalización 3D de alta densidad con escáneres ópticos ZEISS ATOS y sensores de perfil 3D.
- **Medición 3D de desplazamiento y deformación**: medición de desplazamiento y deformación 3D de campo completo con ZEISS ARAMIS.
- **Inspección de forma in situ**: medición basada en robots y AMR directamente en la planta de producción, con unión y registro de datos para inspeccionar la forma completa de objetos de gran tamaño. (RoboScan)
- **Procesamiento de imágenes de alta velocidad**: procesamiento de imágenes de alta velocidad con frame grabbers basados en FPGA (Gidel).


## Por qué VCANUS
- **Se combinan funciones ya disponibles**: las funciones, desde la adquisición hasta el control, están preparadas como nodos; se seleccionan y se conectan, sin desarrollarlas de nuevo.
- **La configuración se mantiene al ampliar el alcance**: tanto si se comienza con un solo equipo como si se extiende a varias plantas, la configuración inicial no se rediseña.
- **La IA es opcional**: es posible operar únicamente con reglas y añadir IA allí donde se requiera.
- **Las personas deciden y el fundamento queda registrado**: los criterios aplicados, los valores en ese momento y el historial de actuaciones se conservan conjuntamente.
- **Complementamos lo existente**: nuestros productos se conectan de forma bidireccional con los sistemas en operación y amplían sus funciones.
- **Experiencia comprobada**: nuestros productos están implantados y en operación en manufactura, robótica y automatización industrial.


## Productos

Cada uno de los cuatro productos puede utilizarse por separado o junto con los demás.

| Producto | Descripción | Objeto que trata |
|---|---|---|
| [TSLoom](/services/tsloom/) | Plataforma industrial de flujos de trabajo | Series temporales: señales de equipos y datos de proceso |
| [DeepVi](/services/deepvi/) | Plataforma industrial de visión | Imágenes: medición, inspección, interpretación |
| [VURT-X](/services/vurtx/) | Plataforma de control integrado de celdas de fabricación | Movimiento: robots, instrumentos de medición, dispositivos de movimiento |
| [ViaLoom](/services/vialoom/) | Plataforma CAM integrada de mecanizado y medición | Forma: trayectorias de mecanizado y de medición |


## Más allá de la manufactura

La estructura de los productos no está ligada a una industria en particular. Se aplica de la misma manera en los siguientes campos.
- **Aviación y datos de vuelo**: con datos de vuelo públicos hemos construido un ejemplo que recibe la posición de las aeronaves en tiempo real y diagnostica desviaciones de ruta y estados anómalos.
- **Vigilancia de seguridad**: condiciones como la ausencia de equipos de protección, la intrusión y la permanencia se evalúan a partir del vídeo y quedan registradas; la misma estructura se emplea en la supervisión de seguridad.
- **Imagen médica**: la detección, la clasificación y la segmentación se aplican al análisis de imágenes médicas.
