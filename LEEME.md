# Gestor de mods accesible

Programa gratuito para Windows que instala, actualiza y desinstala mods de
videojuegos, pensado para usarse con lector de pantalla (NVDA). Todo se maneja
con el teclado y el programa anuncia cada resultado.

- Busca tus juegos automáticamente (Steam, GOG, Epic y carpetas del equipo).
- Descarga los mods de un catálogo con firma digital y comprueba la huella de
  cada archivo antes de instalarlo.
- Antes de cambiar un archivo del juego hace copia de seguridad. Si algo falla,
  el juego vuelve a quedar como estaba.
- Avisa cuando hay versiones nuevas de los mods y del propio programa.

## Cómo descargarlo e instalarlo

1. Entra en la página de versiones:
   https://github.com/lucifernava/gestor-mods-accesible/releases/latest
2. En la sección "Assets", descarga el archivo `GestorMods-0.3.0.zip`.
3. (Opcional) Comprueba que el archivo es el original. Abre PowerShell en la
   carpeta de descargas y escribe:

       Get-FileHash GestorMods-0.3.0.zip

   El resultado debe ser exactamente:

       E938B631D91BEFF1E784B0BD7B8EB0B1D799E453746195DD05252F158891FE57

4. Extrae el .zip (menú contextual, "Extraer todo") en una carpeta tuya, por
   ejemplo en Documentos. No lo pongas en "Archivos de programa": así el
   programa puede actualizarse solo.
5. Abre `GestorMods.exe` dentro de la carpeta `GestorMods`.

### Actualizar el programa

No hace falta volver a descargarlo. Cuando hay una versión nueva, el programa
avisa al abrirse (también puedes buscarla en el menú Ayuda, "Buscar
actualización del programa"). Elige "Actualizar ahora": se descarga, se
comprueba y el programa se abre solo con la versión nueva. Tus mods, juegos y
opciones se conservan.

### Aviso de Windows

El programa no tiene firma de editor (es un certificado de pago), así que la
primera vez Windows puede mostrar "Windows protegió su PC". Para abrirlo:
elige "Más información" y después el botón "Ejecutar de todas formas". Si no
te fías, comprueba antes la huella como en el paso 3.

## Atajos de teclado

Generales:
- Control+Tab: cambiar entre las pestañas Mods y Juegos. Control+1 y Control+2: ir a cada una.
- Alt+L: ir a la lista. Alt+S: ir al campo Estado, donde queda el último mensaje.
- Escape: detener una descarga o una búsqueda.
- F1: ayuda con todos los atajos. Control+P: opciones. Alt+F4: salir.
- Tecla de aplicaciones o Mayúsculas+F10 sobre una lista: menú con sus acciones.

Pestaña Mods:
- Alt+T: vista (Todos, Instalados, No instalados, Con actualización). Control+Mayúsculas+1 a 4: cambiar de vista directamente.
- Alt+J: elegir el juego. Control+F o Alt+B: buscar un mod.
- Alt+E: solo mods en español.
- Intro o Alt+N: información del mod.
- Alt+I: instalar. Alt+U: actualizar. Alt+D: desinstalar.
- Alt+R: restaurar la copia de respaldo. Alt+C: eliminar la copia de respaldo.
- F5: buscar actualizaciones de los mods instalados.

Pestaña Juegos:
- F5: buscar juegos automáticamente.
- Control+O: elegir a mano la carpeta del juego. Control+R: quitar la carpeta elegida.
- Control+E: abrir la carpeta en el Explorador. Control+B: carpetas donde buscar.

## Licencia

Uso gratuito; todos los derechos reservados. No se permite copiarlo ni
redistribuirlo. Detalles en [LICENCIA.txt](LICENCIA.txt).

El programa incluye 7-Zip (licencia GNU LGPL, https://www.7-zip.org) y otros
componentes de terceros con sus propias licencias: ver
[TERCEROS.txt](TERCEROS.txt).
