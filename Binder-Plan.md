# Plan of Work for Binder Instance

## Goal
Create a Binder instance for repository located at https://github.com/OpenDataLiteracy/SPL-KO . This repo has code in R Markdown Notebooks that were created with RStudio. Ideally, a Binder instance would support interactive RStudio sessions for these notebooks so that anyone can make changes and execute the code within a browser. This will support the reproducibility and accessibility of the project.

## [Steps](https://mybinder.readthedocs.io/en/latest/introduction.html)
1. Gather code into a Binder ready repository (public location, does not require passwords, designed to be read content) **DONE**
2. Create Configuration files for the environment and upload to repository
    - runtime.txt (one line, like: r-2019-02-14)
    - install.R (contains one or more install.packages(), like: install.packages(c("broman", "knitr", "rmarkdown")))
3. Build Binder repository on https://mybinder.org
4. Configure Binder link to be an RStudio user interface (Make a badge AKA the URL that will have the binder open with repository in RStudio in a browser (like: https://mybinder.org/v2/gh/kbroman/FruitSnacksBinder/master?urlpath=rstudio , The ?urlpath=rstudio at the end))
    - Proper badge in README.md file: [![Binder](https://mybinder.org/badge_logo.svg)]( put_url_here )

- Karl's tutorial using R with Binder https://kbroman.org/blog/2019/02/18/omg_binder/ 
  - Steps:
    1. An runtime.txt file with a line like r-2019-02-14
    2. Either an install.R file or a DESCRIPTION file. The key thing here is specifying what packages to install.
    3. Make a badge with the correct URL.
