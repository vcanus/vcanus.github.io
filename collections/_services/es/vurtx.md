---
lang: es
title: "VURT-X"
description: "VCANUS Plataforma de operación de celdas de fabricación"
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
  sub_heading: "Plataforma de operación de celdas de fabricación"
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
## VURT-X — Plataforma de operación de celdas de fabricación

**VURT-X** reúne robots, equipos de medición, ejes de movimiento y controladores en una sola pantalla, de modo que una celda se **compone y después se opera en el mismo lugar**. En vez de ir de un programa a otro según el dispositivo, la celda se monta en 3D, se escribe la secuencia, se verifica en simulación y se ejecuta desde la misma pantalla.

El mecanizado, la medición y la manipulación caben en un mismo ciclo.

**Las seis funciones principales de VURT-X**

- **Construcción de trayectorias y ejecución inmediata** — se importa una trayectoria de medición generada a partir de la geometría o se construye en pantalla fijando poses, y se ejecuta sin generar ni cargar código antes
- **Gemelo digital en tiempo real** — no solo los robots: el estado y las lecturas de equipos, sensores y cámaras muestran la celda en tiempo real
- **Entorno de trabajo integrado** — del registro de objetos a la composición de la escena, la escritura de la secuencia, la simulación y el control, en un solo programa
- **Acciones unitarias componibles** — las acciones unitarias que ofrece cada máquina se componen en una secuencia de orden y condiciones, de modo que mecanizado, medición y manipulación quedan en el mismo ciclo, y la forma de componerlas se mantiene aunque cambie el fabricante
- **Ramas simultáneas con unión** — un tramo se divide en ramas que se ejecutan a la vez en sus propios dispositivos, y la secuencia continúa cuando todas han terminado
- **Precisión de robot calibrada** (opción) — al montar la celda se fijan el origen y el plano de referencia, y los valores de corrección mecánica, distintos en cada robot, entran en el cálculo de la trayectoria. Consúltenos sobre el alcance que se aplica a su celda

---

## Dónde se sitúa VURT-X en el control

VURT-X **no sustituye al controlador de la máquina**. El movimiento unitario, la interpolación en tiempo real, los enclavamientos y la seguridad permanecen donde están.

<img src="/assets/images/gen/es/services/vurtx-control-layers.svg" alt="Dónde se sitúa VURT-X en el control" style="display:block; width:100%; height:auto; max-width:1100px; margin:0 auto;">

Un dispositivo con controlador propio se gobierna llamando a los movimientos unitarios de ese controlador como un paso de la secuencia. Un dispositivo sin controlador lo gobierna VURT-X directamente. Ambas formas conviven dentro de la misma celda.

---

## Dispositivos que forman una celda

- **Robots de varios ejes** — movimiento cartesiano y articular, llamada a programas del controlador
- **Robots de transporte** — traslado de material, carga y descarga
- **Equipos de medición 3D y láser** — desplazamiento a poses de medición para capturar la forma
- **Ejes y dispositivos de movimiento** — control de posición y velocidad
- **Cámaras de equipo** — alineación y comprobación
- **Efectores finales y dispositivos auxiliares** — herramientas, pinzas, entradas y salidas de señal
- **Integración genérica** — dispositivos que no encajan en las categorías anteriores

Aunque cambie el dispositivo, **la pantalla y la forma de operar que ve la planta siguen siendo las mismas**. Lo que difiere entre fabricantes — nombres de ejes, signos, límites de movimiento — lo absorbe el producto.

---

## Campos de aplicación

- **Mecanizado y acabado** — desbarbado, pulido, aplicación de recubrimientos y otros trabajos que siguen una trayectoria
- **Medición e inspección** — desplazamiento a poses de medición para capturar la forma
- **Logística y manipulación** — recoger y colocar, embalaje, etiquetado, traslado
- **Alta variedad y lotes pequeños** — producción en la que la pieza cambia a menudo y las trayectorias se rehacen con frecuencia

---

## Para quien fabrica máquinas

No hace falta escribir desde cero el software de operación para cada máquina nueva.

- **El sitio ya existe** — robots, transporte, medición, movimiento, señales e integración genérica tienen cada uno su lugar dentro del producto, y cada categoría tiene definidos los comandos que intercambia.
- **Lo que se añade es la capa de integración** — incorporar una máquina significa escribir una capa de integración para ella, tomando como modelo una máquina existente de la misma categoría.
- **El resto viene dado** — pantallas, escritura de secuencias, simulación, operación e historial se usan tal cual.

El esfuerzo se concentra en un solo punto: la integración de control.

---

## Conectado antes y después

- **[ViaLoom](/services/vialoom/)** — una trayectoria de medición creada a partir de la geometría se importa y se convierte en pasos de la secuencia.
- **[TSLoom](/services/tsloom/)** — los valores medidos y el historial de ejecución de la celda pasan a la operación de los equipos y a los informes de inspección.

La cadena se sostiene sin comprar software por separado y tener que enlazarlo.
