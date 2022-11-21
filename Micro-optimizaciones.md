## Inspección de código estático con Lint

![image](https://user-images.githubusercontent.com/99267339/202934447-59dd51be-826e-4de2-890f-ff6dea872d31.png)

De acuerdo al resultado de la inspección estática de código con la herramient Lint de Android Studio, este arrojo un total de 22 warning para la categoría *Performance*, los cuales se agrupan en 3 items como se detalla en la siguiente tabla:

| Item                               | Warnings | Acción                                                   | 
|------------------------------------|----------|----------------------------------------------------------|
| Invalidating All RecyclerView Data | 8        | Se cambió la línea de código                             | 
| Overdraw                           | 1        | Se eliminó la linea de código                            | 
| Unused resources                   | 13       | Se eliminaron los archivos de la carpeta `/res/drawable` | 

Para depurar estos warnings se creó una rama temporal llamada `tmp_micro-optimizaciones` en las cuales se ejecutaron las siguientes acciones puntuales.

### *Unused resources* 

1. se eliminaron los archivos de la carpeta `/res/drawable` como se puede evidenciar en el historial de GitHub

![image](https://user-images.githubusercontent.com/99267339/202935835-d4d2e4ed-c74e-4a69-835b-6963f742f0bb.png)

2. Se eliminaron las variables de colores no utilizadas en el archivo `app/src/main/res/values/colors.xml`

![image](https://user-images.githubusercontent.com/99267339/202935908-5f4cd80e-6091-4b61-b7ae-330db1a2e36c.png)

3. Se eliminaron las variables definidas no utilizadas en el archivo `app/src/main/res/values/strings.xml`

![image](https://user-images.githubusercontent.com/99267339/202936137-21b4df2d-8812-4af3-a043-74693ba97584.png)


### Overdraw

Se eliminó la línea de código `android:background="#ffffff"`

![image](https://user-images.githubusercontent.com/99267339/202935123-f7d309ae-83cb-4a8e-9454-188ff98cd328.png)


### Invalidating All RecyclerView Data

Este warning lo presentan los siguientes archivos
* `app/src/main/java/com/example/vinilosgrupo15/view/adapter/ItemsTrackAdapter.kt`
* `app/src/main/java/com/example/vinilosgrupo15/view/adapter/ItemsPerformerAdapter.kt`
* `app/src/main/java/com/example/vinilosgrupo15/view/adapter/ItemsMusicianAdapter.kt`
* `app/src/main/java/com/example/vinilosgrupo15/view/adapter/ItemsCommentAdapter.kt`
* `app/src/main/java/com/example/vinilosgrupo15/view/adapter/ItemsCollectorAdapter.kt`
* `app/src/main/java/com/example/vinilosgrupo15/view/adapter/ItemsBandAdapter.kt`
* `app/src/main/java/com/example/vinilosgrupo15/view/adapter/ItemsAlbumAdapter.kt`
* `app/src/main/java/com/example/vinilosgrupo15/view/adapter/ItemPerformerPrizesAdapter.kt`

Para todos se cambió la linea de código `notifyDataSetChanged()` por `notifyItemChanged(1)`, la cual es la manera más recomendada de acuerdo a la documentación oficial. Como es exactamente el mismo cambio, solo se muestra la evidencia en uno de los archivos pero el cambió se realizó para todos.

![image](https://user-images.githubusercontent.com/99267339/202935218-ebbbc509-0f0a-4752-ab44-92b0bc6c68db.png)

### Otras optimizaciones
Otra parte importante es eliminar todas las instrucciones de código que no están siendo utilizadas y que se inyectaron en algún momento. Estos items no los detecta la herramienta Lint, sin embargo, también se realizaron ajustes en este sentido. Para ello se eliminaron del código las importaciones en los archivos Kotlin `*.kt` como se evidencia en la siguiente imágen

![image](https://user-images.githubusercontent.com/99267339/202938613-c71c8022-eacd-4798-a8bc-7fe850bdaf1d.png)


## Resultado
Luego de haber realizado los cambios, se volvió a realizar la inspección con Lint, en la que ya no se evidencias los _warnings_ para la categoria _performance_

![image](https://user-images.githubusercontent.com/99267339/202936682-b42c4a67-51a5-45cf-927f-d8a7fa1d3b54.png)
