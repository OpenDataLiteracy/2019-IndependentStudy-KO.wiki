# Plan of Work for Binder Instance

## Goal
Create a Binder instance for repository located at https://github.com/OpenDataLiteracy/SPL-KO . This repo has code in R Markdown Notebooks that were created with RStudio. Ideally, a Binder instance would support interactive RStudio sessions for these notebooks so that anyone can make changes and execute the code within a browser. This will support the reproducibility and accessibility of the project.

## Steps (https://mybinder.readthedocs.io/en/latest/introduction.html)
1. Gather code into a Binder ready repository (public location, does not require passwords, designed to be read content) **DONE**
2. Create Configuration files for the environment and upload to repository
3. Build Binder repository on https://mybinder.org
4. Configure Binder link to be an RStudio user interface (https://mybinder.readthedocs.io/en/latest/howto/user_interface.html)

- Karl's tutorial using R with Binder https://kbroman.org/blog/2019/02/18/omg_binder/ 

Configuration Files Needed:
- install.R
- runtime.txt
- DESCRIPTION
