# FPSMatrix

Benchmark gratuito para Windows: mide tu PC, te da un puntaje con rango tipo ranking
y te dice qué juegos puedes jugar y a cuántos FPS en calidad alta, media y baja.
Incluye una guía para empezar en el gaming de PC, un asistente y optimizaciones
reversibles de Windows. El Afinador, el Modo partida, las Estadísticas y el Autoajuste A/B
también son gratis.

## Descargar

**[Descargar FPSMatrix 3.0.6 para Windows](https://github.com/galeizen2006-tech/nivelgamer-releases/raw/main/v3.0.6/FPSMatrix-Windows.zip)**

Descomprime el zip y abre `FPSMatrix.exe`. Funciona en Windows 10 y 11.

Si Windows muestra "Windows protegió su PC", toca **Más información** y luego **Ejecutar de todas formas**.

## Actualizaciones

FPSMatrix revisa `latest.json` de este repositorio al abrirse y, si hay una versión nueva, te ofrece
actualizarla con un clic. Cada versión va firmada y el programa rechaza cualquier archivo
que no sea oficial (`FPSMatrix.exe.sig`).

Este repositorio solo contiene las versiones publicadas del programa.

FPSMatrix antes se llamaba NivelGamer. Si ya lo tenías instalado, se actualiza solo y conserva tus resultados.

## Componentes de terceros

El sensor opcional de temperatura del procesador usa [PawnIO](https://github.com/namazso/PawnIO) de namazso
(GPL v2 con excepción) y sus [módulos](https://github.com/namazso/PawnIO.Modules) (LGPL 2.1). El driver no viene en el
programa: si lo pides, se instala con winget desde la página de su autor. Los módulos van incluidos sin modificar.
Las licencias están en la carpeta `licencias` del zip.
