# art-in-a-haystack
Art in a Haystack is a virtual art museum built with Shiny in R displaying public domain art from the Metropolitan Museum of art filtered by subject and color.

To visit the museum, first download the csv file from https://github.com/metmuseum/openaccess, and name it MetObjects.txt and place it in your cloned repository. The csv file is not uploaded directly to this repository because it is too big. Then run haystack_dashboard.Rmd to create Art in a Haystack.

None of the other files need to be run to use Art in a Haystack but are provided to document the process of making it.
-ne_110m_admin_0_countries provides files to make a world map in geo_time_distribution_visualizations.Rmd

-all the other folders contain images that are used to build Art in a Haystack

-geo_time_distribution_visualizations.Rmd made visualizations showing where the art pieces in Art in a Haystack come from and when they were made

-MET_subject_EDA.ipynb explored the most frequent subjects appearing in the Met's collection and made overarching subject categories

-automate_met_image_download.ipynb web scraped the Met's online catalog and automatically downloaded the images used in Art in a Haystack

-color_filtering.ipynb sorted images as having red, yellow, green, blue, black, or none of those colors
