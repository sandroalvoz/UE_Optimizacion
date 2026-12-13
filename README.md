# Práctica 5: Optimización de escenas para realidad virtual

**Nota:** en `main` falta un último cambio del tamaño de las texturas. En la rama `escena-optimizada` está incluido correctamente.

## Entorno

Entorno de Fab: https://www.fab.com/listings/df0308bb-f095-4a54-8544-5a893d91bd24

## Mediciones

| Métrica | Inicial | Optimizada |
|---|---|---|
| FPS | 40,1 | 53,9 |
| Frame (ms) | 24,96 | 18,57 |
| Game thread (ms) | 24,94 | 18,56 |
| Render thread (ms) | 6,74 | 4,53 |
| RHI thread (ms) | 20,88 | 15,66 |
| GPU (ms) | 16,90 | 12,14 |
| Draw calls | 455 | 166 |
| Triángulos dibujados | 1.088.000 | 499.600 |
| Texturas del entorno a resolución completa (`ListTextures`) | 700,8 MB | 144,1 MB |

## Proceso

### Iluminación

- He desactivado Lumen. No he podido hacerlo desde el editor de Unreal Engine, por lo que he tenido que modificar directamente la configuración a través del archivo `DefaultEngine.ini`.
- Al desactivar Lumen, también perdemos el reflejo de los metales. Para mantenerlos en la escena optimizada, he usado **Sphere Reflection Capture**.
- En los elementos emisivos, como el cartel de neón, he activado **Use Emissive for Static Lighting** para que su luz se vea reflejada en el bake.
- La mayoría de las luces se han configurado como **Static**.

### Texturas

- Las texturas del entorno de Fab estaban en 4096x4096. Para la escena optimizada, se han limitado a 2048x2048 para las texturas de Base Color y Normal Map; mientras que para ORM, máscaras y texturas emisivas, se han limitado a 1024x1024. Con esto, las texturas del entorno a resolución completa pasan de 700,8 MB a 144,1 MB.
- La compresión de las distintas texturas estaba bien configurada desde un principio.

### Instancias y draw calls

- He combinado varios elementos en uno solo con **Merge Actors**. Esto lo he usado únicamente para el suelo de cemento.
- La mayoría de los objetos ya están configurados como instancias desde un principio.
- He ajustado las instancias de las vallas metálicas de la entrada, ya que había algunas mal configuradas. Para diferenciar las instancias y asegurarme de que están bien configuradas, he usado `Shift+E`, que selecciona todas las instancias de un objeto.

### LODs

- Nanite se ha desactivado en todas las mallas.
- Los LODs se han creado según la cantidad de triángulos de cada objeto.
- Los objetos con muchos triángulos, como el cartel de la entrada (27.563 triángulos) o la entrada (21.074 triángulos), tienen 4 LODs. Los umbrales de Screen Size son más elevados (0,35 / 0,18 / 0,08) ya que son objetos grandes que ocupan gran parte de la pantalla.
- Luego, hay otros objetos que no tienen tantos triángulos, como la papelera (916 triángulos), con 4 LODs. Los umbrales de Screen Size se mantienen bajos (0,25 / 0,12 / 0,05) ya que no son objetos tan grandes.
- Por último, hay varios objetos con muy pocos polígonos, como el suelo (320 triángulos), que no tienen LODs, ya que el impacto es prácticamente mínimo e incluir LODs para ellos sería contraproducente.
- Revisados con el modo **Level of Detail Coloration**.

## Capturas

Las capturas están en la carpeta [`Capturas/`](Capturas/).

### Vista general

| Inicial | Optimizada |
|---|---|
| ![Escena inicial](Capturas/inicial.png) | ![Escena optimizada](Capturas/optimizada.png) |

### stat unit

| Inicial | Optimizada |
|---|---|
| ![stat unit de la escena inicial](Capturas/inicial_stat_unit.png) | ![stat unit de la escena optimizada](Capturas/optimizada_stat_unit.png) |

### stat rhi

| Inicial | Optimizada |
|---|---|
| ![stat rhi de la escena inicial](Capturas/inicial_stat_rhi.png) | ![stat rhi de la escena optimizada](Capturas/optimizada_stat_rhi.png) |
