# Visual test system overview

When working on the internal components of a complicated system like ggplot2, it's easy to inadvertantly introduce bugs. Unit tests (with the **testthat** package) can help detect new bugs and prevent regressions, but in many cases it's practically impossible to write a unit test for a bug that involves graphical output.

I've written a visual testing system designed for the needs of **ggplot2**, but it could in principle be used for other graphical programs in R. Here's a rough sketch of how it works:

* You write test scripts that will generate images.
* It runs the test scripts, and saves the images to disk.
* If they look good, you _commit_ the images to your git repository.

After some test results have been committed to the repository, they can be used as a a reference to automatically compare against in the future. In a typical use scenario, you make some changes to the code and then want to check if the changes altered the appearance of any visual tests. The goal of this visual test system is to make it easy to check for changes, and display them visually.

Here are some example results from the visual test system:

* A web page that shows [current test results](http://stdout.org/~winston/visual_test/html/aspect-ratio/).
* A web page that shows [changed](http://stdout.org/~winston/visual_test/diff/diff/visual_test/aspect-ratio/) test images.

***

# Usage

Here's how a typical session would work, assuming you already have some old test results added to your git repository.

First, you modify your code. Then run the visual tests to see if the code changes result in any changes to test images:

```R
# Start in your ggplot2/ directory.
# Run the set of visual tests. Each dot represents one test image.
vtest(".")
## aspect-ratio..........
## dotplot..........................

# See what changed
vdiffstat()
## status                                                      filename
##      M visual_test/aspect-ratio/0e0c9f946982f4e107d6896334e2d96b.pdf
##      M visual_test/aspect-ratio/117166117a979112ea098a765fb6572e.pdf
##      A      visual_test/dotplot/49685fcbc2b704a72257dc12535d0ac8.pdf
```

This means that two of the test images have been Modified (the images have changed) and one new test image has been Added. An added image shows up when you write a new test. If the test output was unchanged from before, then vdiffstat() would show nothing.

Now that you know that some files have changed, you can create a webpage to visualize the changes:

```R
vdiff_webpage()
## Writing visual_test/diff/diff/visual_test/aspect-ratio/index.html
## Converting 12 PDF files to PNG, using method ghostscript
## Comparing 2 pairs of images
## Writing visual_test/diff/diff/visual_test/dotplot/index.html
## Converting 26 PDF files to PNG, using method ghostscript
```

For the images that changed, it generates **comparison** images which highlight the changed portions in red. Open the pages with a web browser to see what changed and what didn't. You can see an example of the output [here](http://stdout.org/~winston/visual_test/diff/diff/visual_test/aspect-ratio/).

If the changes were not desired, then you can again modify your code and re-run the tests, until the changes go away.


## Test scripts

The test scripts are easy to write. Here's a simple one that generates two test images. It should be saved in `visual_test/aspect-ratio.r`. Note that the file name matches the name given to `vcontext()`.

```R
vcontext("aspect-ratio")

dat <- data.frame(x=1:8, y=1:8, f=gl(2,4), expand.grid(f1=1:2, f2=1:2, rep=1:2))
p <- ggplot(dat, aes(x, y)) + geom_point()

p + opts(aspect.ratio=3)
save_vtest("height is 3 times width")

p + facet_wrap(~f) + opts(aspect.ratio=3)
save_vtest("height is 3 times width, 2 wrap facets")

end_vcontext()
```

The test context is started with `vcontext()`. Then you generate your ggplot objects, and save them using `save_vtest()`. The `save_vtest()` function requires you to supply a short description of the test. This description is run through a hash function, and the resulting hash is used as the filename -- the hash is where the random-looking letters and numbers come from. Each description must be unique, otherwise the filenames will be the same, and some of test image files will be overwritten.

Finally, you close the test script with `end_vcontext()`.


## Visual test functions

* `vtest()`: Runs a set of test scripts, similar to `test()` in **devtools**. The format of test scripts is described below. The test scripts generate PDF images, which should then be committed to the git repository to serve as a reference for future tests.
* `save_vtest()`: This "prints" a ggplot object to a PDF file, and records information about the test in a small database.
* `vtest_webpage()`: Generates web pages that display the results of visual tests. Because these pages only show the current output of the test scripts, they are probably not as useful as the *comparison* web pages generated by `vdiff_webpage()`.
* `vdiffstat()`: Reports what changed between a given commit (the default is HEAD, the previous commit) to another. It can also compare a commit to the (uncommitted) working tree.
* `vdiff_webpage()`: Generates web pages that display the changes between one two commits. It can also compare a commit to the (uncommitted) working tree.


# Internals

## Why PDF files?

I initially tried to use PNG files, but encountered problems with consistency. I found that there are many ways of outputting PNG files from R: using the `x11` device, the `quartz` device (on Mac only), with `cairoPNG()` from the Cairo library, and with `Cairo_png` from the cairoDevice library. The results are different between methods, and they're also inconsistent across platforms, especially with the fonts. There's a test script [here](https://gist.github.com/2096726) if you'd like to try it out.

I thought at first that PDF files would be inefficient for storage, but it turns out that they have many advantages:

* The PDF output is consistent across platforms (except for a small header that needs to be altered; see below.)
* Uncompressed PDFs are plain text documents, which means that they can be `diff`ed, and changes can be stored very efficiently in a git repository.
* The uncompressed PDFs generated by R and ggplot2 share a lot of content between different files. There is probably a lot of standard stuff in every PDF generated by R.
  * To test this, I created a new, empty repository, then added a lot of PDFs generated by this test system, totaling about 3.4 MB. After running `git gc --aggressive` to shrink the git repository as much as possible, the size of the .git/ directory was 165 KB. Clearly, git can store these files very efficiently.

It probably requires more testing to make sure the PDFs are consistent across platforms, especially on Windows. I also don't know if R's PDF engine has changed over time. If so, this is something to keep in mind.

### The PDF header

The PDFs generated by R have a header containing the creation and modification time. This is a problem because it results in a slightly different file each time you generate an image, even if you use the exact same code each time. I dealt with this by rewriting the headers to set the times to zero.


## PDF to PNG conversion

To view the files, the test system can generate web pages that display the images. Most web browsers won't display PDFs as regular images on a web page (Safari is the notable exception), so in creating the web pages, the images are converted to PNGs by default. (If you use Safari, you may choose *not* to convert the files, which saves time.)

It supports two conversion methods: `convert` from ImageMagick, and `gs` from GhostScript (this is the default). Both of these are external to R.

To convert PDF to PNG, ImageMagick actually just uses Ghostscript. I had serious problems with color consistency across platforms using `convert`. On the other hand, `gs` gave consistent colors across platforms, and was also slightly ~(10%) faster.

