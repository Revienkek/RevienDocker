# Referencia del proyecto

La aplicación de escritorio está en `src/`, la interfaz en `web/`, las herramientas de compilación en `tools/` y las pruebas de regresión en `tests/`. La carpeta de pruebas se conserva para el mantenimiento del producto.

## Ejecutar desde el código en Windows

Desde la raíz del repositorio, con Python instalado, ejecuta:

```powershell
python -m pip install -r requirements.txt
python src/studio_app.py
```

En esta modalidad la configuración se guarda en `studio.json` en la raíz del proyecto.

## Compilar

```powershell
python -m pip install -r requirements.txt -r requirements-dev.txt
powershell -ExecutionPolicy Bypass -File tools\build_exe.ps1
```

El ejecutable se genera en `dist\RevienDocker.exe`.

## Distribución

El código propio lleva el aviso de copyright de Revienkek y la licencia MIT. Al distribuir copias, acompáñalas del [texto de la licencia](../LICENSE). Para los iconos de interfaz se incluyen los [avisos de Lucide y Feather](licencias/LUCIDE.txt).

El ejecutable incorpora Python y bibliotecas de terceros. Antes de redistribuir un binario, identifica las versiones y los componentes que contiene, también las bibliotecas nativas, y acompaña la descarga de los avisos y demás materiales que exijan sus licencias. La procedencia y los permisos de los recursos gráficos de marca se revisan por separado.

## Documentación de mantenimiento

- [Historial de versiones](../CHANGELOG.md)
- [Diseño de producto](../PRODUCT.md)
- [Volumen y rueda en la rama de desarrollo](VOLUMEN_Y_RUEDA.md)
- [Indicador luminoso de modos](INDICADOR_LUZ_MODOS.md)
