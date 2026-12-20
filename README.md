# Penguin Explorer

An interactive visualization of the Palmer Penguins dataset, built with D3.js.

**Live version:** https://lucas-zoetemelk.github.io/Penguin-Explorer/

![Penguin Explorer: Overview tab with a linked selection of Chinstrap penguins](teaser.png)

## Project description

Penguin Explorer helps students, teachers and people interested in ecology explore how the three penguin species of the Palmer Archipelago in Antarctica (Adélie, Chinstrap and Gentoo) differ in body size and bill shape. The data contains measurements of 344 penguins, collected between 2007 and 2009 on three islands; 333 complete observations are used.

The tool is organised in three tabs. The **Overview** shows six small, linked views: sample counts, body mass by species and by species and sex, two scatterplots and a correlation heatmap. Selecting penguins in one view (by brushing a scatterplot or clicking a bar or box) highlights the same penguins in all other views, so users with basic knowledge can answer the main questions at a glance. The **Exploratory Analysis** tab shows one large plot at a time, chosen from eight types: scatter plot, box plot, violin plot, scatterplot matrix, correlation heatmap, parallel coordinates, alluvial plot and PCA. The available options change with each plot type, which lets more experienced users investigate relationships in more depth. The **Key Insights** tab summarises our findings, such as the clear size difference of Gentoo penguins and a Simpson's paradox between bill length and bill depth. Filters for species, sex and island apply to every view.

## Running the project locally

1. Clone the repository:
   ```
   git clone https://github.com/lucas-zoetemelk/Penguin-Explorer.git
   cd Penguin-Explorer
   ```
2. Start a local web server in the project folder, for example with Python:
   ```
   python3 -m http.server 8000
   ```
3. Open http://localhost:8000/ in a web browser.

A local server is needed because browsers block loading `penguins.csv` when `index.html` is opened directly from the file system. No installation or build step is required; D3.js v7 is loaded from a CDN, so an internet connection is needed.

### Files

| File | Content |
|---|---|
| `index.html` | The final visualization (HTML, CSS and JavaScript in one file) |
| `penguins.csv` | The Palmer Penguins dataset |
| `index_v1.html` | First version of the dashboard, kept for reference |
| `teaser.png` | Screenshot of the visualization |

## Implementation

All views are implemented directly in D3.js v7; no other charting or visualization libraries are used. The PCA, the density curves and the trend lines are computed in our own JavaScript code, and the alluvial plot is built from scratch without plugins.

## Team members and contributions

| Team member | Contribution |
|---|---|
| Lucas Zoetemelk | *e.g. first version of the dashboard (filters, linked selection, box/violin plot, heatmap, scatterplot, parallel coordinates)* |
| *Name* | *e.g. user interface design and sketches, restructuring into the three-tab version, Key Insights* |
| *Name* | *e.g. …* |


## Data source

Horst, A. M., Hill, A. P., & Gorman, K. B. (2020). *palmerpenguins: Palmer Archipelago (Antarctica) penguin data.* R package. https://allisonhorst.github.io/palmerpenguins/ — data originally collected by Dr. Kristen Gorman and the Palmer Station Long Term Ecological Research Program.
