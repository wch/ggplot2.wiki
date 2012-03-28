
# Visual test system instructions

This is a primer on how to download and the visual test code.

System requirements:

* ImageMagick, to do image comparisons
* Ghostscript, to convert from PDF to PNG (ImageMagick's `convert` function apparently uses Ghostscript to do this conversion but I had weird color consistency problems with it).
 * If you have ImageMagick installed, without a separate Ghostscript installation, you can use IM's `convert` utility by setting a flag in the `convert_pdf2png` function (this will be easier in the future).


I don't know if this will work on Windows right now -- it's possible I've handled path names and done other things that work only on Unixlike systems. If you try this on Windows, please let me know what works and doesn't work.

Also see the [[Visual test system]] overview page for further information.

### Get the code

First, install the package:

```R
library(devtools)
dev_mode()
install_github('vtest', 'wch')
```


## Run visual tests

In the ggplot2 directory, start up R. (You can also start in another directory, and later on specify the directory of the package.)

```R
library(devtools)
dev_mode()
load_all('.')
library(vtest)

# Run all the visual tests
vtest()
```

This will run all the visual tests. If your code is at `/somepath/ggplot2/`, then the results from vtest will be saved in `/somepath/ggplot2-vtest/`.

Whenever you run `vtest()`, the results are automatically saved in `lasttest/resultset.csv`. If the working tree of your project is clean (you haven't modified files since the last git commit), then it will ask you if you want to add the results to the test database. There are two parts: the *commit* table and the *resultsets* table. For the purposes here, you should answer yes to both.

## Visualize test results

After you run the tests, you can generate web pages that illustrate the results, highlighting which tests had warnings, and which had errors.

```R
vtest_webpage()
# Writing /some_path/ggplot2-vtest/html/index.html
# ... [A bunch of other output] ...
```

Open the `index.html` page in a browser to see the results.


## Make changes to your code


Now you can make changes that will result in different test images. You can modify the code for the visual tests. You can also add, remove, or rename tests. Or if you're serious, you can edit "real" code in your project.

After you make the changes, re-run the tests:

```R
# ... edit code ...

vtest()
```


## Compare test results to a set of results from another test run

Each commit of your project has a set of tests in it, and the results of the tests for a given commit (the output images and any warnings/errors) is called a *resultset*. The resultset for each commit can be stored in the test database. The current (uncommitted) working tree of your project can also have a resultset, but this resultset can't be saved to the database.

If you would like to compare the last *resultset* to another resultset, based on tests in another commit, you can use `vdiffstat()` to print out a table of test results, and `vdiff_webpage()` to generate web pages that show the differences.

The command below will compare the resultset from the last commit (`HEAD`) to the resultset from the last-run test (which was not necessarily run on committed code). Any valid git refspecs can be used, such as the `HEAD^` used here, a branch name like `mybranch`, or a commit SHA hash like `04afe8`. An empty string, `""`, refers to the last resultset. 

Here is what the output might look like (with shortened descriptions and hashes for readability):

```R
vdiffstat("HEAD^", "")
#   context                      desc status  hash1  hash2 order1 order2
#   dotplot           multiple groups      D ecce89   <NA>     15     NA
#   dotplot stackgroups with 3 groups      A   <NA> 910c60     NA     26
#   dotplot bin y, dodging, stackgrou      A   <NA> 3ab86b     NA     29
# geom-path             lines, colour      C 06ae72 a1249e      3      3
```

This means that one test was (D) deleted, two tests were (A) added, and the output image for one test (C) changed.


This will generate webpages for viewing the differences:

```R
vdiff_webpage()
# Writing /some_path/ggplot2-vtest/diff/index.html
# ... [A bunch of other output] ...
```

Open index.html in a browser to view the differences. These pages highlight added, deleted, and changed images, unlike the pages from `vtest_webpage()`, which highlight test images that raised warnings and errors.

In most cases, you will want to commit the changes to your code if there were no changes to the test results. If you are fixing a bug or adding/removing tests, then you will of course want there to be changes to the results.
