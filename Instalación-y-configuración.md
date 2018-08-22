La librería fue escrita con el lenguaje C++ mediante Eclipse C/C++ Development Tools SDK. Para poder abrir este proyecto debe seguir los siguientes pasos:

1.  Instalar el IDE Eclipse: descargar los paquetes para su sistema operativo, accediendo al [sitio oficial de Eclipse](https://www.eclipse.org/downloads/packages/release/photon/r/eclipse-ide-cc-developers)   

Descomprimir y ejecutar Eclipse. 

2. Descargar y descomprimir en su equipo el [código fuente](https://github.com/lfurlan/ANPRforALL_pfc/tree/master/ANPRforALL_github).

3. Configurar OpenCV en eclipse. Se recomienda seguir los pasos propuestos en el [sitio oficial de OpenCV](https://docs.opencv.org/master/d7/d16/tutorial_linux_eclipse.html).

4. Importar proyecto: 
*  1. "File - Import - Existing Proyects into Workspace".
*  2. Seleccionar carpeta de proyecto descargado y finalizar.

5. Construir proyecto: "Build Proyect".

6. Pasar parametros
*  1. "Run - Run Configuration - Arguments".
*  2. Colocar el path de la imagen que se quiere analizar y la configuración deseado, ejemplo:
 `"Imagenes/1.jpg" 3`

7. Ejecutar.


Nota: Tener en cuenta que para este proyecto se utilizo la libreria Tesseract OCR directamente con el ejecutable construido para sistema operativo Windows (tesseract.exe). Esto es, en el **\src\Clases\Reconocedor.cpp** se invoca a **tesseract.exe**:
`system("tesseract imgPatente.jpg out -psm 7 -l lgf");` 
Si ud. esta utilizando otro sistema operativo debe cambiar el [ejecutable ](https://github.com/tesseract-ocr/tesseract/wiki/Downloads) correspondiente.



