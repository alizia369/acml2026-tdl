# Hands-on notebooks · Topological Deep Learning tutorial, ACML 2026

Four self-contained notebooks. Each installs what it needs, downloads small public datasets, and runs on a laptop CPU or Google Colab.

| Notebook | Topic | Real data | Time (CPU) |
|---|---|---|---|
| [01 · The shape of a point cloud](https://colab.research.google.com/github/alizia369/acml2026-tdl/blob/main/materials/notebooks/01_point_clouds.ipynb) | Vietoris–Rips, barcodes, stability, vectorisation | Stanford bunny scan | ~45 s |
| [02 · Topology of pixels](https://colab.research.google.com/github/alizia369/acml2026-tdl/blob/main/materials/notebooks/02_pixels.ipynb) | cubical persistence, broken vessels, anomaly maps, spectra | coins, retina, MNIST, TopoTTA heat maps, Indian Pines | ~15 s |
| [03 · Topology inside a deep network](https://colab.research.google.com/github/alizia369/acml2026-tdl/blob/main/materials/notebooks/03_inside_the_network.ipynb) | differentiable persistence, persistence loss, topological autoencoder, layer-wise topology | synthetic | ~2–4 min |
| [04 · Beyond graphs](https://colab.research.google.com/github/alizia369/acml2026-tdl/blob/main/materials/notebooks/04_beyond_graphs.ipynb) | boundary matrices, Hodge Laplacian, simplicial and hypergraph networks, TopoX | digits | ~2–3 min |

`data/` mirrors every dataset the notebooks use, so a live session does not depend on third-party links: the notebooks try this folder first and fall back to the original source. `data/topotta_maps.npz` holds six anomaly heat maps digitised from the qualitative figure of the TopoTTA paper (IEEE TPAMI 2026), with their ground-truth masks; Notebook 2 also carries an embedded copy.

Data sources: scikit-image sample images (coins, retina); MNIST test set via github.com/fgnt/mnist; Stanford bunny via github.com/alecjacobson/common-3d-test-models; Indian Pines (AVIRIS) via github.com/gokriznastic/HybridSN; scikit-learn digits.

Slides: [`slides/TDL_ACML2026_tutorial_slides.pptx`](slides/TDL_ACML2026_tutorial_slides.pptx) (PowerPoint, with animations, videos and speaker notes) and [`slides/TDL_ACML2026_tutorial_slides.pdf`](slides/TDL_ACML2026_tutorial_slides.pdf) (static copy).
