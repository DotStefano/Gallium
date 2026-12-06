# Gallium

**Literature maps from keywords.** Type a search, a DOI or a PMID and Gallium draws the papers as a network, live from PubMed. It runs entirely in the browser: no installation, account or server.

**➜ [Open Gallium](https://dotstefano.github.io/Gallium/)**

![Topic map of 100 papers on gallbladder cancer and gallstones](docs/img/topics.jpg)

## What you can do

| Tool | What it is for |
|---|---|
| [Topic map](#topic-map) | See the themes inside a search |
| [Citation map](#citation-map) | Find the papers closest to one paper |
| [Filters](#filters) | Narrow or widen the search |
| [Links and scissors](#links-and-scissors) | See why two papers are joined, and cut the link |
| [Groups and style](#groups-and-style) | Rename and restyle each topic |
| [Legend](#legend) | Place and style the topic legend |
| [Family tree](#family-tree) | Follow what a paper cites and who cites it, shaded by how related they are |
| [Author map](#author-map) | See who an author publishes with, grouped by institution |
| [Years and timeline](#years-and-timeline) | Tell old from new papers and filter by year |
| [Paper list and details](#paper-list-and-details) | Read the papers as a list, open each one and find the ones around the map |
| [Export](#export) | Get a figure as PNG, PDF or PowerPoint |

## Quick start

1. Open the [app](https://dotstefano.github.io/Gallium/).
2. Type keywords in English (`AND`, `OR` and quotes work) and press **Search**.
3. Click a paper to read about it, or a link to see what joins two papers.
4. **Export** the figure, or **Save** the map to reopen it later.

You can also drop a **PDF** or a **RIS** file on the canvas. The PDF is read in your browser: Gallium looks for its DOI, arXiv number or PMID, and otherwise searches OpenAlex for its title.

**Several papers at once:** type up to 20 DOIs or PMIDs separated by spaces or commas, or drop several PDFs. Your papers are drawn large. In **By topics** the map gathers the papers related to most of them (PubMed similar articles, or OpenAlex for papers outside PubMed); in **By citations** it ranks by average similarity with all of them, using iCite, so it needs papers that are in PubMed.

Papers that are not in PubMed work too: the map is then built with OpenAlex (related papers, similar titles, references and citing papers), or Crossref if OpenAlex does not have the paper. A scanned PDF without readable text cannot be recognised.

## Topic map

Papers that share MeSH terms and author keywords are linked, and linked papers are grouped into topics with a name each. The screenshot above is a real search for *gallbladder cancer gallstones*.

- Node size follows the number of links (this can be changed).
- Drag a group by its name or area; pin it with the anchor.
- Open **List** to read abstracts and export a selection as RIS or BibTeX.
- Optionally include recent preprints from Europe PMC (dashed border). They are not peer reviewed.

## Citation map

Choose **By citations** and give one paper (DOI or PMID, or drop its PDF). Gallium places the most similar papers around it, using bibliographic coupling and co-citation.

![Citation map around a review on gallbladder cancer, marked with a star](docs/img/citations.jpg)

- The star is the starting paper; its icon and color can be changed in the legend.
- Click another paper to highlight its path to the starting paper.
- Data come from iCite (PubMed), or from Crossref and OpenCitations for any DOI.

## Filters

![Filters panel with search scope, include and exclude fields](docs/img/filters.jpg)

- **Search scope (1–4):** title → title or abstract → all of PubMed → any of the words, with the number of papers available.
- **Include** (green) and **Exclude** (red): words, DOIs or PMIDs, separated by commas.
- **Quantity:** number of papers and years.
- **Links:** minimum shared terms and links per paper.

## Links and scissors

Click a link to see the shared terms and citations. A small scissors bubble appears next to it.

![A selected link with the scissors bubble and the list of terms to exclude](docs/img/cut-link.jpg)

- In the topic map, pick the terms that should no longer link papers, or cut only that link.
- In the citation map, the scissors cut the link directly.
- Restore cut links in **Filters**, or use **Undo**.

### Hidden links

To keep the map readable, each paper only keeps its strongest links. Click a paper and press **Hidden links** in its details panel to draw the ones hidden for that paper with a red glow; press it again to remove them. The **?** says why they are hidden, and **Download CSV** lists them. Hidden links are never included in exported figures.

## Groups and style

Click a group's name or area to change it, one group or all at once.

**Opacity and ring** for one cluster or one paper: point at the cluster name or at a sphere (it grows a little) and press the two-circles button. Set the opacity (1 to 100) with the slider or the number box, and add a ring with its own color, from a solid line to a dotted one. Rings and opacity are saved with the map and kept in exported figures.

![Options of one topic: name, ring, background and node color and shape](docs/img/group-options.jpg)

- **Title:** name, alignment (also curved along the ring), size, position, color, font, bold, italic, underline, superscript and subscript.
- **Ring and background:** color, dashes and translucency.
- **Nodes:** color and shape.
- **CSV** with the papers of that group.

The graph sits on a rounded canvas over a squared backdrop. While you drag the legend, alignment guides show when its edges or centre line up with the canvas or the graph (turn them off with **Alignment guides while dragging**).

Under **Filters**, type how many papers you want (5 to 500) or pick one of the suggestions. In **Export**, tick **Include papers and links count** to print that summary on the PNG, PDF or PPTX.

The **ⓘ** button in the header opens **About**: how the app works, the criteria and algorithms behind the graph, and a FAQ.

Solid lines are links by shared terms and dashed lines are links by citations. The more two papers share, the shorter their line tends to be. The **Distances** button in **Settings → Layout** switches between this and even spacing. **About** includes a diagram of every step and decision.

**Settings** has the rest: palettes, background and outer border, grid, guides and ruler, nodes, links and layout. There is also a dark theme.

| Settings | Dark theme |
|---|---|
| ![Chart settings panel](docs/img/settings.jpg) | ![The same map in the dark theme](docs/img/dark.jpg) |

## Legend

![Legend menu with alignment buttons and free mode](docs/img/legend.jpg)

- Sits outside the network, separated by a thin dotted line, so it never covers it.
- Drag it by its title, or use the 8 alignment buttons in the **⋯** menu. **Free mode** lets it go anywhere.
- Drag its corners to scale it, or its sides to change width or height.
- Click its border to set background, border style, thickness, color and corners.

## Family tree

Press the family-tree icon next to **List view** on a map (it starts from the seed paper, or from the paper you have open), or **Family tree** in any paper's card. It is a separate view; **Back to map** returns to the map as you left it.

- **Generations:** it opens with the references of your paper and the papers that cite it.
- **How many and which:** the **Per branch** slider (1 to 30, 5 at first) sets how many each branch shows; **Order** puts the closest first (the most similar to the paper chosen in **Compared with**), the most cited or the most recent. When a paper has more than 200 citing papers, the order is applied among its 200 most cited. The labels on the left say how many are shown out of the total.
- **Branches:** tap a reference to open what it cites, or a citing paper to open who cites it, and keep going. Only one path stays open on each side: tapping another paper of the same level closes the previous branch and opens the new one. Tap it again to close it.
- **Your paper:** choose its icon and colour (remembered in your browser).
- **Heat map:** each circle is shaded by how similar it is to the paper chosen in **Compared with**: lighter means less, darker means more. **Your paper** (default) shows how far each branch drifts from where you started; **Previous paper** (one step closer to yours) shows how strong each step is. The thickness of the lines always reflects the step. Distant generations tend to look light, partly because older papers cannot share later references. Choose **Shared references** or **Shared terms**.
- **Measure:** **Similarity %** (default) is the cosine, shared ÷ √(A × B), so a long reference list does not look closer just because it is long. The colour scale is fixed (0 to 50 % or more, square-root), so it does not change when you open another branch. **Raw count** shades by the number shared, relative to the highest on screen. A dashed circle means not enough data (for the percentage, fewer than 5 references or 3 terms on either side).
- **Layout:** by generation or by year. Solid lines form the tree; dashed lines are other citations between the papers shown.
- **Direction arrow:** on the left, an arrow runs from top (**It cites**: the papers yours cites, older) to bottom (**Cite it**: the papers that cite yours, newer). A small sphere and a dashed horizontal line mark the height of your paper. The bands are labelled **F0 · P1** (your paper, the seed), **P2, P3, P4…** going up (P = past: what it cites, then what those cite) and **F1, F2, F3…** going down (F = future: who cites it, then who cites those), with how many papers are shown out of the total. The arrow also appears in the exports.
- **Hover a circle** to read what its text means (the %, the number of references, the generation). **Paper details** and **Figure legend** in the toolbar show or hide the text under each paper and the colour legend, on screen and in the exports (remembered in your browser).
- **Palette and bands:** **Palette** changes the heat map colours (Indigo, Teal, Green, Rose, Grey, Viridis, Ocean); **Bands** sets the stripe behind each generation (the Excel colours, soft grey, blue, warm, or none). Both are remembered in your browser and appear in the PNG, PDF and PowerPoint too (the year view has no bands). Labels have no background, so they never hide lines.
- **Trunk:** your paper plus the papers whose branch is open is drawn in orange, so the main line stays visible with many papers per branch. **Marked, fade the rest** dims everything else.
- **Export:** the top bar's **Export ▾** opens the same panel while the tree is open. There you also set the title (or no title), a figure label (“A”, “Figure 2”), a caption under the figure (bold, italic, size, alignment, colour), the margins (narrow, normal, wide), the page colour (or transparent PNG), an outer border and the PNG resolution. Hide the colour legend with **Figure legend** in the toolbar. **Export ▾** (or **Export from here** in a paper's card) lets you choose what goes out: everything shown, the trunk only, a paper and its descendants, a paper and its ancestors, or chosen generations. What will be exported stays highlighted. Formats: PNG, PDF or PowerPoint with editable shapes, and Excel or CSV lists.
- **README:** tick **Also download a README** in **Export ▾** and every download is followed by a text file that explains F0, P2, F1, the %, n refs, colours, lines and the list columns.
- **Lists:** with **Everything shown**, they include every related paper of your paper and of the open branches (up to 5,000 citing papers each); with a part of the tree, only those papers. One row per paper, coloured by generation in Excel, with a sheet that explains the colours (CSV files cannot hold colours, so the colour is written in a column).

Citations come from OpenAlex, whose coverage is not complete. The tree is not stored in saved maps.

## Author map

Press **By authors** (next to the two map types). It is a separate view; **Back to map** returns to your map.

- **Search:** a name (“Lorenzo Bermejo J” or “Justo Lorenzo Bermejo”) or an ORCID, with optional institution and years.
- **Source:** **PubMed** (default) or **OpenAlex**. In OpenAlex you first choose the right person among namesakes.
- **Reading the map:** the star is the author; spheres are coauthors, bigger with more publications together; colour and position group them by main institution; lines join people who published together. **Institution links** adds dashed lines between colleagues of the same institution.
- **Explore:** click a coauthor to see institutions and shared publications, and **Put in the centre** to follow the network. The **Coauthors** slider sets how many are drawn (10 to 100).
- **Export:** PNG figure, or a CSV list of all coauthors.

Up to the 200 most recent publications are read. In PubMed, people with the same name can be mixed (an ORCID avoids it), and affiliations are free text, so institution grouping is approximate. Papers with more than 40 authors do not draw lines between coauthors. The author map is not stored in saved maps.

## Years and timeline

![Citation map shaded by year, with the timeline and round buttons](docs/img/timeline.jpg)

- **Shading:** darker circles are newer papers, lighter ones older, keeping each topic color. In Settings → Node shading by year you can choose year only or topic color only.
- **Timeline:** a bar per year with a two-handle slider. Papers outside the range are hidden on screen and in exports.
- **Round buttons** (bottom left): **?** explains how to read the map, the target centers on the seed paper, and the bars show or hide the timeline.

## Paper list and details

![Paper list on the left, citation map in the middle and details of one paper on the right](docs/img/panels.jpg)

- **List (left):** press **List view** to show or hide the papers of the map, with the seed paper first. Sort them, filter by text, or press **Select** to export some of them as RIS or BibTeX.
- **Details (right):** click a paper in the map or in the list to see its authors, year, journal, citation count, source and abstract.
- **Open in:** icons for the paper page, a free PDF, DOI, Google Scholar, PubMed, Semantic Scholar and CORE.
- **Prior works** (in **Filters**): the papers most cited by those in the map.
- **Derivative works** (in **Filters**): the papers that cite the most papers in the map.

Click a prior or derivative work to highlight the related papers in the map, or press **Use as seed** to build a citation map from it. They come from iCite when the papers have a PMID, and from OpenAlex otherwise.

## Export

**Export → Preview, margins and legend** shows the figure before you download it.

![Export preview with a panel label and a figure caption](docs/img/export-preview.jpg)

- **Formats:** PNG (three resolutions), PDF (A4, A3, A5, Letter, slide sizes or custom) and PowerPoint with editable shapes.
- **Figure caption:** bold, italic, superscript, subscript, font, size, color and alignment.
- **Figure label:** "A", "Figure 1" or any text, at the top left corner.
- Title, margins, legend, background and outer border.
- Data as **CSV**.

In PDF, a caption or label with symbols outside Latin-1 (for example Greek letters other than µ) is embedded as an image.

## Saving and undo

- **Save** writes the whole map (papers, style, names, positions) to a file; **Open** brings it back.
- **Undo** and **Redo** are in the top bar (Ctrl or ⌘ + Z, add Shift to redo).

## Method

**Topic map.** Two papers are linked if they share at least N terms (MeSH and keywords), weighted by rarity. Terms present in more than 60% of the results, and some generic ones, are ignored. Each paper keeps its 4 strongest links (this can be changed). Topics are modularity-based groups. Preprints have no MeSH terms, so they are linked by their keywords and by terms from the PubMed results found in their text.

**Citation map.** Similarity to the starting paper is the average of bibliographic coupling and co-citation (cosine). It shows the 39 most similar papers among a sample of references, citing and co-cited papers. With Crossref and OpenCitations, co-citation is estimated from a sample of citing papers.

Gallium is meant for exploring a field. It does not replace a systematic search.

## Data sources and privacy

| Source | Used for |
|---|---|
| [PubMed E-utilities](https://www.ncbi.nlm.nih.gov/books/NBK25501/) | Topic search, abstracts, MeSH terms |
| [Europe PMC](https://europepmc.org/) | Topic search, preprints |
| [OpenAlex](https://openalex.org/) | Topic search, citation maps, related works |
| [Semantic Scholar](https://www.semanticscholar.org/) | Topic search, citation maps |
| [Crossref](https://www.crossref.org/) | Topic search, metadata |
| [OpenCitations](https://opencitations.net/) | Citations for any DOI |
| [iCite](https://icite.od.nih.gov/) | Citation data (NIH) |
| [arXiv](https://arxiv.org/) | Topic search, through [DataCite](https://datacite.org/) |
| [DBLP](https://dblp.org/) | Topic search (computer science), through its SPARQL service |
| [Unpaywall](https://unpaywall.org/) | Free PDF of a paper (asks for your email) |
| [CORE](https://core.ac.uk/) | Link to search each paper |

Choose the source next to the search box. The details panel of each paper shows the source it came from. Where a source gives no keywords, Gallium takes terms from titles and abstracts.

arXiv and CORE do not accept requests from a web page, which is why arXiv is read through DataCite and CORE is only a link.

OpenAlex and Semantic Scholar limit anonymous requests. A free key of your own, entered in Settings → Data sources, helps; it stays in your browser.

Searches go from your browser straight to these services. A dropped PDF is not uploaded: only its DOI, arXiv number, PMID or title is sent to look the paper up.

## Built with

One static `index.html` on GitHub Pages, with [Cytoscape.js](https://js.cytoscape.org/), [jsPDF](https://github.com/parallax/jsPDF), [PptxGenJS](https://gitbrent.github.io/PptxGenJS/) and [PDF.js](https://mozilla.github.io/pdf.js/).

## Author

[Stefano Simonetti Macaya](https://dotstefano.github.io/Portfolio/)
