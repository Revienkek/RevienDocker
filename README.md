# RevienDocker

RevienDocker convierte un macropad USB de **tres teclas y una rueda** en un mando para Windows 10 y 11. Puedes, por ejemplo, girar la rueda para ajustar el volumen y pulsarla para pausar la música. Cada tecla, cada sentido de giro y la pulsación de la rueda se configuran por separado.

**[Descargar RevienDocker.exe para Windows (0.1.7)](https://github.com/Revienkek/RevienDocker/releases/download/v0.1.7/RevienDocker.exe)** · [Guía de uso](docs/GUIA_USUARIO.md)

![Ventana de RevienDocker con los tres modos y los seis controles del macropad](docs/captura.png)

## Primer uso

1. Conecta el macropad de tres teclas y rueda con chip WCH CH57x por USB y abre el ejecutable.
2. Elige **Directo**, pulsa la primera tecla en el dibujo y graba una combinación que uses a menudo, por ejemplo **Ctrl+C**. Confirma con **✓ Aplicar**.
3. Selecciona un texto, pulsa la primera tecla física y pega el texto con **Ctrl+V** para comprobar la asignación.
4. Minimiza la ventana. RevienDocker sigue interpretando los controles desde la bandeja de Windows, junto al reloj. Los tres modos necesitan el programa en marcha.

Si aparece **Simulador**, puedes explorar la interfaz. Para usar el mando físico, abre los ajustes con la rueda dentada y pulsa el enchufe para volver a detectarlo.

## ¿Qué modo me conviene?

| Modo | Cuándo usarlo | Ejemplo |
| --- | --- | --- |
| **Directo** | Quieres que un control haga siempre lo mismo, en cualquier ventana. | Una tecla copia, otra pega y la rueda controla el volumen. |
| **Inteligente** | Quieres una segunda acción según la aplicación que tienes delante. Mantén Shift, Ctrl o Alt, según lo que hayas elegido, y pulsa el control. | Con el navegador delante, Shift y la rueda cambian de pestaña. Al soltar Shift, la rueda recupera su acción de Directo. |
| **Modos** | Quieres elegir tú cuándo cambia el mando entero. Puedes preparar hasta tres configuraciones. | Activa un modo de música manteniendo **Ctrl+Shift en el teclado del PC** y pulsando la **tecla 1 del macropad**. Repite el gesto para volver a Directo. |

## Estado y licencia

Revien da por terminada la fase de pruebas tras varios días de uso cotidiano con su macropad. La descarga publicada es la **0.1.7**. Puedes consultar sus [notas de versión](https://github.com/Revienkek/RevienDocker/releases/tag/v0.1.7).

El código propio se distribuye bajo la [licencia MIT](LICENSE). Los iconos de interfaz incluyen obras de [Lucide y Feather](docs/licencias/LUCIDE.txt). Para trabajar con el código, consulta la [referencia del proyecto](docs/PROYECTO.md).
