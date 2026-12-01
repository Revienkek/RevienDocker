# Guía de uso de RevienDocker

Cada configuración tiene seis acciones. Puedes asignar las tres teclas, el giro a la izquierda, el giro a la derecha y el clic de la rueda. Para empezar con el mando conectado, sigue el [primer uso](../README.md#primer-uso).

## Directo · tus controles habituales

Pulsa la pieza que quieras en el dibujo del macropad y graba una tecla, una combinación o un botón del ratón. Para grabar **Ctrl+C**, mantén Ctrl, pulsa C y suelta. Las opciones de grabación permiten elegir también acciones multimedia. **✓** confirma los cambios y **×** junto al dibujo descarta los pendientes.

Si alternas entre dos juegos de controles, confirma el primero y abre **+** junto al selector de modo. Escribe un nombre y guarda el perfil. Los tres huecos laterales sirven para cargar tus perfiles favoritos con un clic.

## Inteligente · atajos según la aplicación

1. Configura primero en Directo qué quieres que pase al pulsar el mando normalmente.
2. En **Inteligente**, elige **Shift**, **Ctrl** o **Alt** en el lateral. Esa será tu tecla de activación.
3. Abre **Atajos para apps**, añade una aplicación y elige qué hará cada control con esa ventana delante. Por ejemplo, asigna **Ctrl+Tab** a la primera tecla para avanzar una pestaña en el navegador.
4. Confirma con **✓**, vuelve al navegador, mantén tu tecla de activación en el teclado del PC y pulsa la primera tecla del macropad.

Al soltar la tecla de activación, o cuando el control carece de un atajo para esa aplicación, se usa la acción del modo que tengas activo. Si ese hueco tampoco define la acción, se usa la de Directo.

**Para OBS Studio**, activa el servidor WebSocket en el menú Herramientas de OBS. En los ajustes de la aplicación OBS dentro de RevienDocker, indica el mismo puerto y contraseña. Ya puedes elegir acciones como cambiar de escena o silenciar el micrófono. Para controlar una entrada concreta, usa el nombre que aparece en el mezclador de OBS.

## Modos · cambia todo el mando mientras trabajas

1. En **Modos**, selecciona uno de los tres huecos de la izquierda y abre **+**. Elige una plantilla, revisa sus seis acciones y pulsa **Usar en este hueco**. También puedes crear una configuración con **Nuevo modo**.
2. Ajusta la copia a tu gusto y confirma con **✓**. Para reutilizarla en otro hueco, elige **Guardar en Mis modos**. Puedes guardar hasta tres configuraciones propias.
3. Para **activar** el hueco seleccionado, pulsa **▶**. Con la ventana minimizada, mantén **Ctrl y Shift en el teclado del PC** y pulsa la tecla física **1, 2 o 3 del macropad** correspondiente al hueco.
4. Suelta Ctrl y Shift y usa el mando. El modo sigue activo aunque cambies de ventana. Repite el mismo gesto para volver a Directo. Un aviso en pantalla muestra el cambio y la tecla del macropad da un destello al cambiar desde el mando.

## La rueda

Pulsa un giro en el dibujo y abre sus opciones. Las recetas configuran ambos giros y el clic de una vez. **Pistas**, por ejemplo, asigna anterior, siguiente y reproducir/pausar. Después puedes cambiar solo el clic o invertir el sentido de los giros.

Para ajustar el volumen de una aplicación, abre las opciones de un giro y pulsa el icono de volumen. Elige Windows, Spotify u otra aplicación con audio. Configura el otro giro si quieres que ambos controlen el mismo destino.

## Si algo no responde

- **El mando aparece como simulador.** Revisa la conexión USB, abre la rueda dentada y pulsa el enchufe. Comprueba que se detecta el teclado físico antes de aplicar.
- **El mando está conectado pero no hace lo asignado.** Abre RevienDocker desde la bandeja, revisa el modo activo y pulsa **✓** si quedan cambios pendientes. **Probar** en las opciones ejecuta la acción tras tres segundos, lo que te da tiempo a seleccionar la ventana de destino.
- **Un atajo de Inteligente ejecuta la acción habitual.** Comprueba qué aplicación está en primer plano, qué tecla de activación has elegido y si ese control tiene una acción en esa aplicación.
- **Quieres salir del programa.** Haz clic derecho en el icono junto al reloj y elige **Salir**. Para seguir usando el mando mientras trabajas, usa **Minimizar**.
- **Quieres guardar una copia de tus ajustes.** Sal del programa y copia `%APPDATA%\RevienDocker\studio.json`. Para recuperarlos, restaura el archivo en esa misma ruta con RevienDocker cerrado.
