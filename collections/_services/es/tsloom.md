---
lang: es
title: "TSLoom"
description: "Plataforma industrial de flujos de trabajo, hecha para operar — ensamblada con nodos probados en planta"
date: 2023-12-15
weight: 1
header_transparent: false
fa_icon: false
icon: "assets/images/icons/tsloom-icon.svg"
thumbnail: "/assets/images/gen/services/tsloom-thumb.webp"
image: "/assets/images/gen/services/tsloom-hero.webp"

hero:
  enabled: true
  heading: "TSLoom"
  sub_heading: "De la adquisición a la evaluación y al mantenimiento de los modelos — se ensambla con nodos probados en planta y opera en la línea"
  text_color: "#ffffff"
  background_color: ""
  background_gradient: true
  background_image_blend_mode: false
  background_image: "/assets/images/gen/services/tsloom-hero.webp"
  fullscreen_mobile: false
  fullscreen_desktop: false
  height: 660px
  buttons:
    enabled: false
    list:
      - text: "Comprar ahora"
        url: "https://www.zerostatic.io/theme/jekyll-advance/"
        external: true
        fa_icon: false
        size: large
        outline: false
        style: "primary"
---

**TSLoom reúne los datos de la planta, los analiza, detecta los problemas antes de que se manifiesten y convierte el resultado en vistas en tiempo real e informes de inspección.** Cuando un modelo queda desfasado, lo advierte y lo vuelve a entrenar.

Es posible construir cada una de esas piezas desde cero. Sin embargo, conectar nodos que ya funcionan en producción resulta más rápido, más sencillo y acierta con mayor frecuencia.

**No se adquiere por separado una herramienta de análisis y otra de paneles.** La adquisición, la evaluación, las vistas y los informes están en un solo producto, de modo que añadir un proceso significa configurarlo en el mismo lugar.

![Un mismo lienzo lleva de la adquisición al informe de inspección](/assets/images/gen/services/tsloom-pipeline.svg)

---

## El problema en planta — los datos se acumulan, pero no se convierten en decisiones

La mayoría de las plantas se atasca en el mismo punto. La cadena se rompe en **tres lugares**: al reunir los datos, al analizarlos y al devolver la respuesta a la planta.

| | |
|---|---|
| **Los datos** | Se promedian y se resumen al entrar, de modo que lo ocurrido entre medias nunca llega al registro |
| **El análisis** | Cada proceso nuevo vuelve a empezar por una especificación, y un cambio de equipo o de producto desajusta lo ya ajustado. Incluso un modelo ajustado pierde exactitud con el tiempo |
| **La conexión** | No llega al MES ni al FDC que ya están en operación, así que alguien traslada las cifras a mano — y no queda constancia de en qué se basó la decisión |

El punto de ruptura difiere según la planta: un fabricante pequeño no tiene quien se haga cargo, uno grande tiene dificultades para extenderlo proceso a proceso, y los semiconductores y los displays exigen resolución y trazabilidad.

---

## No se queda en el ensamblaje — opera la línea

Las herramientas que ensamblan flujos de trabajo a partir de nodos existen desde hace años. Pero esas herramientas **entregan un modelo** y se detienen ahí; acoplarlo a los equipos, construir las pantallas y conservar los registros sigue quedando a cargo del usuario. Lo que distingue a TSLoom es que **lo que se construye pasa a ser la operación.**

- **Todo viene en un solo producto** — no hay que adquirir aparte una herramienta de BI ni una de informes. La adquisición, las evaluaciones, las pantallas y los registros conviven en el mismo producto, sin nada que interconectar
- **Lo que se construye entra en operación** — el flujo de trabajo validado en el lienzo es el mismo que opera la línea. No existe una copia aparte para producción
- **Admite también especificaciones más altas** — la vibración y la acústica entran a kHz tal cual, y las variables que emite el equipo no se promedian ni se resumen. Las evaluaciones se realizan con rapidez junto a la máquina y no a través de la nube, y el sistema sigue siendo completo en una red aislada
- **La exactitud se mantiene** — detecta por sí mismo la deriva, vuelve a entrenar, mide frente a la versión en uso y cambia solo cuando la nueva es mejor

TSLoom recibe **700.000 puntos por segundo** en un solo equipo de clase PC — suficiente para **alrededor de una docena de equipos de producción.** Si se pasa a equipos de especificación más alta, el lado receptor queda como está, y **cuando se necesita más capacidad, se escala horizontalmente en varias máquinas.**

Cuando la adquisición, el procesamiento en tiempo real, las pantallas y los registros se compran por separado y se interconectan, **cada unión necesita una persona y cada unión falla.** Dentro de un solo producto no hay uniones.

## Seis elementos que, dentro de un solo producto, se enlazan entre sí

> Ensamblar. Conectar. Evaluar. Mostrar. Mantener vigentes los modelos. Ejecutarlo en cualquier lugar.

![La adquisición, el análisis, la evaluación, las pantallas y los registros descansan sobre una misma base](/assets/images/gen/services/tsloom-architecture.svg)

### 1. Ensamblaje de flujos de trabajo

**Se construye conectando nodos. La IA puede redactar el primer borrador.**

El recorrido de la adquisición a la evaluación se dispone como nodos en un lienzo. Esos nodos ya funcionan en planta, por lo que el trabajo consiste en **elegir y conectar**, no en construir.

- Conexión de nodos en un lienzo, a partir de una biblioteca de nodos probados en planta y de un marketplace
- La IA redacta un borrador del flujo de trabajo — **opcional** (requiere un modelo de lenguaje)
- ¿Falta un nodo? Se escribe y se prueba en el editor del navegador

![Un lienzo de TSLoom con un flujo de trabajo de análisis del estado de los equipos](/assets/images/gen/services/tsloom-workflow-canvas.jpg)

### 2. Conectividad y datos

**Lee de los equipos y se comunica con los sistemas que ya están en operación.**

PLC, CNC, controladores de movimiento, robots, DAQ, cámaras de visión y metrología llegan de la misma manera, estén donde estén. La ingesta de series temporales alcanza **700.000 puntos por segundo o más en un solo equipo de clase PC** — al aumentar la especificación o añadir máquinas, crece con ellas.

Hacia fuera, TSLoom se conecta en ambos sentidos con los sistemas **FDC, EDS, VM, APC, MES y ERP** que ya están en operación, **ampliando lo que hacen.** Los resultados de predicción y de evaluación salen del flujo de trabajo como un servicio HTTP, de modo que el control de proceso (APC) puede recibirlos e incorporarlos a la receta. Allí donde el MES aún no ha llegado a un proceso, una capa MES integrada cubre solo esa parte.

![Equipos, dispositivos y sensores llegan de la misma manera, estén donde estén](/assets/images/gen/services/tsloom-multisource.svg)

*Sobre el alcance de la integración — esos sistemas difieren según el producto y la planta, por lo que **se construye un nodo de integración conforme a su interfaz** y ese trabajo forma parte del proyecto. Su alcance es un solo nodo, y los flujos de trabajo que ya están en ejecución no se tocan.*

### 3. Predicción y diagnóstico

**Saber antes. Explicar por qué.**

No hace falta una biblioteca de fallos pasados. Los modelos **aprenden cómo es el estado normal** y señalan las desviaciones respecto a él. Cuando la medición de calidad tarda horas en llegar, predicen el resultado antes de que llegue.

- Detección de anomalías — se entrena solo con datos normales, puntúa de forma continua y adapta los umbrales
- Eventos de operación y tiempos — transiciones de estado y tiempo transcurrido, para diagnosticar la propia máquina
- Predicción de proceso y de calidad — el valor medido se predice antes de medirlo (metrología virtual); el valor real se reincorpora para corregir la siguiente predicción
- Contexto de la evaluación — registro de reglas, historial de evaluaciones, estructura de activos, unidades físicas
- Análisis de causas — causas candidatas **ordenadas por prioridad**, cada una con una forma de comprobarla, y después pautas de corrección — **opcional** (requiere un modelo de lenguaje)
- Evaluaciones combinadas — series temporales e imágenes evaluadas juntas en un mismo flujo de trabajo

**Se puede empezar sin añadir un solo sensor.** Los datos de proceso y los eventos de operación que los controladores ya publican bastan para detectar pronto desgaste, obstrucciones y fugas — las transiciones de estado y los tiempos transcurridos cambian antes que la forma de onda.

**Analiza con cifras y explica en relación con el equipo.** Los nodos del flujo de trabajo evalúan a partir de los datos; se añade un modelo de lenguaje para leer ese resultado en relación con el equipo y la física. El resultado es una frase: «La zona 3 del secador superó su límite en 3,3 °C mientras bajaba la velocidad de línea, por lo que el tiempo de permanencia se multiplicó por 1,6. Esas dos variables suman el 70 % de la contribución a la desviación de espesor de esta tirada. Lo primero que cabe sospechar es que una permanencia más larga haya evaporado más disolvente — compruébelo con la pérdida de peso a lo largo del tramo de secado. Pruebe a bajar la zona 3 en 2 °C y observe si la desviación del siguiente rollo se reduce, antes de volver a ajustar la velocidad.» — las contribuciones proceden de los nodos; leerlas en relación con el equipo y convertirlas en **una hipótesis con una forma de comprobarla** es tarea del modelo de lenguaje. No declara una causa. **Mover la máquina corresponde a las personas.**

El modelo de lenguaje puede residir en sus propios servidores. Si se prescinde de él, **el contexto de la evaluación sigue ahí** — las reglas y el historial quedan para que las personas los lean.

**La vida útil remanente (RUL) funciona con la misma estructura de nodos — no «quedan tantos días», sino con qué urgencia requiere atención.**

![Puntuación de anomalía y umbral de alarma en un mismo widget](/assets/images/gen/services/tsloom-dashboard.jpg)

*No una sola cifra, sino su fundamento — umbral, modo de operación, agrupamiento.*

### 4. Vistas componibles e informes

**Las vistas se ensamblan igual que los flujos de trabajo. No hará falta una herramienta de BI aparte.**

No se elige entre un conjunto fijo de widgets — **el propio widget se compone a partir de primitivas.** Se colocan puntos de medición sobre un plano del proceso y se les vinculan datos.

**Los datos se vinculan directamente a la salida del flujo de trabajo.** Nada se traslada ni se transforma para llevarlo a un panel.

- Gráficos en tiempo real sobre grandes series temporales, gráficos de análisis por tipo
- Callout — composición de widgets a partir de primitivas
- Edición de formularios de informe, indicación de tolerancias, exportación

![El editor de Callout: puntos de medición colocados sobre el plano del proceso a la izquierda, datos y escena vinculados a la derecha](/assets/images/gen/services/tsloom-callout-edit.jpg)

*Los puntos se colocan sobre el plano a la izquierda y se vinculan a una tabla y a una escena a la derecha. Solo la zona 3 del secador aparece señalada.*

### 5. Operación de modelos

**Sigue acertando dentro de seis meses.**

La exactitud decae. Cambian las máquinas, cambian los materiales, pasan las estaciones. TSLoom **advierte por sí mismo esa caída** y entrena una versión nueva. Lo que no hace es **poner esa versión directamente en producción** — primero se ejecuta con los mismos datos que la versión en servicio, y solo pasa a ser candidata si lo hace mejor.

**Observar → advertir → reentrenar → comparar → sustituir → revertir.** La sustitución es automática o con la aprobación de su ingeniero, según se elija para cada proceso. Se aplica al nodo que ya está en ejecución, y **el flujo de trabajo no se reconstruye.**

![Del entrenamiento al despliegue, la vigilancia del rendimiento y la sustitución de versiones, como un solo ciclo](/assets/images/gen/services/tsloom-edgeai.svg)

### 6. Despliegue, operación y seguridad

**De una máquina a varias plantas — crece hasta donde haga falta.**

Para una sola máquina o una sola línea, **las evaluaciones, el entrenamiento, las vistas y los registros residen en un único servidor.** Cuando una evaluación tiene que ser rápida, **solo la evaluación se traslada** junto al equipo; si se crece más, crecen tanto la planta como el centro.

Dónde reside la evaluación es lo que determina la latencia — **el viaje de ida y vuelta de los datos es de aproximadamente 1 ms junto al equipo, unos pocos ms en un servidor de planta y decenas de ms a través de la nube**, según la red (el tiempo de inferencia es aparte y varía según el modelo). Allí donde hay que seguir el ritmo del proceso, la cercanía a la que se sitúe decide si puede adoptarse o no.

**Crecer nunca implica reconstruir el flujo de trabajo.** El flujo de trabajo, las vistas y las reglas de acceso son los mismos en los tres casos. Puede instalar todos los componentes en sus propios servidores y operar sin conexión saliente, o ejecutarlo en la nube.

![Solo se elige dónde se ejecuta el mismo flujo de trabajo](/assets/images/gen/services/tsloom-deployment.svg)

- Inferencia en el edge, servidores de entrenamiento y servidores de operación desplegados por separado
- Operación on-premises, en la nube o en red aislada

- Acceso a páginas por rol, historial de auditoría de solo adición, credenciales de acceso acotadas en alcance y en tiempo
- Paquetes de seguridad — red de control, registros de TI de la planta, niveles de respuesta (observar, bloquear, aislar)

![Control de acceso basado en roles y registros de auditoría](/assets/images/gen/services/tsloom-security.svg)

---

## Resultados que puede verificar por sí mismo

Estos resultados proceden de conjuntos de datos públicos de evaluación. La detección de anomalías supera el mejor resultado comunicado en la competición. Los datos de planta pertenecen al cliente; no los conservamos, por lo que esos resultados no se publican.

| Conjunto de datos | Resultado |
|---|---|
| **Detección de anomalías** — DCASE 2020 Task 2 (fan) | AUC medio de **0,837** entre los ID de máquina. Línea base oficial 0,658; mejor resultado comunicado en la competición 0,823 |
| **Predicción** — conjuntos de datos públicos run-to-failure (XJTU-SY, FEMTO) | Datos de máquinas operadas realmente hasta el fallo. **En la mayoría de los casos, el indicio apareció mucho antes de transcurrida la mitad de la vida útil** |

Todos los algoritmos empleados en esa validación **se entregan como nodos de producción**, de modo que podemos reproducir el mismo resultado con sus datos.

---

## Qué cambia

![El intervalo entre el primer indicio y el fallo es su tiempo para actuar](/assets/images/gen/services/tsloom-earlywarning.svg)

| | Antes | Después |
|---|---|---|
| **Los datos** | Se promedian y se resumen al entrar | Resolución completa de la señal — **700.000 puntos por segundo** |
| **La construcción** | Un proyecto de desarrollo por proceso, que parte de una especificación | Se conectan nodos probados en planta; sus propios ingenieros pueden modificarlo después |
| **Anomalías de proceso** | La causa se busca cuando la línea ya se ha detenido | La desviación respecto a lo normal se detecta pronto y queda tiempo para actuar |
| **Resultados de proceso** | Se espera a la medición antes de responder | Se predice el resultado y se ajustan las condiciones con antelación |
| **Análisis de causas** | Una hipótesis formada a partir de cifras y gráficos | Se leen la estructura del equipo y la física, y las causas se ordenan con una forma de comprobar cada una |
| **Vigencia de los modelos** | Alguien tiene que advertirlo, y la sustitución se hace a mano | La caída se detecta automáticamente, le sigue el reentrenamiento, y la sustitución es automática o con aprobación |
| **Vistas e informes** | Se compra una herramienta de análisis y después se desarrolla la integración | Paneles, widgets e informes de inspección desde la misma plataforma |
| **Sistemas existentes** | Un sistema nuevo choca con lo que ya está en operación | Se integra con los sistemas existentes y los amplía (MES, FDC, EDS, VM, APC y similares) |
| **Topología del sistema** | Un cambio de topología obliga a construirlo de nuevo | Se empieza con una máquina y se crece hasta donde haga falta — el flujo de trabajo sigue siendo el mismo |

**Su analítica existente permanece donde está.** FDC, VM, PdM y RCA no se desmontan; lo que se añade sobre ellos es **resolución, algoritmos, interpretación y mantenimiento**.

---

## Dónde se utiliza

Aquello a lo que se aplica una evaluación difiere según el proceso — un lote de obleas, una sola pieza, un solo lote de proceso o un tramo de algo que fluye. Se tratan los cuatro.

| Tipo de proceso | Unidad de evaluación | Ejemplo |
|---|---|---|
| **Semiconductores y displays** | Lote, oblea, dado | La metrología tarda horas, así que el espesor se predice solo con los sensores de la cámara y el siguiente lote se corrige antes de procesarse |
| **Ensamblaje discreto** — automoción, electrónica | Pieza, orden de trabajo | Los puntos de medición de un panel de puerta se sitúan sobre el plano, se evalúan frente a la tolerancia y se imprimen como informe |
| **Por lotes (batch)** — alimentación, farmacia, química | Lote de proceso, plan de control | Los elementos de control se registran por lote, y una desviación se sigue hasta la acción correctiva y una firma |
| **Continuo y roll-to-roll** — baterías, materiales | Rollo, intervalo de tiempo | La carga del recubrimiento del electrodo deriva hacia el límite de tolerancia, así que la abertura de la boquilla se ajusta antes del siguiente rollo |

Sea cual sea el tipo de proceso, la misma estructura sirve también para **el estado y el pronóstico de los equipos**, **los datos unificados de equipos y de proceso** y **la supervisión de seguridad**.

**Semiconductores y displays** — la adquisición de datos de equipos (EDA) suele operar a entre diez y veinte mil puntos por segundo; TSLoom ingiere 700.000 en un solo equipo de clase PC. Las divisiones y fusiones de lotes se conservan como genealogía para rastrear un problema hacia atrás, la evaluación se realiza sobre las coordenadas del sustrato y se imprime como informe, y cuando el control de proceso (APC) cambia una condición a partir de una predicción, ese hecho se conserva en un historial que no puede borrarse — la medición, cuando llega, queda junto a la predicción para poder comprobarla después. Los registros importantes llevan firma electrónica y, cuando se usa además metrología real, se mantiene un registro de calibración.

---

## Productos que funcionan con él

| | Cuándo se añade |
|---|---|
| **VURT-X** | El diagnóstico tiene que mover el equipo |
| **DeepVi** | La evaluación se hace sobre imágenes o vídeo |

Los tres comparten **un mismo inicio de sesión, un mismo conjunto de permisos y un mismo panel.** Añadir la evaluación visual a una evaluación de series temporales, o actuar sobre la máquina a partir de ella, no requiere desarrollo adicional. En conjunto forman la **VCANUS Suite** — empiece por lo que necesite y añada el resto más adelante sin cambiar la configuración.

---

## Próximos pasos

No es necesario cambiarlo todo. El flujo de trabajo que se valida en un proceso es el mismo que pasa al siguiente.

| | | |
|---|---|---|
| **1** | **Revisión de adecuación** | Determinamos juntos qué puede aportar cada máquina y hasta dónde llega la integración |
| **2** | **Prueba piloto** | Con sus propios datos, de la adquisición a la evaluación — un ciclo completo, ejecutado tal cual |
| **3** | **Un proceso en operación** | El flujo de trabajo validado entra en operación y se amplía proceso a proceso |

Para concertar una prueba piloto — **sales@vcanus.com**

La arquitectura, el alcance de la integración, el rendimiento medido y la validación están disponibles en un documento aparte, previa solicitud.
