# Librería de reconocimiento automático de números de patentes
ANPRforALL es una librería de reconocimiento automático de números de patentes diseñado e implementado por Lucas Gastón Furlan en el marco de Proyecto Final de la carrera Ingeniería en Informática de la Universidad Nacional del Litoral, Santa Fe, Argentina. Esta herramienta fue diseñada para capturar y digitalizar la numeración de automóviles argentinos. Al momento de su presentación se comprobó un funcionamiento aceptable para automóviles con patentes del tipo argentina (emitida en 1995-2015) y con patentes Mercosur (emitida desde 2016).

## Tecnologías utilizadas 
En la realización de este proyecto se utilizó tecnologías Open Source. Se utilizó el IDE Eclipse, la biblioteca OpenCV para el procesamiento digital de imágenes y el motor OCR Tesseract para el reconocimiento de los caracteres.

## Métodos de procesamiento digital de imágenes empleados
El diseño de esta librería se basó en los siguientes métodos, los mismos son presentados según la etapa de procesamiento del sistema en la cual se encuentran:
1. Preprocesamiento: escalado de imagen, normalización de iluminación (transformada Gamma).
2. Localización de la patente: operaciones morfológicas de Top-Hat o Bottom-Hat, umbralización Otsu, filtro de mediana y análisis estadísticos (proyecciones verticales y horizontales). 
3. Segmentación de los caracteres: detección de bordes Canny, transformada Hough, transformación de perspectiva, operaciones morfológicas de Top-Hat o Bottom-Hat, umbralización Otsu y análisis estadísticos (proyecciones verticales y horizontales).
4. Reconocimiento de caracteres: detección de cortornos y aproximación poligonal (entre otros algoritmos utilizados por la librería Tesseract OCR).
