# Gallium

A literature map built from keywords. It searches PubMed and links papers that share terms (MeSH and author keywords).

https://dotstefano.github.io/Gallium/

## Usage
- Search by keywords, or paste a DOI or PMID to use it as the seed (PubMed "similar articles").
- Optional: tick "Include preprints" to add up to 25 recent preprints from Europe PMC (dashed border).
- Drop a PDF (its DOI is read in your browser) or a RIS file on the canvas.
- Click a link to see what joins the two papers: shared terms and shared citations (up to 20 references and 20 citing papers; in the topic map they are looked up in iCite).
- Open the list to read abstracts and export the selection as RIS.
- Adjust colors, nodes and layout in "Settings".
- Save the map (papers, style, names and positions) to a file and reopen it later.
- Export the network as PNG, PDF or PPTX, or the data as CSV.

- **Filters**: a 1–4 scope control (title → title or abstract → all of PubMed → any of the words) shows how many papers there are. Include and Exclude take words or papers (DOI or PMID), separated by commas. Each paper's card can exclude it from the map.
- **Group titles**: in the group's options → "Title format": alignment (including curved along the ring), size, position around the edge, color, bold, italic, underline, font, and superscript or subscript (select the text in Name).
- **Export**: each PNG resolution shows its file size and pixels. Each group's options download a CSV with its papers.
- **Center on the seed paper**: Settings → Layout (when there is a seed paper).
- **Grid, guides and ruler**: Settings → "Grid, guides and ruler". Screen aids only; they are not exported.
- **Legend**: by default it lives outside the network, separated by a thin dotted line, and never covers it; drag it by its title along any side, or use the 8 alignment buttons. "Free mode" (in the legend's ⋯ menu, with the alignment buttons) lets it go anywhere, including over the network. On narrow screens it goes above or below.
- **Legend box style**: click the legend's border to set background color and opacity, border style (solid, dashed, dotted or none), thickness, border color and corners. It applies on screen and in exports.
- **Legend size**: drag the legend's corners to scale it, or its sides to change width or height; "Reset size" is in its style menu.
- **Background and outer border**: Settings (or the export preview) → a nature-inspired background palette or any color, and a border around the whole figure (solid, dashed or dotted; thickness, color, opacity, corners). Both show on screen and in PNG, PDF and PPTX.
- **Figure caption and label**: in the export preview, write a caption (below the figure; left, centered, right or justified) and a label for the top left corner ("A", "Figure 1"). Both have bold, italic, superscript, subscript, font, size and color; they go into PNG, PDF and PPTX (editable text boxes there) and are saved with the map. In PDF, a text with symbols outside Latin-1 (e.g. Greek letters other than µ) is embedded as an image.
- **Preview**: Export → "Preview, margins and legend". Shows the PNG, PDF or slide before downloading, with page size and the same legend position as on screen (it can be dragged); margins (uniform or per side) and the legend box's shape, border, fill and gradient.
- **Cutting links**: click a link and a small scissors bubble appears next to it; in By topics it lists the terms you can exclude, in By citations it cuts the link. Restore them in Filters or with Undo.
- **Undo and redo**: arrows in the top bar (Ctrl or ⌘ + Z, add Shift to redo).

## Method
"By citations" mode: starts from one paper and measures similarity as the average of bibliographic coupling and co-citation (cosine), using iCite (NIH) data. It shows the 39 most similar papers among a sample of references, citing and co-cited papers. Optionally, for any DOI, it uses [Crossref](https://www.crossref.org/) and [OpenCitations](https://opencitations.net/) (no key); co-citation is then estimated from a sample of citing papers.

"By topics" mode: two papers are linked if they share at least N terms (MeSH and keywords), weighted by rarity; terms present in more than 60% of the results and some generic ones are ignored. Each paper keeps its 4 strongest links (you can change this or show all). Topics are modularity-based groups, drawn apart with their names. Optionally there is a ring per topic; clicking a group's area or name selects it, so that for one group or all of them you can set the title, the ring (color and gradual dashing), a translucent background (color and opacity), and node color and shape. Each group moves by dragging its area or name and is pinned with the anchor; the arrow next to the zoom returns to the initial positions. Group names are edited there, and dashing and opacity accept a number so groups can match. The main paper's icon changes by clicking its symbol in the legend. It is meant for exploring and does not replace a systematic search.

Preprints (keyword search only): searched in title and abstract. They have no MeSH, so they are linked by their keywords and by terms from the PubMed results that appear in their text. They are not peer reviewed.
