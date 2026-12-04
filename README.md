# Gallium

Mapa de literatura a partir de palabras clave. Busca en PubMed y une los artículos que comparten términos (MeSH y palabras clave del autor).

https://dotstefano.github.io/Gallium/

## Uso
- Busca por palabras clave, o pega un DOI o PMID para usarlo como semilla (PubMed "similar articles").
- Opcional: marca "Incluir preprints" para sumar hasta 25 preprints recientes de Europe PMC (borde punteado).
- Arrastra al lienzo un PDF (se lee su DOI en tu navegador) o un archivo RIS.
- Haz clic en un enlace para ver qué une a los dos artículos: términos compartidos y citas en común (hasta 20 referencias y 20 artículos citantes; en el mapa por temas se consultan en iCite).
- Abre la lista para leer abstracts y exportar la selección en RIS.
- Ajusta colores, esferas y disposición en "Ajustes del gráfico".
- Guarda el mapa (artículos, estilo, nombres y posiciones) en un archivo y reábrelo después.
- Exporta la red en PNG, PDF o PPTX, o los datos en CSV.

- **Filtros**: un deslizador ajusta el alcance (título → título o resumen → todo PubMed → cualquiera de las palabras) y muestra cuántos artículos hay. En Incluir y Excluir, separadas por comas, van palabras o artículos (DOI o PMID). La ficha de cada artículo permite excluirlo del mapa.
- **Títulos de grupo**: en sus opciones → "Formato del título": alineación (incluida la curva sobre el anillo), tamaño, posición alrededor del borde, color, negrita, cursiva, subrayado, fuente y super o subíndices (se selecciona el texto en Nombre).
- **Exportar**: junto a cada resolución del PNG aparecen su peso y sus píxeles. Las opciones de cada grupo descargan un CSV con sus artículos.

- **Centrar en el artículo principal**: Ajustes → Disposición (cuando hay artículo semilla).
- **Cuadrícula, guías y regla**: Ajustes → «Cuadrícula, guías y regla». Son ayudas de pantalla y no se exportan.
- **Vista previa**: Exportar → «Vista previa, márgenes y leyenda». Muestra el PNG, el PDF o la diapositiva antes de descargar, con tamaño de página y posición de la leyenda (se puede arrastrar); permite márgenes iguales o por lado y dar forma, borde, relleno y degradado al cuadro de la leyenda.
- **Cortar enlaces**: al pasar sobre un enlace aparece «Excluir términos» (o «Cortar enlace» en Por citas). Lo cortado se recupera en Filtros o con Deshacer.
- **Deshacer y rehacer**: flechas de la barra superior (Ctrl o ⌘ + Z, con Mayús para rehacer).

## Método
Modo "Por citas": parte de un artículo y mide la similitud como el promedio de acoplamiento bibliográfico y co-citación (coseno), con datos de iCite (NIH). Muestra los 39 más similares entre una muestra de referencias, citantes y co-citados. Opcionalmente, para cualquier DOI, usa [Crossref](https://www.crossref.org/) y [OpenCitations](https://opencitations.net/) (sin clave); la co-citación se estima con una muestra de citantes.

Modo "Por temas":
Dos artículos se enlazan si comparten al menos N términos (MeSH y palabras clave), ponderados por su rareza; se ignoran los presentes en más del 60 % de los resultados y algunos genéricos. Cada artículo conserva sus 4 enlaces más fuertes (se puede cambiar o mostrar todos). Los temas son grupos por modularidad y se dibujan separados, con su nombre (opcional: un anillo por tema; al tocar el área o el nombre de un grupo se elige, para uno o todos, el título, el anillo (color y punteado gradual), un fondo translúcido (color y opacidad) y el color y la forma de las esferas; cada grupo se mueve arrastrando su área o su nombre y se fija con el ancla; las flechas junto al zoom deshacen movimientos o vuelven a las posiciones iniciales; el nombre del grupo se edita ahí, y el punteado y la opacidad admiten un número para igualar grupos; el icono del artículo principal se cambia tocando su símbolo en la leyenda). Sirve para explorar: no sustituye una búsqueda sistemática.

Preprints (solo en la búsqueda por palabras): se buscan en el título y resumen. No tienen MeSH, así que se enlazan por sus palabras clave y por los términos de los resultados de PubMed que aparecen en su texto. No han pasado revisión por pares.
