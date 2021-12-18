[[_TOC_]]

The PDF version of the API documentation is generated from the same tokens as the HTML, Doxygen is also the tool we use to generate both formats. Below are the instructions for how to generate the PDF version of the API documentation. 

:warning: LaTeX isn't the PALISADE preferred API documentation, though we currently support it the HTML documentation is the preferred API documentation. 

Document Generation on Ubuntu
=============================

Install Packages
----------------

Required Packages:
- doxygen
- graphviz
- pdflatex

```bash
sudo apt-get install doxygen
sudo apt-get install graphviz
sudo apt-get install texlive-full
```
> **Note** - The `texlive-full` download / install takes along time, there may be smaller distributions that are also work.

Build the LaTeX Source
----------------------

Before the PDF can be generated the project must be configured for `apidocs` to be generated, then source must be parsed for the doxygen style comments.

```
# from base of the palisade repository
mkdir build
cd build
cmake ..
```
> **Note** - the output of cmake should contain: `-- Doxygen and dot are found` if prerequisites are found.

Build the LaTeX source which will be in the `palisade-development/doc/apidocs/latex` directory
```bash
make apidocs
```
> **Note** - there are currently a number of errors that occur during this step of type `Error: /undefined in getenv`

Build the PDF
-------------

The output PDF is named `refman.pdf` and will be located in the latex directory, `palisade-development/doc/apidocs/latex`. 

```bash
# assuming starting from the build directory
cd ../doc/apidocs/latex
make -j
```
> **Note** - The build is not consistent and sometimes fails, best results occur when using the `-j` option.