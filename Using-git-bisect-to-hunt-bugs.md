Note: This is now out of date (as of March 2012), and needs to be updated for the `bisectr` package that I'm writing.


Suppose you're running the latest version of ggplot2 and it's doing something wrong, but you know it worked with the previous release version, 0.8.9. To help find the commit that introduced the bug, you can use git bisect.

Here's a rough explanation of how it works. In between version 0.8.9 and the current development version, there have been hundreds of commits, each making a small change to the source code of ggplot2. Bugs are (usually) traceable to a single commit: before that commit, it works, and after that commit, it doesn't. Knowing which commit introduced the bug helps to fix it, since it greatly reduces the search space -- if the commit changed 10 lines of code, you know that the bug has something to do with those 10 lines.

Git bisect does a binary search on the commits. If you know that the current version is __bad__ and that 0.8.9 is __good__, then it picks a commit halfway. You test if it works, and if it does, then you mark the commit good; if not, you mark it bad. If there are 500 commits to search through, you can find the bad commit in about 8 or 9 tests.


Here's an example of how to run it:

```bash
git bisect start
git checkout master

# Now run a test in R
# ...
# Suppose it's BAD. Mark it:
git bisect bad


# Now I want to make sure it worked in 0.8.9
git checkout remotes/origin/0.8.9

# Run a test in R
# ...
# Suppose it's GOOD. Mark it:
git bisect good
```

Except for the first one, each time we mark a commit with `git bisect good` (or `bad`), it will automatically check out a commit halfway in between the _latest_ good commit and _earliest_ bad commit. We just have to keep testing and marking good or bad. Eventually it will find the first bad commit and print out the SHA1 identifier.

At the end, git will still be in bisect mode. To get it back to normal, run:

```bash
git bisect reset
```

### Skipping commits

Sometimes a commit is untestable. For example, there are some commits where the ggplot2 library can't even be loaded. Since you can't test whether or not this commit was the one that introduced the bug, you should tell git to __skip__ the commit.

```bash
git bisect skip
```

### Visualizing

You can look at the git commit tree and see which commits are marked good and bad. After starting the bisect and marking a good and a bad commit, run this:

```bash
git bisect visualize &
```
As the bisect progresses, you will need to refresh the window by pressing F5.

Or if you have another git visualization tool, it should also be able to show which commits are marked good and bad.


## Automating tests with a script

It is possible to have git bisect automatically run tests with `git bisect run`, if you have a testing script for it.

Here's an example. There was a bug where setting `breaks=NA` in `scale_x_continuous` caused ggplot to throw an error. In other words, these were the test criteria:

* If the test throws an error: BAD
* Otherwise: GOOD 

At the time that this bug was found, commit `bb3ee4` was the head of the master branch, and it contained the bug. Additionally, it was known that the 0.8.9 release did _not_ have the bug.

We'll set up the bisect with the known bad (`bb3ee4`) and good (release 0.8.9) commits. (Typically, the known bad commit is just `master`, but for this example we specify a specific commit.) We also should have created the mytest.r script before running this (see below for the script).

```bash
git bisect reset
# Normally use 'master' instead of 'bb3ee4'
git bisect start bb3ee4 remotes/origin/ggplot-0.8.9

# Make sure script is executable
chmod +x mytest.r
# Run the tests
git bisect run mytest.r
```

It'll run the tests, marking commits good and bad, then at the end it will report the commit that introduced the bug:

```
6559901bff1b287b3d34c60a75295c992eb79430 is the first bad commit
```

We can view what changes happened in that commit:

```bash
git diff 655990 655990^
```

### Example test script

This is the test script ([download](https://raw.github.com/gist/1715140/9e0744a5e88701ed437c3603e6d7561e29987c4b/mytest.r)). To run the example above, it should be saved in a file called `mytest.r`, in your ggplot2 directory.

Sometimes loading the library with `load('.')` threw an error. Since these cases couldn't be properly tested, the script marked these commits as SKIP. So the full set of criteria are:

* If loading library throws error: SKIP
* If the test throws an error: BAD
* Otherwise: GOOD 

```R
#!/usr/bin/Rscript

cat("\n===== Running test script ======\n")

# =========================================
# Functions for marking commit good/bad/skip
# =========================================
markCommitGood <- function() {
  cat("Returning code: good (0)\n\n")
  quit(status = 0)
}
markCommitBad <- function() {
    cat("Returning code: bad (1)\n\n")
    quit(status = 1)
}
markCommitSkip <- function() {
    cat("Returning code: skip (125)\n\n")
    quit(status = 125)
}

markCommitInteractive <- function () {
  while (1) {
    cat("Mark this commit [g]ood, [b]ad, or [s]kip? ") 
    response <- scan("stdin", what = character(), n = 1, quiet = TRUE) 
    
    if (identical(tolower(response), "g")) {
      markCommitGood()
    } else if (identical(tolower(response), "b")) {
      markCommitBad()
    } else if (identical(tolower(response), "s")) {
      markCommitSkip()
    } else {
      cat(sprintf("Unknown response: '%s'\n", response))
    }
  }
}


# =========================================
# Tests go here
# =========================================

cat("\n  Loading libraries...\n")
# If error caught here, skip this commit
tryCatch({
  library(devtools)
  dev_mode(TRUE)
  library(reshape2)
  load_all('.')
}, error = function(e) {
  print(e)
  cat("Error loading libraries\n")

  # If error thrown, skip this commit
  markCommitSkip()
})


cat("\n  Running test...\n")
# Run the actual test code
# If error here, skip this commit
tryCatch({
  dat <- data.frame(x=1:3, y=1:3)
  
  # Bad: Throws error when breaks=NA
  p <- ggplot(dat, aes(x=x, y=y)) + geom_point() +
        scale_x_continuous(breaks=NA)    
  x11()
  print(p)
  
  # If it reaches this point, then it successfully printed. Mark as Good
  markCommitGood()
  
}, error = function(e) {
  print(e)
  cat("Error running test\n")

  # If error thrown, mark this commit bad
  markCommitBad()
})


# =========================================
# If automatic report didn't happen, get interactive response
# =========================================
markCommitInteractive()
```

### Customizing a test script

The test script above can be used as a template for any other tests for ggplot2. You simply need to change the second `tryCatch()` block, which runs the test. (You should leave first `tryCatch()` block unchanged.)

In the example above, these are the criteria:

* If loading library throws error: SKIP
* If the test throws an error: BAD
* Otherwise: GOOD


Your criteria may be different, and may require visual inspection. For example, there was another bug where the legend included `NA`'s. This couldn't be fully automatically tested, but you could use a script to set up a visual-inspection test, where your eyeballs and brain are part of the algorithm for deciding whether a commit is good or bad:

* If loading library throws error: SKIP
* If the test throws an error: SKIP
* Otherwise, visually inspect.
    * If you see an NA in the legend, report BAD
    * If you don't see an NA in the legend, report GOOD

To try this out, edit mytest.r and replace the second `tryCatch()` block with this code:

```r
# If error here, skip this commit
# Otherwise, visually inspect and give manual response
tryCatch({

  dat <- data.frame(x=LETTERS[1:5], y=1, z=(1:5)/4)
  
  # Bad: Show's NA at high and low end of legend
  p <- ggplot(dat, aes(x=x, y=y, fill=z)) + geom_bar()

  # Need to manually open x11 window because we're in a script
  x11()
  print(p)

}, error = function(e) {
  print(e)
  cat("Error running test\n")

  # If error thrown, skip this commit
  markCommitSkip()
})

```


Here's how to run the test, starting with a known bad commit (`fd6b67`) and good commit (release 0.8.9).

```bash
git bisect reset
git bisect start fd6b67 remotes/origin/ggplot-0.8.9
git bisect run mytest.r
```

In each iteration of the bisect, it'll open an x11 window and print the ggplot object for you to inspect. It will ask:

```text
Mark this commit [g]ood, [b]ad, or [s]kip? 
```

If it shows the problem (`NA`'s in the legend), mark it __bad__. If not, mark it __good__. Eventually you will find the first bad commit.

As it turns out, this bug was introduced by the same commit as the other bug, `655990`.


## Other notes

There are some limitations to finding bugs this way. 

* Some errors have to do with the NAMESPACE file, and since `load_all('.')` doesn't use namespaces, the bisect won't work properly. You would have to install and load the package for each commit.

* Large merges can make it hard to find the true source of a bug. Imagine a case where a side branch has many changes, and the main branch has many changes. They may work fine independently, but when they're merged, it's possible for the interaction of changes to cause the bug. This can be avoided by keeping a more linear history, for example by rebasing branches on top of the latest head before merging them.

* This document may need modification for running on Windows.
