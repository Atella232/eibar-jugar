# [Eibar · Kalez Kale](https://atella232.github.io/eibar-jugar/)

Pulsa **V**, toca el **ojo** o usa la **cruceta abajo** para alternar entre primera y tercera persona a pie y al volante. Mantén **C** o **R3** para mirar atrás en el coche.

Mueve el ratón para mirar sin hacer clic. En Untzaga, pulsa **F** para subir o bajar. Usa **WASD** para caminar o conducir, **R** para recolocar el coche y **Esc** para ver los controles. En móvil usa la palanca y los botones.

Pulsa **J** para abrir las actividades: taxi, reparto a pie, más de setenta contrarrelojes (de un esprint de 400 m a la subida a Arrate, y también con tu propio recorrido), carreras contra rivales por siete barrios, garaje e historial. En cada contrarreloj corre a tu lado el fantasma de tu mejor vuelta. En Carreras → Online creas una carrera y pasas su código a tus amigos, hasta ocho: los navegadores se encuentran por buzones públicos con notas cifradas y se conectan entre sí, así que los demás jugadores podrían ver tu dirección de internet. Las medallas dan estrellas, que abren coches, piezas y estilos: pintura, vinilos, llantas, alerones y neones. Con una botella de nitro montada, mantén **Mayús** (o **B** en el mando). Dentro de Taxi está **Mad Taxi** y dentro de Reparto, **Crazy Repartos**: un reloj que baja y solo sube con cada viaje o entrega. **M** abre el mapa con el GPS. En la pausa hay tres partidas que puedes elegir, guardar y borrar.

## Coches

Los diez coches se han dibujado para este juego a partir de sus medidas. Los nombres y los emblemas pertenecen a sus fabricantes. Es un proyecto personal sin ánimo de lucro y no tiene relación con ninguna de las marcas.

## Cartografía y fotografía aérea

### OpenStreetMap

**© Colaboradores de OpenStreetMap** · [Derechos de autor y atribución](https://www.openstreetmap.org/copyright) · [Open Database License 1.0](https://opendatacommons.org/licenses/odbl/1-0/).

Se han proyectado y recortado la [relación municipal de Eibar](https://www.openstreetmap.org/relation/342896), [Untzaga plaza](https://www.openstreetmap.org/way/4359116), los ejes, huellas, cursos de agua, ferrocarril, topónimos, árboles y equipamientos. Se consultó [Overpass](https://ovp.dresel.systems/). El [extracto del País Vasco de Geofabrik](https://download.geofabrik.de/europe/spain/pais-vasco.html) sirve como alternativa y se verificó en una copia separada. Ambos proceden de OpenStreetMap. Los nombres locales y variantes se conservan según las etiquetas del extracto.

### Coches

Las carrocerías, las llantas y los emblemas de los diez coches son geometría dibujada para el juego a partir de las medidas de cada modelo. Los nombres y los emblemas pertenecen a sus fabricantes. Es un proyecto personal sin ánimo de lucro y no tiene relación con ninguna de las marcas.

### Comercios y hostelería

Los nombres y las ubicaciones proceden de los nodos de OpenStreetMap y de la [guía Erosi Eibarren](https://erosieibarren.eus/es/direktorioa/). En `src/world/comercios.ts`, cada referencia indica el nodo OSM (`node/`) o la ficha del directorio (`erosi/`). La asignación a un escaparate es aproximada cuando varios negocios comparten dirección. Los locales pueden cambiar de nombre o de actividad.

Se consultaron fotografías del directorio, entre ellas las de [Guridi Rugby](https://erosieibarren.eus/es/listing/guridi-rugby-bar/), [Akara](https://erosieibarren.eus/es/establecimiento/akara-taberna/), [Katu Kale](https://erosieibarren.eus/es/establecimiento/katu-kale-bar/), [Andia](https://erosieibarren.eus/es/establecimiento/andia-harategia/) y [Ongi Etorri](https://erosieibarren.eus/es/establecimiento/ongi-etorri/). Los carteles se dibujan con geometría y letras del juego. Las fotografías del directorio no se distribuyen en la partida.

### geoEuskadi

**Eusko Jaurlaritza / Gobierno Vasco. geoEuskadi** · [Reconocimiento 3.0](https://creativecommons.org/licenses/by/3.0/) según las [condiciones de cartografía básica y ortofotos](https://www.euskadi.eus/informacion/productos-de-cartografia-basica-y-ortofotos/web01-a3lurme0/es/).

- [Malla cartográfica oficial](https://www.geo.euskadi.eus/cartografia/DatosDescarga/Cartografia_Basica/Mallas_Cartograficas/Hojas_Cartografia.zip) para elegir las hojas intersectadas.
- [Modelo digital del terreno de 2017](https://www.geo.euskadi.eus/geonetwork/srv/spa/metadata.show?uuid=md_IDEEu_MDT_LIDAR_2017_es) de 1 m. Se ha recortado, remuestreado y modificado localmente para apoyar calles, campos y agua.
- [Modelos digitales de elevaciones](https://www.geo.euskadi.eus/modelo-digital-elevaciones-1-metro-del-pais-vasco/webgeo00-dataset/es/) y [diferencia MDS − MDT de 2012](https://www.geo.euskadi.eus/lidar/DatosDescarga/MDE/HISTORICOS/MDE_LIDAR_2012_ETRS89/Resta_MDS_MDT/). Se han estimado alturas de algunas cubiertas y perfiles de viaductos a partir de las muestras del vuelo histórico.
- [Ortofoto de 2025 y composición infrarroja](https://www.geo.euskadi.eus/webgeo00-content/es/contenidos/noticia/orto_2025/es_def/index.shtml), recortes UTM obtenidos a 2 m por píxel del [WMS de ortofotos](https://www.geo.euskadi.eus/WMS_ORTOARGAZKIAK?SERVICE=WMS&VERSION=1.3.0&REQUEST=GetCapabilities). Se estiman áreas de vegetación y tonos de tejados. La imagen RGB se reduce y ajusta en color para las laderas lejanas en `public/world/valley.jpg`.

### b5m · Edificios de Gipuzkoa

**© Gipuzkoa Provincial Council · Gipuzkoako Foru Aldundia · Diputación Foral de Gipuzkoa** · [b5m](https://b5m.gipuzkoa.eus/) · [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).

Se consultaron el [conjunto INSPIRE de edificios](https://b5m.gipuzkoa.eus/web5000/es/conjuntos-datos/edificios-inspire), su [catálogo ATOM](https://b5m.gipuzkoa.eus/inspire/download/buildings.xml) y los [metadatos específicos de licencia](https://b5m.gipuzkoa.eus/metadata_inspire/ES.GFA.BU.MD.xml). Estos últimos recogen CC BY-SA 4.0 y advierten que esta información no tiene categoría de cartografía oficial a efectos de certificación.

Los números de los portales salen de las [direcciones postales oficiales](https://b5m.gipuzkoa.eus/inspire/download/addresses.xml) de la misma fuente (1.533 en la caja, consultadas el 16 de diciembre de 2026): a cada puerta le corresponde la dirección en cuyo contorno cae. Donde no hay dirección oficial se usa el número que OpenStreetMap da al edificio.

Se han reordenado ejes, recortado polígonos, cruzado huellas con OSM y generado volúmenes a partir de alturas y plantas. El material adaptado de este conjunto conserva su atribución y la licencia CC BY-SA 4.0. Los campos `osm`, `official` y `origin` permiten identificar la procedencia de cada volumen.


## Fachadas leídas edificio a edificio

Las plantas, los huecos, los balcones, los materiales y los colores de más de 700 edificios se leyeron a ojo y se describieron a mano en `scripts/build-world/fichas/`. Cada ficha indica su fuente y su grado de seguridad. Ninguna fotografía ni textura recortada de ellas forma parte del juego, y los rótulos de los comercios son inventados.

- Fotogramas de calle de colaboradores de [KartaView](https://kartaview.org/), de 2014 a 2024, con licencia CC BY-SA 4.0.
- Fotografías de colaboradores de [Panoramax](https://panoramax.openstreetmap.es/), de 2020 a 2026, con licencia CC BY-SA 4.0.
- Fotografías de [Wikimedia Commons](https://commons.wikimedia.org/wiki/Category:Eibar), cada una con su autor y su licencia.
- En muchas calles casi no había fotografías abiertas: Toribio Etxebarria, Egogain, Otaola, Urki, Polonia Etxeberria, Juan Antonio Mogel, parte de Untzaga, Jardiñeta, Muzategi, Pagaegi, Julian Etxeberria, Romualdo Galdos, Santaiñes, San Kristobal, Zezenbide, Fray Martin Mallea, Ubitxa y otras. Esas fachadas se interpretaron mirando Google Street View en el navegador en diciembre de 2026, sin guardar imágenes en el proyecto. Sus fichas llevan la fuente `mirada 2026-12-16`.
- La forma de once calles del centro (carriles, aparcamiento, pasos, contenedores, árboles) se midió en la ortofoto de 2025 de geoEuskadi a 25 cm por píxel y se comparó con las fotografías de KartaView.

Los datos derivados de OpenStreetMap se ofrecen bajo ODbL 1.0. Las adaptaciones de b5m se ofrecen bajo CC BY-SA 4.0. Los recursos de la partida se pueden descargar en [world](world/). Los archivos con extensión .gzip se descomprimen con gzip -dc. Los sectores son GLB con Meshopt y los datos de calles y colisiones usan JSON.
