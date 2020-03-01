**Note** _This page describes the project code for visualization and is meant to be used as a software development reference. If you are interested in learning about the functionality of the project, you should consult the [[tutorial|Tutorial]]. Also note that this page will be focused on the code required for the covariance model visualization. The code from other parts of the project (such as `landing.html` in the `upload_file` app) are simple HTML+CSS scripts and do not require extensive explanation._

**Frontend** refers to the presentation layer of a software, in this case the web application. This project relies heavily on the [D3](https://d3js.org/) Javascript (JS) library, besides the common web development technologies, to generate the visualization of covariance models and enable interactivity. The latest version, v5, of the `D3` is used.



# Code structure and integration
The visualization is integrated into the project as a Django app. All of the files required for running the visualization are located within the app's folder `viz` apart from the uploaded files that are located in the sibling `uploads` folder. This is the structure of the required files:

```
uploads
│ {identifier}.csv     (merged .cmout files)
│ {identifier}.genomes (sequence length file)
viz
└── static
│   └── css
│   │   │ general-styles.css
│   │   │ styles.css
│   │
│   └── graphics
│   │   │ favicon.ico
│   │
│   └── js
│       │ main.js
│       │ slider.js
│       │ {...}.js
│
└── templates
    └── viz
        │ main.html 
```

The `static/{}` and `templates/viz/{}` directory structure is required by Django's static file finder.

### Dependencies
All of the code can be executed in modern browsers. An Internet connected is needed for the `d3.js` to be pulled during runtime<br>`<script src="https://d3js.org/d3.v5.min.js"></script>`.

### Interaction with other parts in the project
The frontend directly interacts with other parts during the call of `render(request, "viz/main.html", context)` in `viz/views.py`. The `render()` function passes the target filenames in the `context` variable so that the visualization app knows which files should be loaded.

In this project, the frontend is not sending any data to the backend.

# Scripts
Most of the relevant code is located in the JS files but some basic page structure is defined in the main HTML script and some general styling is defined in the CSS scripts.

The JS code is broken down into multiple scripts for readability and maintainability reasons. Generally, each script creates new objects and defines their behaviors, except for the main script `main.js` which simply loads data, defines globals, and calls the other scripts.

The scripts are imported into the main HTML script via `<script src="{% static 'js/{script}.js' %}"></script>`
and are ultimately run by calling the `runMain()` function via `<script>runMain()</script>`; the function is defined in the `main.js`. Note that the order of importing JS scripts is important as they might depend on each other.

## `main.js`
This script defines globals, loads in data, and calls code from other scripts.
### globals
* `LENDATA` contains the data from genome length file
* `CMDATA` contains the data from the merged .cmout files
* `SETTINGS` contain the global visualization specifications such as text size of sequence identifiers (`seqTextSize`)
* `scales` contain d3.js objects that are bijective functions used for linear and logarithmic scaling between cursor position on a slider and associated numerical values

### data loading
Uses the `Promise` class to ensure that the required files are loaded before any further code runs.

## `cmfield-background.js`
This script generates the vertical and horizontal grid lines, as well as horizontal stripes. It uses a resize `EventListener` on the window object to respond to adapt to various window heights and widths. 

The visualization of the .svg format that is created by d3.js is not cognizant of overflow or blank space, thus additional functions need to be employed to make sure that the visualization stretches to the bottom of the screen and overflow only when the content does not fit the window.

## `download-button.js`
This script generates two buttons&mdash;the download button and the clear button located on top of the download button.
### `makeDownloadButton()`
This function generates a button which calls `returnFASTA()` when clicked. `returnFASTA()` extracts the alignment data from the global variable `cmFieldChosen` which contains the id's of the selected covariance model hits. This data is then processed to remove gaps and truncation indicators, and other data is added in order to get an output of [[this|Tutorial#output-format]] format. The data is then prepared and downloaded, all on the frontend side.

### `functionalizeClearSelectionButton()`
This function add behavior to the clear button `#clear-selection-button` defined in the `main.html`. When the button is clicked, the global `cmFieldChosen` set is emptied, blinking selection animations are halted and the style of rectangles representing the covariance model hits are restored to the initial state.

## `dragging.js`
This script enables the dragging/repositioning behavior of sequence lines. It defines the `swapPos(oldPos, newPos)` function that calculates the new positions for all sequences, and it defines a EventHandler `dragHandler` that is evoked when sequence identifier dragging event is triggered. The handler will detect the range of sequences that have to be repositioned, it will check for limit conditions and then call the `swapPos()`.

### `swapPos(oldPos, newPos)`
This function uses two maps (_identifier -> position_ and _position -> identifier_) to find and shift all the sequences that are located in between the old position of the dragged element and its new position.

## `gradients.js`
This script contains three functions `hslToRgb(h, s, l)`, `makeGradient(color1, color2, cm)` and `makeNGradients(uniqueCm)`. It generates gradient definitions that can be used as background of .svg elements.

### `hslToRgb(h, s, l)`
This function converts HSL color into an RGB color. This is necessary because it is difficult to generate well-distributed RGB colors but it is easy to generate well-distributed HSL colors (by uniformly partitioning the hue range). This is not perfect, though, because it does not generate a [perceptually uniform color space](https://programmingdesignsystems.com/color/perceptually-uniform-color-spaces/index.html).

### `makeGradient(color1, color2, cm)`
This function generates the `linearGradient` objects.

### `makeNGradients(uniqueCm)`
This function generates random colors such that they are well-distributed and call the gradient-making function.

## `slider.js`
This function generates a range slider. To do that, it has to solve following tasks:
* define string formatting of the value,
* find limit values (minimum and maximum values),
* create slider components:
    * group element necessary for slider positioning
    * background and foreground line
    * `hoverCircle` which activates on slider hover
    * `cmCircle` which is the red marker activated on covariance model hit hover
    * `leftCircle` and `rightCircle` which denote the chosen range
    * `valueText` which contains the displayed numerical value
    * score type text
* define behaviors:
    * hovering the line
    * unhovering the line
    * starting to drag circle limit
    * ending to drag circle limit
    * dragging circle limit

This script interacts with elements outside of the script because it needs to modify the covariance model hit rectangles when the selected range is changed (because it needs to fade or unfade the rectangles), thus the `updateUtrsOpacity()` call.

## `tooltip.js`
This script generates the tooltip and its appearing and disappearing behavior.

## `sausages.js`
This script generates the inclusion buttons in the toolbar on the left. (The name stems from the similarity of the buttons to the links in a sausage.) The script positions them carefully&mdash;again the .svg is incognizant of space a `text` element is taking up, so it has to generate it, measure it and reposition. When a button is clicked, the inclusion condition is updated in the covariance hit models and their opacity status is being reevaluated together with the already existing inputs from range sliders.

## `cmfield.js`
This script groups the covariance model hits according to which sequence they belong to. It generates horizontal groups that are y-translated. Each group contains a sequence id, sequence line and covariance model hit rectangles. These rectangles are given behaviors on hover and click. Hovering is already described in the `slider.js` but it is defined here in the `updateSliders(d)` function. Clicking is a crucial part of the selection feature: in brief, it changes the hit's id belonging status in the `cmFieldChosen` global variable, and starts or stops a blinking animation `blinkAnimation(obj)`.

### `updateSeqLength()`
This function responds to window resizing so that the sequences lines maximize space in the window.