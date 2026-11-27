# Procedural Normal Map & Low-Point Mapper (Unity C#)

Herramienta interactiva desarrollada en **Unity** con **C#** para la generación procedural de *normal maps* en tiempo real y la detección automática de las 10 zonas más bajas de una superficie para el posicionamiento dinámico de objetos 3D.

---

## Características principales

* **Generación procedural de Normal Maps (`Texture2D`):** Construcción en tiempo real de texturas `RGBA32` con *mipmaps* a partir de mapas de alturas (`mapaAlturas`) y cálculo de pendientes mediante vecinos con envoltura modular (`% resolucion`) para evitar costuras en los bordes.
* **4 algoritmos de ruido configurables:**
  * `Perlin`: Ruido continuo de Perlin 2D (`Mathf.PerlinNoise`).
  * `Senoidal`: Combinación normalizada de ondas seno y coseno escaladas por $\pi$.
  * `OlasCombinadas`: Producto de funciones trigonométricas remapeado al rango $[0, 1]$.
  * `Concreto`: Síntesis fractal de 3 octavas de Perlin ponderadas ($60\%$, $30\%$, $10\%$) con ajuste de contraste exponencial.
* **Detección y filtrado de puntos bajos:** Ordenamiento de elevaciones de menor a mayor y selección de hasta **10 puntos** separados por una distancia euclidiana mínima en espacio UV (`0` a `1`), traducidos posteriormente a las coordenadas locales de la malla.
* **Instanciación reactiva en escena:** Actualización dinámica de prefabs sobre los puntos detectados únicamente cuando cambian sus coordenadas, optimizando el rendimiento en tiempo de ejecución.
* **Interfaz y control de cámara en tiempo real:** Panel UI con **TextMeshPro** para ajustar resolución, escala, fuerza del relieve y tipo de ruido, acompañado de rotación orbital de cámara para inspeccionar el material.

---

## Arquitectura del proyecto

| Script | Responsabilidad |
| :--- | :--- |
| `GeneradorNormalMap.cs` | Genera el mapa de alturas según el tipo de ruido, calcula las normales con envoltura de bordes, asigna `_BumpMap` al material y filtra los 10 puntos más bajos en UV. |
| `ControladorUINormalMap.cs` | Conecta los controles de interfaz (sliders, dropdowns y botones con TextMeshPro) con los parámetros públicos del generador en tiempo real. |
| `InstanciadorPuntosBajos.cs` | Monitorea cambios en la lista de puntos bajos e instancia/actualiza los objetos 3D en espacio mundial con *offset* vertical configurable. |
| `RotacionCamera.cs` | Controla la rotación orbital e inspección visual del objeto sobre el que se proyecta el *normal map*. |

---

## Ejecución del proyecto

1. Ve a la sección **[Releases]** de este repositorio y descarga el archivo `.zip` correspondiente a la última versión.
2. Descomprime toda la carpeta en tu equipo (asegúrate de conservar juntos el archivo `.exe`, la carpeta `_Data` y las librerías `.dll`).
3. Ejecuta el archivo `.exe` para iniciar la aplicación interactiva.


