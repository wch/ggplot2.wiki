I've added an implementation of Wilkinson-style dot plots with `geom_dotplot`.

The parameters are:

* `binwidth`: width of the bins.
* `binmethod`: `dotdensity` (default), which uses the dot-density algorithm from Wilkinson (1999), or `histodot`, which uses fixed-width bins, just like a regular histogram.
* `stackratio`: vertical spacing between dots, relative to the dot diameter (default 1).
* `dotsize`: diameter of each dot, relative to the maximum bin width (for `dotdensity`) or the bin width (for `histodot`).
* `binaxis` and `binstataxis`: Which axis to bin along (default `"x"`). At this point if you want to use `"y"`, you need to set both of these parameters.
* `stackdir`: The way to stack the dots. `"up"`, `"down"`, `"center"`, `"centerwhole"`, or `"centerwholedown"`. See below for examples.
* It also supports `alpha`, `colour`, and `fill`.


There are a few weird things about it at this point:

* If stacking along the y axis (binning along x), the y range is set to a total of 1. The dots are stacked visually, which may or may not align with the y tick marks. (To see how this works, try resizing the window vertically -- the dots stay visually stacked but the y scaling changes.) If stacking along the x axis, something similar happens.
* To bin along the y axis, you need to set `binaxis="y"` and `binstataxis="y"`. I'm still trying to figure out how to collapse these into one parameter.


Other remaining issues:

* Should it be called something other than "dotplot", to distinguish it from Cleveland dot plots?
* Coord transforms don't work. At this point I don't know if they even make sense conceptually for these objects.
* With dot-density binning, dot stacks can overlap with each other, by up to 50% of the dot width. I think this is a consequence of the binning algorithm. Wilkinson also mentions a smoothing algorithm, but I haven't implemented this yet.
* Can/should the y axis be changed from "count" to something else?
* For grouped data that's stacked along y, it should be able to stack by group. pos_stack() won't work, though, so this may require some workaround. (Thanks to Dennis Murphy for pointing this out.)
* Add option to stat_bindot for dotdensity binning across all groups -- when binning with multiple groups, it can be useful for them to have bin positions determined together, especially for stacking.


# Examples



```R
# Generate data
set.seed(122)
dat <- data.frame(x=rnorm(20), y=rnorm(20))
```

## Bin along x axis

```R
# Stack vertically
dp1 <- ggplot(dat, aes(x)) + geom_rug() + scale_x_continuous(breaks=seq(-4,4,.4))
dp1 + geom_dotplot(binwidth=.4)
# Notice each dot stack is centered over a set of observations. The binning is done with
# Wilkinson's (1999) dot density algorithm. 'binwidth' sets the maximum bin width.
# The y range is set from 0 to 1, but the y axis scale actually has nothing
# to do within y positioning of the dots. The dot diameter is the same as the maximum
# bin width and they're stacked visually; if you resize the window to make it taller
# or shorter, they stay visually stacked. You could resize the window so that the dots
# align with the tick marks
```
![](dotplot/dotplot.png)


```R
# Use histodot binning
# This uses the algorithm from stat_bin: with fixed-width intervals. However, I
# couldn't directly use stat_bin because I needed to generalize the binning to work
# along x and y.
dp1 + geom_dotplot(binwidth=.4, binmethod="histodot")
```
![](dotplot/dotplot-histodot.png)


```R
# Squish together vertically with smaller stackratio
dp1 + geom_dotplot(binwidth=.4, stackratio=.8)
```
![](dotplot/dotplot-stackratio.png)


```R
# Dot diameter expanded to 1.4 * max binwidth. Stacking stays so that they're just touching
dp1 + geom_dotplot(binwidth=.4, dotsize=1.4)
```
![](dotplot/dotplot-dotsize.png)


## Stacking methods

```R
# stack up (default)
dp1 + geom_dotplot(binwidth=.4, stackdir="up")
```
![](dotplot/dotplot-stackup.png)


```R
# stack down
dp1 + geom_dotplot(binwidth=.4, stackdir="down")
```
![](dotplot/dotplot-stackdown.png)

```R
# stack center
dp1 + geom_dotplot(binwidth=.4, stackdir="center")
```
![](dotplot/dotplot-stackcenter.png)

```
# stack centerwhole - add one dot up, then one down, then one up, etc.
dp1 + geom_dotplot(binwidth=.4, stackdir="centerwhole")
```
![](dotplot/dotplot-stackcenterwhole.png)

```R
# stack centerwholedown - reverse of centerwhole
dp1 + geom_dotplot(binwidth=.4, stackdir="centerwholedown")
```
![](dotplot/dotplot-stackcenterwholedown.png)



## Bin along y axis

To bin along the y axis, you need to set `binaxis="y"` and `binstataxis="y"`. I'm trying to figure out how to collapse these into one parameter.

```R
# Y direction
dp1y <- ggplot(dat, aes(x=0, y=y)) + geom_rug() + scale_y_continuous(breaks=seq(-4,4,.4))

dp1y +  geom_dotplot(binwidth=.4, binaxis="y", binstataxis="y", stackdir="center")
```
![](dotplot/dotplot-y-center.png)


```R
# Y direction, stack centerwhole
dp1y +  geom_dotplot(binwidth=.4, binaxis="y", binstataxis="y", stackdir="centerwhole")
```
![](dotplot/dotplot-y-centerwhole.png)


## Grouped data

```R
# New data with x and g as factors
dat2 <- data.frame(x=LETTERS[1:3], y=rnorm(90), g=LETTERS[1:2])
```


```R
# Plot with groups on x axis
dp2 <- ggplot(dat2, aes(x=x, y=y)) + scale_y_continuous(breaks=seq(-4,4,.4))

dp2 + geom_dotplot(binwidth=.25, binaxis="y", binstataxis="y", stackdir="centerwhole")

```
![](dotplot/dotplot-y-groupx.png)


```R
# Groups on x axis with violins (also smaller bin size)
dp2 + geom_violin() + 
  geom_dotplot(binwidth=.15, position="dodge",
               binaxis="y", binstataxis="y", stackdir="center")
```
![](dotplot/dotplot-y-groupx-violin.png)


```R
# With boxplots and violins, but violin width scaled relative to each other
dp2 + geom_violin(fullwidth=FALSE) + 
  geom_boxplot(position="dodge", width=.2, outlier.size=0) +
  geom_dotplot(alpha=.3, binwidth=.15, position="dodge",
               binaxis="y", binstataxis="y", stackdir="center")
```
![](dotplot/dotplot-y-groupx-violin-boxplot.png)

```R
# Dodging, mapping "x" to fill instead of x
ggplot(dat2, aes(x="foo", y=y, fill=x)) + scale_y_continuous(breaks=seq(-4,4,.4)) +
  geom_dotplot(binwidth=.25, alpha=.4, position="dodge",
               binaxis="y", binstataxis="y", stackdir="center")
```
![](dotplot/dotplot-y-groupdodge.png)


```R
# grouping on x and g, dodging
ggplot(dat2, aes(x=x, y=y, fill=g)) + scale_y_continuous(breaks=seq(-4,4,.4)) +
  geom_dotplot(binwidth=.2, alpha=.2, position="dodge",
               binaxis="y", binstataxis="y", stackdir="center")
# These clusters don't have an "real" x width, so dodging is a bit weird. In this case
# the clusters are too close together, but if you just make the window wider, the clusters
# will move apart (within each cluster the dots will stay together).
```
![](dotplot/dotplot-groupx-groupdodge.png)
