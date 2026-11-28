# Datos de ejemplo · Recetario Geoespacial con IA

Capas de ejemplo de la Provincia de Santiago (Chile) que usan las recetas del *Recetario Geoespacial con IA* (ConMapas). Los notebooks del recetario las descargan desde aquí cuando se ejecutan en Google Colab.

| Archivo | Contenido | Geometría |
|---|---|---|
| `comunas.gpkg` | Las 32 comunas de la provincia | Polígonos |
| `colegios.gpkg` / `colegios.csv` | Establecimientos educacionales | Puntos / tabla con longitud y latitud |
| `estaciones_metro.gpkg` | Estaciones del Metro de Santiago | Puntos |
| `centros_salud.gpkg` | Hospitales y clínicas | Puntos |
| `parques.gpkg` | Parques y plazas de más de 2.000 m² | Polígonos |
| `ciclovias.gpkg` | Tramos de ciclovía | Líneas |
| `recorrido_gps.csv` | Puntos ordenados de un recorrido | Tabla |
| `comunas_con_errores.gpkg` | Capa con defectos a propósito, para practicar limpieza | Polígonos |

Todas las capas están en EPSG:4326.

## Origen y licencia

Datos © colaboradores de [OpenStreetMap](https://www.openstreetmap.org/copyright), disponibles bajo la [Open Database License (ODbL) 1.0](https://opendatacommons.org/licenses/odbl/1-0/). Si usas o redistribuyes estos datos, debes mantener esta atribución y compartir las bases de datos derivadas bajo la misma licencia.

Son datos colaborativos, útiles para aprender. No son cifras oficiales.

Este repositorio contiene solo los datos. El libro, las recetas y los prompts no se distribuyen aquí.
