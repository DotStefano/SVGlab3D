# SVGlab3D

Visor 3D interactivo y gratuito de una **célula animal en corte**, en una sola página (HTML + Three.js).
Inspirado en proyectos de anatomía 3D abiertos, pero centrado en biología celular.

- 12 estructuras: membrana plasmática, núcleo, retículo rugoso y liso, aparato de Golgi, mitocondrias, lisosomas, vesículas, ribosomas, centrosoma, microtúbulos y microfilamentos.
- Capas con casillas de visibilidad, búsqueda, etiquetas al pasar el ratón y tarjetas explicativas en español.
- Corte de la célula con posición ajustable, aislamiento de una estructura y vuelo de cámara.
- Navegación tipo Blender: gizmo de ejes clicable (Frente, Atrás, Derecha, Izquierda, Superior, Inferior), orbitar, desplazar y zoom, perspectiva/ortográfica (tecla 5), atajos de teclado y cuadrícula con ejes.
- **Editor de vídeo** integrado (botón «Editor de vídeo» de la cabecera) para crear GIF y vídeo con los modelos; ver más abajo.
- Geometría **procedural original** (sin archivos de modelos), esquemática y **no a escala**. Uso educativo, no diagnóstico.

## Uso

Abre `index.html` desde un servidor estático (por ejemplo GitHub Pages o `python3 -m http.server`).
Three.js se carga desde jsDelivr.

## Editor de vídeo

Línea temporal con canales independientes de **cámara 3D, imagen, texto y audio** (puedes añadir varios de cada tipo con «+ Canal»).

- **Cámara 3D:** mueve la vista en el monitor y pulsa «Clave de cámara» (K). Entre claves la cámara se interpola con suavizado. Cada clave guarda también el corte, la estructura resaltada y las capas visibles.
- **Llamadas a estructuras:** «+ Llamada» añade una etiqueta con línea y punto hacia una estructura (elige cuál en el inspector; por defecto, la seleccionada). La etiqueta sigue a la estructura mientras la cámara se mueve; ajusta su posición, tamaño y color en el inspector.
- **Lupa de ampliación:** «+ Lupa» añade un círculo que amplía una estructura (de 1,5× a 10×), unido con líneas de puntos al punto de origen. La ampliación se vuelve a renderizar, así que conserva la nitidez. El zoom tiene tres modos: **la cámara se acerca a la estructura** (por defecto, y la lupa se desvanece), **viajar hacia la lupa hasta llenar la pantalla** (la lupa se queda en su sitio y la cámara avanza hacia ella, con toda la imagen ampliándose a la vez, hasta que su contenido ocupa todo el encuadre), o **solo la lupa**. Opcionalmente vuelve a la vista anterior al terminar el clip. Se ajustan aumento, posición, radio, color y distancia final en el inspector.
- **Zoom global:** deslizador bajo el gizmo (y «Zoom 3D» en la barra del editor); doble clic lo devuelve a 1×.
- **Estilo académico / Divulgación:** el selector «Estilo» cambia el aspecto. *Académico*: lupa rectangular de contorno fino, conectores sólidos, marcador de origen, rótulo «×N» y letra de panel (A, B…), llamadas numeradas con leyenda. *Divulgación*: lupa circular con conectores punteados y llamadas con texto. «Fondo» alterna oscuro/claro.
- **Suavidad de transiciones:** control en la barra del editor (por defecto 70 %). Alarga y suaviza con curvas progresivas los fundidos de texto, imagen, llamadas y lupa, y la entrada y salida del zoom.
- **Galería (carrusel):** pestaña «Galería» con un carrusel horizontal (flechas, rueda o desplazamiento) con una tarjeta por estructura y otra de la célula completa, con miniaturas 3D reales y filtro por grupo. Al pulsar una tarjeta se abre la escena enfocada en esa estructura; «+ Añadir al vídeo» la inserta en el editor.
- **Bandeja de modelos en el editor:** la casilla «Galería» de la barra muestra el mismo carrusel sobre la línea temporal. Arrastra una tarjeta al lienzo del vídeo y se añade como imagen PNG con fondo transparente en la posición donde la sueltas, en el cabezal y durante 3 s.
- **Orientación:** minimapa de la célula con un marco del encuadre actual y ruta «Célula animal › Grupo › Estructura» cuando hay zoom; aviso fijo «Modelo esquemático, no a escala» (se puede desactivar).
- **Movimiento de cámara:** trayectoria suave (spline) entre claves, aceleración y frenado suaves en la lupa, y el resto de estructuras se atenúa para resaltar la enfocada (opción por lupa).
- **Edición directa y movimiento libre:** en el monitor se arrastra cualquier elemento (texto, imagen, forma, llamada, lupa y su origen), con un tirador en la esquina para escalar. Teclas: Mayús + flechas mueve el 2 %, Alt + flechas el 0,25 %. Botones rápidos de aumento 2×, 4×, 8×.
- **Guías de alineación:** al arrastrar se imantan a los centros, tercios, márgenes del 5 % y bordes/centros de otros elementos, y se dibujan en magenta (solo en el monitor, nunca en la exportación). Casilla «Guías» para activarlas; mantén Alt para no imantar; Mayús restringe a un eje.
- **Capas:** pestaña «Capas» en el inspector con todos los elementos ordenados por profundidad, ocultar, bloquear, subir y bajar. Nuevo botón «+ Forma» (rectángulo, elipse, línea, flecha) para anotaciones.
- **Selección de estructuras:** casilla «Todas las estructuras» y una casilla por grupo para mostrar u ocultar de una vez (estado mixto incluido).
- **Grupos:** en «Capas» elige varias con Ctrl o Mayús + clic (o Mayús + clic en el monitor) y pulsa «Agrupar»: se mueven juntas y se marcan con contorno naranja. «Desagrupar» las separa.
- **Cuadrantes:** el selector «Cuadrantes» divide el lienzo en 2×2, 2 columnas o 2 filas (Q1, Q2…). En el inspector, «Confinar a» fija un elemento a una zona: al arrastrarlo o empujarlo con el teclado no sale de ella.
- **Rutas de movimiento:** en imágenes, textos y formas, «Mover a lo largo de una ruta» hace que el elemento viaje hasta un destino (punto amarillo arrastrable en el monitor), con inicio y llegada ajustables y una flecha discontinua que indica el recorrido, visible en el vídeo o solo en el editor.
- **Clips** (imagen, texto, audio): arrastra para mover, tira de los bordes para recortar, S para dividir en el cabezal, Supr para eliminar. Imágenes y audio se pueden soltar sobre la línea temporal.
- **Ajustes:** duración (hasta 300 s), fps (10-30) y tamaño (de 480×480 a 1280×720, también vertical).
- **Exportar:** GIF animado (sin audio) o vídeo WebM con audio (MP4 si el navegador lo admite). El GIF se codifica fotograma a fotograma con [gifenc](https://github.com/mattdesl/gifenc) (MIT, desde jsDelivr); el vídeo se graba en tiempo real con `MediaRecorder`, por lo que necesita un equipo con aceleración gráfica para ir fluido.
- **Atajos:** Espacio reproducir/pausar, K clave de cámara, S dividir, ←/→ fotograma.
- Al descargar, la página usa la capacidad de descargas de Claude cuando está disponible y, si no (GitHub Pages), un enlace de descarga normal.

## Añadir una estructura

1. Añade una entrada a `CATALOG` (id, nombre, grupo, color, resumen, funciones, datos, punto de enfoque).
2. Añade una función con el mismo `id` en `BUILD` que construya su geometría en `st.group`.
   Usa `M(color, {opacity})` para los materiales: así participan en el corte y en el resaltado.

## Modelos externos opcionales

En `MODEL_OVERRIDES` puedes asignar un `.glb` a una estructura, p. ej. `{ nucleo: 'modelos/nucleo.glb' }`.
El modelo sustituye a la geometría procedural, se centra y escala al foco de la estructura.
Funciona al servir la página por http(s). **Cada modelo conserva su propia licencia**: si es CC BY, añade la atribución
a `ATTRIBUTION.md`.

## Licencias

- Código: MIT (ver `LICENSE`).
- Geometría procedural incluida: MIT, igual que el código.
- Modelos externos: según su licencia (ver `ATTRIBUTION.md`).

## Aviso

Modelo esquemático para ilustrar conceptos. Proporciones, colores y posiciones son simplificaciones.


## Edición de modelos

Selecciona una estructura y abre **Editar modelo** en su tarjeta.

- **Transformar**: gizmo 3D (Mover / Rotar / Escalar, atajos G, R, S) o campos numéricos. Las anclas de lupas y llamadas siguen a la estructura.
- **Apariencia**: color (mantiene los matices del original), opacidad y brillo; restablecer.
- **Parámetros**: número de ribosomas, mitocondrias, lisosomas, vesículas, microtúbulos y microfilamentos; cisternas del RER y del Golgi; túbulos del REL; fibras y poros del núcleo; densidad de la membrana. Botón *Aleatorizar*.
- **Importar** (botón o arrastrar al visor): PDB, mmCIF, SDF/MOL (V2000), XYZ, GLB/GLTF y OBJ. Moléculas en esferas vdW, bolas y varillas o esqueleto Cα; color por elemento, cadena o arcoíris. Los archivos se leen en local; no se sube nada.
- **Exportar GLB**: la estructura seleccionada o la célula visible (las instancias repetidas se simplifican si el archivo sería enorme).
- **Guardar / Abrir proyecto** (`.svglab3d.json`): ediciones, parámetros, modelos importados, editor de vídeo (pistas, imágenes) y cámara. El audio no se incluye.

## Editor de vídeo: panel izquierdo

En el editor, el panel izquierdo pasa a ser un panel de trabajo: modelos con vista previa (un clic los añade al lienzo, a la derecha de la célula, y el cabezal salta para que se vean al instante; también se pueden arrastrar), botones rápidos de texto, forma, llamada y lupa, y la lista de capas con miniatura, ordenada de delante (arriba) a atrás. En la vista de escena, la lista de estructuras muestra una miniatura de cada una.

## Escenas animadas

En el editor de vídeo, la sección **Escena 3D** del panel izquierdo permite montar simulaciones con varios elementos:

- **Copias**: *Duplicar* o *Dispersar N copias* de cualquier estructura o molécula importada (por la tarjeta de la estructura o por este panel). Cada copia se mueve, gira, escala y cambia de opacidad por separado.
- **Movimiento por claves**: elige un objeto, muévelo con el gizmo y se guarda una clave en la posición del cabezal (se puede desactivar). Entre claves el objeto viaja con curva suave, lineal o salto. Se ve la trayectoria 3D punteada (no aparece en el vídeo exportado). Cada objeto animado tiene su canal morado en la línea de tiempo.
- **Cámara y cortes de escena**: *Clave de cámara* para planos con transición suave y *Corte de escena* para saltar sin transición a otro plano.
- **Mezcla**: las moléculas y modelos importados se animan igual que los orgánulos.
- Las copias y las animaciones se guardan en el archivo de proyecto.

## Biblioteca 3D

Nueve modelos procedurales independientes (grupo «Biblioteca 3D», ocultos por defecto; se activan con su casilla en la lista): gradilla con tubos de ensayo, ADN (doble hélice), nucleosoma, cromosoma metafásico, ATP sintasa, anticuerpo IgG, virus envuelto, bacteria y eritrocitos. Están colocados en una fila bajo la célula, se pueden mover, teñir, copiar, animar y exportar como cualquier otra estructura, y «Mostrar todo» no los activa.

## Rejilla 3D

En el panel de Escena y en la barra del editor de vídeo hay un selector «Rejilla 3D»: **Cubo 3D** (paredes y suelo cuadriculados con aristas), **Tres planos** (XY, XZ e YZ por el origen) o **Puntos 3D** (retícula de puntos), con paso de 2, 4 o 6 unidades. Es una ayuda de diseño: no aparece en miniaturas, exportaciones ni grabaciones.

## Interfaz estilo PyMOL

- **Botones por fila** (al pasar el ratón por la lista): ⌖ centrar, ◎ solo esta estructura (otro clic restaura) y selector de color (doble clic: color original).
- **Línea de comandos** bajo el visor: `mostrar`, `ocultar`, `solo`, `centrar`, `color`, `opacidad`, `zoom`, `rejilla`, `ratón`, `vista` y `ayuda`. La selección admite nombre, parte del nombre, grupo o `todo`. Flecha arriba/abajo recorre el historial.
- **Ratón**: selector «Estilo Blender / Estilo PyMOL» (en PyMOL: izquierdo gira, central desplaza, derecho hace zoom). Se recuerda entre sesiones.

## Ruta de movimiento

En el editor, elige un objeto de «Escena 3D» y baja a **Ruta de movimiento**: «● Trazar» (mover no crea claves), «＋ Punto aquí» por cada parada, y por punto: coordenadas, **⏸ parada** (segundos) y **vel ×** (multiplicador de velocidad al llegar). Globales: velocidad (u/s), inicio, repetir, **dirección** (ida, vuelta, ida y vuelta), movimiento suave/lineal y «orientar hacia donde avanza». «▶ Generar movimiento» crea las claves del track (las paradas frenan del todo y el objeto gira durante la parada). La ruta se guarda en el proyecto.

## Zoom y rejilla

El zoom llega a 1/16× (alejar hasta ~500 unidades), el suelo mide 600 unidades y la rejilla 3D tiene tamaño 24/60/150/400 y paso hasta 20.

## Barra del editor simplificada

Visible: reproducir, clave de cámara, texto/imagen/audio, dividir, eliminar y exportar. «＋ Más» (lupa, forma, llamada, canales) y «⚙ Ajustes» (vídeo, vista y diseño) están plegados; se recuerda si los dejas abiertos.

## Interfaz por tareas

El editor pregunta **«¿Qué quieres hacer?»** y solo muestra las herramientas de la tarea: *Componer* (modelos y texto), *Cámara y zoom*, *Mover objetos 3D* o *Todas las herramientas*. Cada tarea muestra 3 pasos. En Escena, las opciones poco usadas (rejilla, ratón, atajos…) quedan en «Opciones avanzadas»; la línea de comandos se abre con la tecla `/`.

## UX compacta
Los modos de trabajo del editor son una fila de 5 botones (Escenas, Lienzo, Cámara, Mover, Todo). La ayuda «¿Cómo se usa?» se pliega y recuerda si ya se leyó. En Escenas y Lienzo la línea de tiempo oculta los canales vacíos (se pueden mostrar con un clic).

## Herramienta de ruta (🛤 Ruta)
Botón en la barra del editor. Se elige el objeto y se hace clic en el monitor: por defecto los puntos quedan justo donde se hace clic (plano de la pantalla, a la profundidad del objeto); opcionalmente sobre el suelo horizontal con altura ajustable. Clic sobre un punto = parada de 1, 2 o 3 s. Velocidad, dirección (ida, vuelta, ida y vuelta), repeticiones, ritmo y orientación. El movimiento se regenera con cada cambio. Alt + arrastrar gira la vista; Esc cierra.

## Importar
Formatos: PDB, PQR, mmCIF, SDF/MOL, MOL2, XYZ, GLB/GLTF, OBJ, STL, PLY y DAE (Collada). Descarga directa desde RCSB PDB, AlphaFold DB, PubChem o un enlace. PyMOL: exportar con `save modelo.pdb` o `save modelo.dae` / `.stl` (las sesiones .pse no se pueden leer). También se pueden soltar archivos sobre la vista 3D.

## Galería de modelos
Buscador, filtros por grupo, nombres completos y tarjeta «Importar modelo…».

## Escenas como celdas
Cada escena es una acción con su **propia línea de tiempo** (cámara, modelos, rutas, texto, imagen, audio). Las pestañas sobre la línea de tiempo abren cada escena o el **🌐 Vídeo completo**, que las encadena en orden con su transición de entrada (corte, viaje de cámara, fundido a negro o a blanco, zoom de entrada) y añade pistas globales («Música» y «Títulos (todo el vídeo)»). Lo que se edita en el vídeo completo se guarda en la escena a la que pertenece. Las escenas se pueden crear (con la vista actual o enfocando una estructura, con cámara quieta, acercamiento o giro), duplicar, reordenar y eliminar. Un objeto que no se anima en una escena vuelve a su posición inicial. Exportar desde una escena exporta solo esa escena; desde el vídeo completo, todo.
