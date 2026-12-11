# art-in-a-haystack

## Overview
Art in a Haystack is a digital art museum built with `Shiny` in `R` displaying public domain art from the Metropolitan Museum of Art.

The exhibits in Art in a Haystack are arranged by subject or color, rather than the typical practice of grouping art from the same artistic movement, so that art from different places and time can be viewed together and compared. 

## How to visit the Museum

Clone the repository into your local machine.

```
git clone https://github.com/i-ow/art-in-a-haystack.git
```

Open Rstudio and open `haystack_dashboard.Rmd`. Click run all in the top right corner of `haystack_dashboard.Rmd`.

It may take a few minutes for all the images to load.

## Navigating

Once `haystack_dashboard.Rmd` has loaded, click on each tab to see a different art exhibit. The first five tabs display art with commonly occurring subjects: animals, the human figure, sea, land, and flowers. Look at these to explore how universal themes have been portrayed across different cultures. The other five tabs feature art with common colors: red, yellow, green, blue, and black. Visit these tabs to explore aesthetic similarities between art from around the world and throughout time. Hover the mouse over any image to read a description of the art piece.

## How was Art in a Haystack made?

None of the other files in this repository need to be run to visit the museum, but are provided to document the process of making it. The files are explained below.

## Exploratory analysis

Clone the Met Museum metadata into your folder.

```
git clone https://github.com/metmuseum/openaccess.git
```

Then copy and rename the CSV containing all the objects into the main folder.

```
cp ./openaccess/MetObjects.csv ./MetObjects.txt
```

Using this metadata, we then can explore answers to the following questions:

### Where do the art pieces come from?

`geo_time_distribution_visualizations.Rmd`

### What are the most frequent subjects?

`Met_subject_EDA.ipynb`

### How were the colors in the art pieces identified?
`color_filtering.ipynb`

### How were the images downloaded?
`automate_met_image_download.ipynb`

### How was metadata condensed to a smaller csv?
`subset_met_data.ipynb`

### Acknowledgements
The art featured in Art in a Haystack is all in the public domain. The images were accessed using the Met's open access policy (https://www.metmuseum.org/policies/image-resources). The descriptions of the art pieces come from the Met's open access metadata csv (https://github.com/metmuseum/openaccess). For more information about any of the art pieces, look them up on the Met's online catalog (https://www.metmuseum.org/art/collection/search).
