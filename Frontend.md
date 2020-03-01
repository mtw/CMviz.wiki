**Note** _This page describes the project code for visualization and is meant to be used as a software development reference. If you are interested in learning about the functionality of the project, you should consult the [[tutorial|Tutorial]]. Also note that this page will be focused on the code required for the covariance model visualization. The code from other parts of the project (such as `landing.html` in the `upload_file` app) are simple HTML+CSS scripts and do not require extensive explanation._

**Frontend** refers to the presentation layer of a software, in this case the web application. This project relies heavily on the [D3](https://d3js.org/) Javascript (JS) library, besides the common web development technologies, to generate the visualization of covariance models and enable interactivity. The latest version, v5, of the `D3` is used.



## Code structure and integration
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

## Scripts
Most of the relevant code is located in the JS files but some basic page structure is defined in the main HTML script and some general styling is defined in the CSS scripts.

The JS code is broken down into multiple scripts for readability and maintainability reasons. Generally, each script creates new objects and defines their behaviors, except for the main script `main.js` which simply loads data, defines globals, and calls the other scripts.

The scripts are imported into the main HTML script via `<script src="{% static 'js/{script}.js' %}"></script>`
and are ultimately run by calling the `runMain()` function via `<script>runMain()</script>`; the function is defined in the `main.js`. Note that the order of importing JS scripts is important as they might depend on each other.

### `main.js`
This script defines globals, loads in data, and calls code from other scripts.
#### globals
* `LENDATA` contains the data from genome length file
* `CMDATA` contains the data from the merged .cmout files
* `SETTINGS` contain the global visualization specifications such as text size of sequence identifiers (`seqTextSize`)
* `scales` contain d3.js objects that are bijective functions used for linear and logarithmic scaling between cursor position on a slider and associated numerical values

#### data loading
Uses the `Promise` class to ensure that the required files are loaded before any further code runs.

### `cmfield-background.js`
Generates the vertical and horizontal grid lines, as well as horizontal stripes. It uses a resize `EventListener` on the window object to respond to adapt to various window heights and widths. 

The visualization of the .svg format that is created by d3.js is not cognizant of overflow or blank space, thus additional functions need to be employed to make sure that the visualization stretches to the bottom of the screen and overflow only when the content does not fit the window.