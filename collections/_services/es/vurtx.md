---
lang: es
title: "VURT-X"
description: "VCANUS Plataforma de control integrado de celdas de fabricación"
date: 2019-10-03
weight: 3
header_transparent: false
fa_icon: false
icon: "assets/images/icons/vurtx-icon.svg"
thumbnail: "/assets/images/gen/services/vurtx-thumb.webp"
image: "/assets/images/gen/services/vurtx-hero.webp"

hero:
  enabled: true
  heading: "VURT-X"
  sub_heading: "Plataforma de control integrado de celdas de fabricación"
  text_color: "#ffffff"
  background_color: ""
  background_gradient: true
  background_image_blend_mode: false
  background_image: "/assets/images/gen/services/vurtx-hero.webp"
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
## VURT-X — Plataforma de control integrado de celdas de fabricación

**VURT-X** controla robots, equipos de medición y ejes de movimiento directamente desde una pantalla 3D. **Basta con un solo robot** — construya la trayectoria, ejecútela y siga la pose y el estado en pantalla. A medida que se añaden dispositivos, forman una celda en la misma pantalla, con el orden y las condiciones gestionados en conjunto.

Ya no hace falta ir de un programa a otro para cada dispositivo. Escriba la secuencia, verifíquela en simulación y ejecútela desde esa misma pantalla.

Mecanizado, medición y manipulación caben en un solo ciclo.

<img src="/assets/images/gen/services/vurtx-screen.webp" alt="VURT-X: vista 3D de una celda de once robots con su secuencia." style="display:block; width:100%; height:auto; max-width:820px; border-radius:6px; margin:0 auto;">

---

## Lo que se repite en planta

El mismo trabajo se repite donde se usan las celdas y donde se construyen.

- **Tiempo que se va en la preparación** — posiciones que el plano ya contiene se vuelven a enseñar cada vez que cambia la referencia, y queda menos tiempo para el ajuste fino.
- **Herramientas separadas** — generar la trayectoria, mover el robot y reunir los valores medidos ocurren cada uno en un programa distinto.
- **Una planta que no se ve** — hay que acercarse a la celda para saber en qué postura está el equipo y qué está haciendo.

Si cambia la referencia, la trayectoria se genera de nuevo; si se desarrolla una máquina nueva, el software de operación se desarrolla otra vez. Incluso una línea que repite el mismo trabajo puede perder precisión con el tiempo y necesitará calibración.

---

## Las seis funciones principales

- **Construcción de trayectorias y control directo** — se importa una trayectoria de medición generada a partir de la geometría o se construye en pantalla fijando poses, y se ejecuta sin generar ni cargar código antes. Varios movimientos se agrupan en una trayectoria y se recorren sin paradas
- **Gemelo digital en tiempo real** — no solo los robots: el estado y los resultados de equipos, sensores y cámaras muestran la celda en tiempo real
- **Entorno de trabajo integrado** — registro de modelos 3D, composición de la escena, creación de secuencias, simulación y operación en un mismo programa
- **Acciones unitarias combinables** — las acciones unitarias que ofrece cada máquina se combinan por orden y condición en una sola secuencia, de modo que mecanizado, medición y manipulación quedan en el mismo ciclo, y la forma de combinarlas no cambia entre fabricantes
- **Ramas simultáneas con reunión** — un tramo se divide en ramas que corren en sus propios dispositivos, y la secuencia avanza cuando todas han terminado
- **Precisión de robot calibrada** (opción) — el origen y el plano de referencia se fijan al montar la celda, y los valores de calibración mecánica, distintos en cada robot, entran en el cálculo de la trayectoria. Consúltenos el alcance que aplica a su celda

<img src="/assets/images/gen/es/services/vurtx-workspace-flow.svg" alt="Del registro a la operación, en un mismo programa — montar la celda, escribir la secuencia, verificar en simulación, operar." style="display:block; width:100%; height:auto; max-width:1100px; margin:0 auto;">

---

## Construir la trayectoria y mover el robot directamente

VURT-X **envía poses y trayectorias directamente al robot**. Calcula la cinemática inversa y la envía al controlador del robot. No hay código que generar ni subir. La interpolación en tiempo real del movimiento unitario, los enclavamientos y la seguridad siguen en el controlador.

<img src="/assets/images/gen/services/vurtx-robot-control.webp" alt="Panel de control de VURT-X — la pose se fija con ángulos de articulación o coordenadas XYZ." style="display:block; width:100%; height:auto; max-width:820px; border-radius:6px; margin:0 auto;">

**Movimiento de trayectoria continua** — varios movimientos pueden agruparse en una sola trayectoria y recorrerse sin detenerse entre puntos. Se usa en tramos que deben seguir una trayectoria de forma pareja. El alcance soportado varía según el modelo de robot.

Una máquina de mecanizado o medición con programa propio lo invoca como un solo paso de la secuencia, y los amarres y utillajes sin controlador los acciona VURT-X. Los tres conviven dentro de una misma celda.

<img src="/assets/images/gen/es/services/vurtx-control-layers.svg" alt="Lo que asume VURT-X en módulos y en máquinas" style="display:block; width:100%; height:auto; max-width:1100px; margin:0 auto;">

---

## Acciones unitarias combinadas en un ciclo

Las acciones unitarias que ofrece cada máquina se combinan por orden y condición. Girar, tomar la pieza, amarrar, abrir la puerta, llamar a un programa de mecanizado, ir a la pose de medición y escanear quedan **dentro de una sola secuencia**. La forma de combinarlas no cambia entre fabricantes.

<img src="/assets/images/gen/es/services/vurtx-unit-actions.svg" alt="Acciones unitarias combinadas en un ciclo — cómo las acciones unitarias de cada máquina entran en una secuencia." style="display:block; width:100%; height:auto; max-width:1100px; margin:0 auto;">

- **Un ciclo para un proceso combinado** — los pasos de mecanizado, medición y manipulación entran juntos. Trabajos de distinta naturaleza no se montan por separado.
- **Las acciones de E/S, igual** — un amarre, un plato o un utillaje gobernado por señales de PLC entra como un paso de escritura de señal; la secuencia espera la señal de confirmación antes de seguir, con un límite de espera fijado al lado.
- **Ramas simultáneas con reunión** — un tramo se divide en varias ramas, a cada rama se le asignan sus dispositivos, y la secuencia avanza cuando todas han terminado.

Contamos con la tecnología para seguir un objeto en movimiento y medirlo o mecanizarlo sin detener la línea.

<img src="/assets/images/gen/services/vurtx-sequence.webp" alt="Una secuencia con tres tramos: retirada de rechazos, medición y desbarbado." style="display:block; width:100%; height:auto; max-width:820px; border-radius:6px; margin:0 auto;">

---

## Módulos y máquinas

**Módulos** — VURT-X les envía poses y señales directamente. Reunidos, forman una máquina.

- **Robots articulados** — recorren una trayectoria en poses de mecanizado, medición y manipulación
- **Mesas y ejes rotativos** — cambian la pose de la pieza
- **Pinzas y herramientas** — toman la pieza y la depositan
- **Bridas y utillajes** — sujetan y sueltan mediante una señal
- **Cámaras y sensores** — se usan junto a ellos para alineación y estado

**Máquinas** — tienen controlador y programa propios, y se invocan como un paso de la secuencia.

- **Equipos láser y de mecanizado** — se invoca el programa del controlador
- **Equipos de medición 3D y escáneres** — adoptan la pose de medición y envían los valores
- **Robots de transporte** — llevan la pieza dentro y fuera de la celda

Cambie el dispositivo que cambie, **la pantalla y el modo de operar siguen siendo los mismos en planta**. Nombres y signos de ejes, límites de movimiento y cuanto difiera según el modelo lo absorbe el producto. Un tipo que no esté en la lista se conecta mediante la integración de uso general.

---

## Campos de aplicación

- **Mecanizado y acabado** — desbarbado, pulido, aplicación de recubrimientos y otros trabajos guiados por trayectoria
- **Medición e inspección** — llevar un escáner 3D y desplazarse a poses de medición
- **Logística y manipulación** — pick and place, embalaje, etiquetado, transporte
- **Alta variedad y bajo volumen** — producción donde la pieza cambia a menudo y las trayectorias se generan de nuevo con frecuencia

El beneficio es mayor donde tanto las trayectorias como los requisitos cambian con frecuencia.

<img src="/assets/images/gen/services/vurtx-applications.webp" alt="Campos de aplicación — trayectorias de desbarbado y pulido, medición, una celda pequeña de dos máquinas y un robot, cuatro robots de fabricantes distintos." style="display:block; width:100%; height:auto; max-width:820px; border-radius:6px; margin:0 auto;">

**Las piezas grandes que cuesta mover se quedan donde están.** En objetos largos y pesados como palas o alas, un cabezal de medición va sobre un robot móvil que se desplaza junto a la pieza y la mide por tramos. Las posiciones de parada y las poses de medición se comprueban en 3D.

<img src="/assets/images/gen/services/vurtx-mobile-measurement.webp" alt="Un robot móvil con cabezal de medición mide una pala eólica por tramos, en la vista 3D" style="display:block; width:100%; height:auto; max-width:820px; border-radius:6px; margin:0 auto;">

---

## Para quien fabrica máquinas

De los módulos a la máquina, y de las máquinas a la celda. Quedarse en una sola máquina es una solución completa.

- **Los módulos forman una máquina, y las máquinas una celda** — reúna módulos como el brazo robótico, los ejes, la pinza y los sensores en una máquina, y luego las máquinas en una celda. La secuencia se verifica al instante máquina por máquina.
- **Quedarse en una sola máquina está bien** — registre los módulos y dispondrá de la pantalla de mando, el editor de secuencias y la vista 3D. Lo mismo vale si fabrica y entrega una única máquina.
- **Sin volver a desarrollar el software de operación** — pantallas, edición de secuencias, simulación y operación ya están. Desaparece el desarrollo desde cero para cada máquina.
- **Responda rápido a los cambios** — si cambia un requisito del cliente, edite la secuencia y la siguiente ejecución lo recoge. Los cambios tras la entrega funcionan igual.

---

## Cómo se implanta

- **Se abre en el navegador** — en el PC de planta no se instala nada. Con solo la dirección, la misma pantalla está disponible desde la oficina.
- **Se ejecuta dentro de la fábrica** — el producto corre dentro de la fábrica. Las mediciones y los registros no salen de ella. A cada dispositivo se le puede asignar un responsable, y los roles tienen cuatro niveles.
- **Se empieza por una sola máquina** — basta con registrar un robot para construir una trayectoria y ejecutarla. Al añadir dispositivos, forman una celda en la misma pantalla.

Le acompañamos en la selección y disposición de los dispositivos, el registro de los modelos 3D y la primera secuencia. El alcance y las licencias se acuerdan en la consulta, según cómo esté montada la celda.

---

## Conectado antes y después

- **[ViaLoom](/services/vialoom/)** — una trayectoria de medición creada a partir de la geometría se importa y se convierte en pasos de la secuencia.
- **[TSLoom](/services/tsloom/)** — los valores medidos se guardan automáticamente; el dictamen y el informe corren a cargo de TSLoom.

Los tres productos son tecnología propia de VCANUS. Entre ellos no hace falta desarrollar ningún programa de integración. La instalación, los permisos y el alta de artículos siguen formando parte de la puesta en marcha.
