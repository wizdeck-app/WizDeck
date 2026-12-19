# Auditoría de la web oficial — diciembre de 2026

## Objetivo

Alinear la página publicada en GitHub Pages con las capacidades verificables de la beta, sin rediseñar ni retirar las capturas reales existentes.

## Hallazgos que deben corregirse en `docs/index.html`

1. **Instalación:** la web afirma que existe un instalador que configura WizDeck como interfaz principal. El README actual indica que la instalación disponible consiste en descargar el ZIP, descomprimirlo y ejecutar `WizDeck.exe`. El instalador de primeros pasos y el arranque directo como aplicación principal figuran en desarrollo.
2. **Compatibilidad:** la referencia de desarrollo y pruebas es ROG Xbox Ally X con Windows. La compatibilidad ampliada con otros modelos y portátiles Windows está en desarrollo; no debe anunciarse compatibilidad general con toda la familia ROG Ally como si estuviera validada.
3. **WizHUD y Armoury Crate:** no afirmar que WizHUD sustituye a Armoury Crate ni que existe una restauración automática al desinstalar. El README documenta la apertura de WizHUD con Y dentro de WizDeck.
4. **WizMusic:** describir archivos locales, sesiones multimedia de Windows y listas de Spotify/YouTube Music mediante sus integraciones oficiales. Aclarar que WizDeck no elimina los anuncios de esos servicios; la escucha sin anuncios depende de Premium o de música propia.
5. **Descarga:** enlazar siempre a la página oficial de releases y explicar el procedimiento ZIP → descomprimir → ejecutar `WizDeck.exe`.
6. **Estado beta:** mostrar que se trata de una beta pública en desarrollo activo y dirigir a las notas de la versión para conocer los cambios y limitaciones.

## Texto recomendado para los pasos de instalación

1. **Descarga la Beta** — Descarga el ZIP de la última versión desde GitHub Releases.
2. **Descomprime WizDeck** — Extrae el ZIP en la carpeta que prefieras y ejecuta `WizDeck.exe`. No necesitas instalar .NET.
3. **Abre y juega** — WizDeck detectará los juegos instalados de las tiendas compatibles. Selecciona un juego en su ficha para iniciarlo.

## Texto recomendado para compatibilidad

> WizDeck se desarrolla y prueba principalmente en ROG Xbox Ally X con Windows 11. La compatibilidad con otros modelos ROG Ally y otras portátiles Windows está en desarrollo. Algunas funciones dependen del hardware y del firmware.

## Texto recomendado para WizMusic

> WizMusic admite archivos locales, sesiones multimedia de Windows y listas de Spotify y YouTube Music mediante sus integraciones oficiales. No elimina los anuncios de esos servicios: para escuchar sin anuncios necesitas sus planes Premium o música propia.

## Referencia de estado consultada

- README del repositorio: instalación ZIP, funciones disponibles y apartado «En desarrollo».
- `update-beta.json`: versión y notas del canal Beta.
- Página: `docs/index.html`.

## Nota de implementación

La página actual contiene varias capturas incrustadas directamente como cadenas Base64 y supera los 6 MB. La actualización integral mediante el endpoint de contenidos de GitHub falló al transmitir el archivo completo. Por eso esta auditoría se separa en un documento pequeño y revisable; no se ha sobrescrito la página publicada ni se han eliminado sus imágenes.
