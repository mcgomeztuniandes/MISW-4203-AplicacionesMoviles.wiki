## Inspección de código estático con Lint

![image](https://user-images.githubusercontent.com/99267339/204110286-80bbe6a3-2d9c-4587-a7ee-07cc5175a50c.png)

De acuerdo al resultado de la inspección estática de código con la herramient Lint de Android Studio, este arrojo un total de 14 warning para la categoría *Performance*, los cuales se agrupan en un único item como se detalla en la siguiente tabla:

| Item                               | Warnings | Acción                                                   | 
|------------------------------------|----------|----------------------------------------------------------|
| Unused resources                   | 14       | Se eliminaron los archivos de la carpeta | 

Para depurar estos warnings se creó una rama temporal llamada `tmp_micro-optimizaciones_sprint3` en las cuales se ejecutaron las siguientes acciones puntuales.

### *Unused resources* 

1. se eliminaron los archivos de las carpetas `/src/debug/res/mipmap-anydpi-v26/`, `app/src/debug/res/drawable/`, `app/src/debug/res/drawable24/`, `/src/debug/res/mipmap-hdpi/`, `/src/debug/res/mipmap-mdpi/`, `/src/debug/res/mipmap-xdpi/`, `/src/debug/res/mipmap-xxdpi/` y `/src/debug/res/mipmap-xxxdpi/` como se puede evidenciar en el historial de GitHub

![image](https://user-images.githubusercontent.com/99267339/204110357-d79c3629-9063-4fbf-8ed9-1cb6b76f109b.png)

### Otras optimizaciones
Otra parte importante es eliminar todas las instrucciones de código que no están siendo utilizadas y que se inyectaron en algún momento. Estos items no los detecta la herramienta Lint, sin embargo, también se realizaron ajustes en este sentido. Para ello se eliminaron del código las importaciones en los archivos Kotlin `*.kt` como se evidencia en la siguiente imágen

![image](https://user-images.githubusercontent.com/99267339/204110457-410deb50-142d-47a6-9c1e-34ed24d03103.png)
![image](https://user-images.githubusercontent.com/99267339/204110480-d2da2ae3-f3db-4743-869f-af8308f24232.png)

## Resultado
Luego de haber realizado los cambios, se volvió a realizar la inspección con Lint, en la que ya no se evidencias los _warnings_ para la categoria _performance_

![image](https://user-images.githubusercontent.com/99267339/204110491-3853eb36-8670-40bd-abac-2705b2f56e4d.png)

