## Content

1. **[Anatomy](#anatomy)**. How is the website structured?
1. **[Input](#input)**. What kind of data does the tool expect?
1. **[Output](#output)**. What kind of data does the tool return?
1. **[Features](#features)**. What can the tool do?


#### General steps
[upload](#input) - [explore](#exploring-hits) - [filter and select](#filtering-hits) - [download](#output)

## Anatomy
This online tool consists of two main pages&mdash;the home page and the visualization page.
* The home page gives brief information about the project, provides useful links and enables upload/selection of data for visualization.
* The visualization page contains two major parts&mdash;the **toolbar** on the left and the **field** on the right.
    * The **toolbar** contains sections for *download* and *filtering*. The *download section* consists of a download button that is used for exporting the selected hits. The *filtering section* contains sliders and buttons that visually subdue hits.
    * The **field** contains an orientation grid in the background, sequence identifiers on the left and the sequence lines with covariance model hits as rectangles on the right.

## Input
_Cmviz_ requires data for visualization. You have two options:
1. You can upload **your own data**. You will need _.cmout_ files containing the covariance model hits, and a _.csv_ file containing the genome lengths. Before uploading, **check that your files adhere to these formatting guidelines**:
    * Covariance model hits files (_.cmout_ files) do not require formatting. Upload them as they are.
    * Genome length file should be a _.csv_ file containing two columns with arbitrary headers. First column should contain the sequence identifiers (e.g. _TBEV_MN735988.1_) and the second column should contain the sequence lengths (e.g. 134). This is not a part of Infernal's output, and you will need to make it on your own. You can also upload an empty _.csv_ file&mdash;the visualization will still function; however, some visual elements will be missing.
1. You can also choose to visualize the **example data** by clicking on the blue **example** link on the home page.

## Output
Apart from exploring the data visually, the user might be interested in exporting some of the selected data.
This is done via selection and download described [below](#selection-and-download). The output is a _.fasta_ file with a fixed format.

### Output format
For each selected hit, there will be a separate entry in the _.fasta_ file. Each entry consists of one line containing hit information and another line containing the sequence. The general structure of an entry is:

```
>{sequence identifier}|{sequence start}|{sequence end}|{strand orientation}
{alignment sequence}
```

Also note that:
* `{alignment sequence}` is not 80-character limited,
* gaps encoded as `-` are removed from `{alignment sequence}`, and
* truncation indicators encoded as `*[{...}` are removed from `{alignment sequence}`.

## Features
#### Exploring hits
You can explore the values associated with each hit (such as _bit score_ or _e-value_) by hovering over the hit of interest. 

When a hit is hovered over, numerical values will appear in the toolbar as well as red-white, circular markers in the range sliders. These markers can be especially helpful as they give the context to those values depending on the values of other hits in the dataset. (Note that the e-value slider is scaled logarithmically while other sliders are scaled linearly.)

Furthermore, upon hovering, a tooltip will pop up containing the alignment information about the hit.

#### Repositioning sequences
If you wish to compare hits from one sequence with hits from other sequences that might be far, you can reposition them to bring them closer. You can do this by clicking and dragging the sequence identifiers in the field upward or downward.

#### Filtering hits
Covariance model hits can be filtered with respect to their associated values (such as _bit score_ or _strand orientation_). By specifying the filtering limits for continuous values (via range sliders) or inclusion conditions for discrete values (via buttons), you can create a custom filtering/inclusion conditions. Covariance model hits that satisfy the filtering conditions fade, while others retain their full opacity.

#### Selection and Download
If you wish to download a subset of your data, you will have to select the wanted covariance model hits.
You can select them by clicking on them. When selected, covariance model hits will blink. To unselect them, click them again. If you wish to unselect all selected hits, click the red **clear** button in the download section of the toolbar.

When at least one hit is selected, the download button in the download section of the toolbar is enabled. When you click on it, you will download a _.fasta_ file that contains your selection. [Here](#output-format) you can read about the exact content and format of the downloaded file.