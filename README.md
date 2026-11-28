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

Todas las capas vectoriales están en EPSG:4326.

### Rasters (Tomo 2)

| Archivo | Contenido | CRS |
|---|---|---|
| `dem_santiago.tif` | Modelo de elevación Copernicus GLO-30, Provincia de Santiago (metros) | EPSG:4326 |
| `sentinel2_santiago_verano.tif` | Sentinel-2 L2A, centro de Santiago, 2026-02-06, 20 m, 7 bandas | EPSG:32719 |
| `sentinel2_santiago_invierno.tif` | La misma zona, 2025-07-06 | EPSG:32719 |
| `sentinel2_vina_antes.tif` | Viña del Mar y Quilpué, 2024-01-18 | EPSG:32719 |
| `sentinel2_vina_despues.tif` | La misma zona, 2024-02-12, después del incendio de febrero de 2024 | EPSG:32719 |

En las imágenes Sentinel-2, la reflectancia es `valor × 0,0001` (bandas 1 a 6); la banda 7 es la clasificación de la escena (SCL). El catálogo de origen declara un desplazamiento de −0,1, pero estos valores ya vienen corregidos (comprobado con la vegetación y el agua).

## Origen y licencia

Datos © colaboradores de [OpenStreetMap](https://www.openstreetmap.org/copyright), disponibles bajo la [Open Database License (ODbL) 1.0](https://opendatacommons.org/licenses/odbl/1-0/). Si usas o redistribuyes estos datos, debes mantener esta atribución y compartir las bases de datos derivadas bajo la misma licencia.

Son datos colaborativos, útiles para aprender. No son cifras oficiales.

**Elevación:** produced using Copernicus WorldDEM-30 © DLR e.V. 2010-2014 and © Airbus Defence and Space GmbH 2014-2018 provided under COPERNICUS by the European Union and ESA; all rights reserved. Licencia Copernicus DEM GLO-30 (Full, Free & Open): permite reproducir, distribuir y modificar citando esta fuente.

**Imágenes:** Contains modified Copernicus Sentinel data 2024, 2025, 2026. Aviso legal de los datos Copernicus Sentinel: acceso libre, completo y abierto; se permite reproducir, distribuir y modificar citando la fuente.

Este repositorio contiene solo los datos. El libro, las recetas y los prompts no se distribuyen aquí.
