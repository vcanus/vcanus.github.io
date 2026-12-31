---
lang: es
title: "ViaLoom"
description: "VCANUS Plataforma CAM integrada de mecanizado y medición"
date: 2026-12-31
weight: 4
header_transparent: false
fa_icon: false
icon: "assets/images/icons/vialoom-icon.svg"
thumbnail: "/assets/images/gen/services/vialoom-thumb.webp"
image: "/assets/images/gen/services/vialoom-hero.webp"

hero:
  enabled: true
  heading: "ViaLoom"
  sub_heading: "De la geometría a la trayectoria. De la medición a la geometría."
  text_color: "#ffffff"
  background_color: ""
  background_gradient: true
  background_image_blend_mode: false
  background_image: "/assets/images/gen/services/vialoom-hero.webp"
  fullscreen_mobile: false
  fullscreen_desktop: false
  height: 660px
  buttons:
    enabled: false
    list: []
---
## ViaLoom — Plataforma CAM integrada de mecanizado y medición

**ViaLoom** genera trayectorias de mecanizado y trayectorias de medición a partir de la geometría de diseño, y a partir de los puntos medidos calcula de nuevo la geometría y la desviación. Generar la trayectoria y medir ocurren dentro de un mismo programa.

---

## El trabajo que se repite en planta

La trayectoria de mecanizado se escribe en el CAM, la medición en el software del equipo de medida y el movimiento del robot en otro programa más. El mismo modelo de diseño se prepara tres veces y el sistema de coordenadas se alinea tres veces.

Comparar el resultado medido con el diseño se hace en su mayor parte a mano. Reunir los puntos medidos en una geometría, superponerla al original y calcular dónde y cuánto se aparta es un proceso que se repite en cada medición.

Al montar un sensor en un robot, construir la trayectoria resulta más difícil. El sensor solo entrega valores dentro de su rango de medida y debe orientarse en una dirección determinada respecto a la superficie. Qué superficies hay que recorrer, en qué postura y cuántas veces para cubrirlas todas varía con cada geometría.

Y antes de mecanizar o medir de verdad, es difícil confirmar si la herramienta invade la superficie de diseño o si el brazo del robot toca un utillaje.

---

## Las 6 funciones esenciales de ViaLoom

- **Generación de trayectoria de mecanizado** — genera la trayectoria de la herramienta de corte a partir de la geometría de diseño. Del desbaste al acabado, hasta las posturas de 5 ejes en las que la herramienta debe inclinarse. Las trayectorias de mecanizado láser se apoyan en la misma estructura de trayectoria
- **Generación de trayectoria de medición** — genera la trayectoria a partir de las superficies que se van a medir y fija la dirección en que apunta el sensor y el paso según el método de medida. La postura del sensor se calcula a partir de la normal de la superficie y, si el sensor va montado en un robot o en una máquina multieje, también se calcula esa postura
- **Verificación por simulación** — el material que se retira a lo largo de la trayectoria se comprueba en pantalla. Los tramos en que la herramienta invade la superficie de diseño o alcanza un obstáculo, y las posturas que el robot no puede alcanzar, se localizan antes de producir
- **De la medición a la geometría** — genera una geometría tridimensional a partir de los puntos recogidos por el sensor. Si existe el diseño original, también calcula la diferencia respecto a él y muestra dónde y cuánto se aparta la pieza
- **Determinación de postura** — a partir de la diferencia entre el resultado medido y la geometría de diseño calcula los valores desconocidos: cómo está montado el sensor, cómo está dispuesta realmente la celda o, conocidos estos, en qué postura se encuentra ahora el objeto medido. El cálculo de la trayectoria parte de estos valores, de modo que si difieren de la realidad toda la medición se desvía con ellos
- **Un solo puesto de trabajo** — el mecanizado y la medición se tratan en la misma pantalla y en el mismo árbol de trabajo. La importación de modelos (STEP · IGES · STL · CATPart), el ajuste del sistema de coordenadas y las bibliotecas de herramientas y sensores son comunes a ambos

---

## De la geometría a la trayectoria

La trayectoria de corte abarca del desbaste al acabado. Se genera tomando la tolerancia como referencia para que la herramienta no invada la superficie de diseño, y las superficies a las que solo se llega inclinando la herramienta se calculan hasta la postura de 5 ejes. Las trayectorias de mecanizado láser se apoyan en la misma estructura de trayectoria.

La trayectoria de medición es de otra naturaleza. El sensor solo entrega valores si mide la superficie desde una distancia y una dirección determinadas, por lo que su postura se calcula a partir de la normal de la superficie y la distancia se fija de modo que la superficie quede dentro del rango de medida. Un sensor que mide por líneas recorre la superficie; uno que mide por áreas se detiene en cada posición. Si el sensor va montado en un robot o en una máquina multieje, también se calcula esa postura.

---

## Comprobar en pantalla antes de producir

El material que se retira a lo largo de la trayectoria se reproduce en pantalla. Los tramos en que la herramienta invade la superficie de diseño, los tramos en que el brazo del robot toca un utillaje o una fijación y las posturas que el robot no puede alcanzar se localizan antes de producir.

En la trayectoria de medición se comprueba además cuánto queda cubierto. Las superficies que el sensor no puede medir y las que quedan ocultas se muestran diferenciadas por color.

---

## De los puntos medidos a la geometría

A partir de los puntos recogidos por el sensor se genera una geometría tridimensional. Si existe el diseño original, también se calcula la diferencia respecto a él y se muestra dónde y cuánto se aparta la pieza. Lo medido en varias pasadas se alinea por las zonas en que se solapan y se integra en una sola geometría.

---

## La medición fija los valores desconocidos

Para calcular una trayectoria hay que saber cómo está montado el sensor y cómo está dispuesta realmente la celda. Si el valor del plano y la realidad difieren, toda la trayectoria queda desviada.

ViaLoom calcula estos valores a partir de la diferencia entre el resultado medido y la geometría de diseño. A la inversa, conocidos esos valores, determina en qué postura se encuentra ahora el objeto medido. Lo que aquí se determina vuelve a ser el punto de partida del cálculo de la trayectoria.

---

## Mecanizado y medición en un mismo puesto

El modelo se importa una vez y el sistema de coordenadas se ajusta una vez. Las bibliotecas de herramientas y sensores, el árbol de trabajo y la presentación de los resultados calculados son comunes al mecanizado y a la medición.

La geometría y la desviación obtenidas en la medición pasan a ser, a su vez, la entrada de una trayectoria de mecanizado. El camino de la geometría a la trayectoria y el camino de la medición a la geometría se encuentran en un mismo lugar.

---

## Dónde aporta más

- Cuando el mecanizado y la medición se realizan en la misma celda
- Cuando el sensor o la herramienta van montados en un robot o una máquina multieje y hay que calcular trayectoria y postura a la vez
- Cuando comparar los resultados medidos con el diseño es una tarea que se repite
- Cuando la geometría es tan compleja que construir la trayectoria a mano resulta difícil
