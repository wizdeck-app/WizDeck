# WizDeck

Interfaz tipo consola para portátiles Windows, desarrollada y probada en una ROG Xbox Ally X.

Estoy construyendo WizDeck para encender la consola y jugar sin pasar por el escritorio ni abrir cinco lanzadores distintos. Reúne los juegos instalados de Steam, Epic, Xbox/Game Pass, Ubisoft Connect y EA app en una sola biblioteca navegable con el mando, con un panel rápido para energía, pantalla, red, música y ajustes del sistema.

> **Estado:** beta pública en desarrollo activo. La uso a diario en mi consola y publico versiones pequeñas y frecuentes. El canal Beta recibe las novedades primero; el canal Estable solo recibe versiones ya probadas.

## Qué hace hoy

- **Inicio tipo consola** — juegos recientes con carátulas, arte de fondo del juego seleccionado, ficha de detalle y botón Jugar. Un juego solo se lanza desde su ficha, nunca al navegar.
- **Biblioteca por tiendas** — Instalados, Steam, Epic, Xbox, Ubisoft, EA y Aplicaciones, con pestañas y cambio de tienda con LB/RB. Detección automática de juegos instalados sin pedir contraseñas: cada tienda mantiene su propia sesión en Windows.
- **Tres diseños completos** — Órbita Cristal, Luz Serena y Forja Neón, seleccionables al instante en Ajustes. Cambian colores, formas, iconos y tipografía de toda la interfaz, incluido el HUD.
- **HUD lateral** — panel contenido a un lado de la pantalla con perfiles de energía, batería, mando, volumen, wifi, música, navegador, pantalla y sistema, sin tapar el juego.
- **Perfiles de energía reales** — Silencioso (13 W), Equilibrado (17 W) y Turbo (25 W en batería, 35 W enchufado) a través del firmware ASUS, con temperaturas en directo, perfil por juego y píldora de rendimiento sobre el juego. El TDP personalizado sigue en desarrollo: prefiero marcarlo como «Próximamente» antes que fingir un ajuste que el firmware no confirma.
- **Límite de carga de batería** — 80 %, 90 % o 100 %, con confirmación de lectura del firmware y reaplicación automática al abrir la app.
- **Pantalla y red sin salir de la app** — resolución 1080p/900p/720p, 60/120 Hz, brillo, volumen y salidas de audio, wifi con contraseña mediante teclado propio y Bluetooth.
- **Música** — canciones locales, sesiones multimedia de Windows y listas de Spotify/YouTube Music mediante sus API oficiales. Sin bloqueadores para saltarse anuncios de esos servicios: sin anuncios solo con Premium o con música propia.
- **Navegador integrado** — WebView2 con pestañas, favoritos, teclado propio y bloqueador de anuncios/rastreadores para la web en general.
- **Actualizaciones desde la app** — canales Beta y Estable separados, descarga con progreso y aplicación solo tras confirmación. Cambiar de canal nunca baja de versión.
- **Arranque protegido** — modo seguro automático si un arranque anterior no llegó a abrir la ventana, instancia única y registro de diagnóstico local.

## Controles

| Botón | Acción |
| --- | --- |
| Cruceta / stick izquierdo | Moverse |
| A | Elegir |
| B | Atrás / cerrar |
| LB / RB | Cambiar de sección, tienda o categoría |
| Y (dentro de WizDeck) | Abrir el HUD |
| ◀ ▶ | Ajustar el valor seleccionado |

También funciona con pantalla táctil, ratón y teclado. Incluye un modo seguro de navegación para que la emulación de teclado/ratón de otros paneles no active juegos por accidente.

## Descargar e instalar

1. Descarga el ZIP de la [última release](https://github.com/wizdeck-app/WizDeck/releases).
2. Descomprímelo donde quieras y ejecuta `WizDeck.exe`. Es un ejecutable autocontenido para Windows x64; no requiere instalar .NET ni nada más.
3. Si Windows muestra el aviso de SmartScreen («Windows protegió tu PC»), pulsa «Más información» y después «Ejecutar de todas formas». Aparece porque la app todavía no está firmada con un certificado comercial.
4. Para actualizar, usa el botón de Ajustes → Actualizaciones y soporte. No borres `%AppData%\WizDeck`: ahí viven los ajustes, perfiles por juego, favoritos y portadas.

Para probar las novedades antes que nadie, elige el canal **Beta** en Ajustes → Actualizaciones y soporte. El canal **Estable** va más despacio a propósito.

## En desarrollo

- Biblioteca completa de cada tienda con juegos comprados sin instalar, vinculando cuentas tienda a tienda con los accesos oficiales.
- TDP personalizado y control RGB físico de los anillos, cuando exista una vía segura y confirmada en este hardware.
- Instalador de primeros pasos y arranque directo como app principal de la consola.
- Soporte para más portátiles Windows (ROG Ally, Legion Go, MSI Claw) con detección automática de hardware.

## Notas técnicas

Aplicación nativa en C# con Avalonia, compilada como ejecutable único autocontenido para `win-x64`. Sin cuentas propias, sin telemetría y sin contraseñas de tiendas: las sesiones las gestiona cada servicio en Windows y los tokens de música se guardan cifrados con DPAPI.

Los diagnósticos quedan en `%AppData%\WizDeck\wizdeck.log` y `arranque.log`, sin datos personales.
