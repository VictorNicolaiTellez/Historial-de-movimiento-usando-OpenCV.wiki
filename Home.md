# 🧍 Stickman con historial de movimiento usando OpenCV

### 🎥 Visualización de movimientos humanos en tiempo real

> “MediaPipe se usó únicamente para obtener los puntos de la pose humana; todo el procesamiento, visualización y grabación del stickman se hace con OpenCV.”

La visualización constituye una de las partes más importantes del proyecto, ya que permite representar de forma clara y dinámica los movimientos humanos detectados por el sistema.
Una vez que MediaPipe obtiene las coordenadas de los puntos clave del cuerpo (como cabeza, hombros, codos, caderas, rodillas o tobillos), estos son procesados en tiempo real por OpenCV para dibujar una figura tipo stickman sobre un lienzo digital.

Cada punto se conecta mediante líneas que representan las articulaciones del cuerpo, dando lugar a una figura esquelética que reproduce los movimientos de la persona frente a la cámara.
Además, se implementó un sistema de historial de trayectorias, mediante el cual se guarda la posición previa de los puntos, permitiendo visualizar el recorrido de los movimientos realizados.
De esta forma, el stickman no solo muestra la postura actual del usuario, sino también la trayectoria y fluidez de sus movimientos.

El diseño de la visualización fue pensado para ser ligero y eficiente, manteniendo una actualización fluida incluso con tasas altas de fotogramas.
Se añadieron opciones de color y grosor en las líneas para diferenciar las articulaciones principales y facilitar la interpretación visual del movimiento.
En conjunto, este proyecto permite observar de manera intuitiva cómo se capturan, procesan y representan los movimientos humanos mediante visión por computadora, sirviendo tanto para análisis de postura como para propósitos educativos o experimentales.

---

## 📚 Descripción general

Este proyecto tiene como objetivo capturar y representar en tiempo real los movimientos de una persona mediante una figura tipo stickman (muñeco de líneas) animada.
El sistema detecta los puntos clave del cuerpo humano y los utiliza para dibujar un modelo simplificado que refleja los movimientos capturados por la cámara. Además, el stickman incluye un historial de trayectorias, permitiendo visualizar la evolución y desplazamiento del movimiento a lo largo del tiempo.

Para la detección de poses humanas se utilizó MediaPipe, una herramienta de Google especializada en el seguimiento de puntos corporales. Sin embargo, el resto del procesamiento —incluyendo la reconstrucción visual, el seguimiento de trayectorias, la animación y la grabación de resultados— se implementó completamente en OpenCV, lo que permite un control total sobre la visualización y la manipulación de los datos.

El proyecto fue desarrollado como práctica de la asignatura Imagen Digital, en la que se trabajó con procesamiento de imágenes, visión por computadora y análisis de movimiento. La actividad consistía en aplicar los conocimientos de OpenCV en un proyecto práctico, donde se pudieran demostrar las capacidades de detección, seguimiento y representación visual en tiempo real.

El resultado es una aplicación capaz de:

* Detectar la postura de una persona en tiempo real mediante la cámara.

* Dibujar un stickman articulado que imita sus movimientos.

* Mantener un historial visual de las trayectorias de las extremidades.

* Permitir la grabación y análisis de los movimientos registrados.

<p align="center">
  <img src="https://github.com/tu_usuario/tu_repo/wiki/assets/demo.gif" width="500">
</p>

---

## 🔗 Navegación
- [📖 Contexto del Proyecto](https://github.com/VictorNicolaiTellez/Historial-de-movimiento-usando-OpenCV/wiki/1.%E2%80%90Contexto-del-Proyecto)
- [🧩 Evolución de la Idea](https://github.com/VictorNicolaiTellez/Historial-de-movimiento-usando-OpenCV/wiki/2.%E2%80%90Evoluci%C3%B3n-de-la-Idea)
- [⚙️ Funcionamiento Técnico](https://github.com/VictorNicolaiTellez/Historial-de-movimiento-usando-OpenCV/wiki/3.%E2%80%90Funcionamiento-T%C3%A9cnico)
- [🧠 Aprendizajes y Conclusiones]](https://github.com/VictorNicolaiTellez/Historial-de-movimiento-usando-OpenCV/wiki/4.%E2%80%90Aprendizajes-y-Conclusiones)
- [🧍 Autor y Créditos](https://github.com/VictorNicolaiTellez/Historial-de-movimiento-usando-OpenCV/wiki/5.%E2%80%90Autor-y-Cr%C3%A9ditos)


