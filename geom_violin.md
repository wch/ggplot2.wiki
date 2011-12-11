I've added a new geom for violin plots. Here are some examples.

```R
# Generate some data
set.seed(111)
dat <- data.frame(x=LETTERS[1:3], y=round(rnorm(90),2))
```

```R
# Basic
ggplot(dat, aes(x=x, y=y)) + geom_violin()
```
![](violin/violin.png)

```R
# Scale width proportionally
ggplot(dat, aes(x=x, y=y)) + geom_violin(fullwidth=FALSE)
```
![](violin/violin-nofullwidth.png)

```R
# Narrower, with points overlaid
ggplot(dat, aes(x=x, y=y)) + geom_violin(width=.5) + geom_point(shape=21)
```
![](violin/violin-points.png)

```R
# Scale width proportionally, with dotplot
ggplot(dat, aes(x=x, y=y)) + geom_violin(fullwidth=FALSE) +
  geom_dotplot(binwidth=.2, binaxis="y", binstataxis="y", stackdir="center")
```
![](violin/violin-dotplot.png)

```R
# Narrower with tails and points
ggplot(dat, aes(x=x, y=y)) + geom_violin(width=.5, trim=FALSE) + geom_point(shape=21)
```
![](violin/violin-tails.png)

```R
# With tails, with smaller bandwidth using adjust
ggplot(dat, aes(x=x, y=y)) + geom_violin(adjust=.3, trim=FALSE) + geom_point(shape=21)
```
![](violin/violin-bandwidth.png)


```R
# Dodging
ggplot(dat, aes(x="foo", y=y, fill=x)) + geom_violin()
```
![](violin/violin-dodge.png)

```R
# Scale width proportionally and dodge
ggplot(dat, aes(x="foo", y=y, fill=x)) + geom_violin(fullwidth=FALSE)
```
![](violin/violin-dodge-nofullwidth.png)

```R
# With box plot
ggplot(dat, aes(x=x, y=y)) + geom_violin(width=.5) + 
  geom_boxplot(width=.1, outlier.size=0, fill="grey50") +
  stat_summary(fun.y=median, geom="point", fill="white", shape=21, size=4)
```
![](violin/violin-boxplot.png)

```R
# Dodging with boxplot overlay
ggplot(dat, aes(x="foo", fill=x, y=y)) + geom_violin() +
  geom_boxplot(width=.1, outlier.size=0, fill="grey50", position=position_dodge(.9)) +
  stat_summary(fun.y=median, geom="point", fill="white", shape=21, size=4, position=position_dodge(.9))
```
![](violin/violin-dodge-boxplot.png)


```R
# Median (black) and mean (red) points
ggplot(dat, aes(x=x, y=y)) + geom_violin() +
  stat_summary(fun.y=median, geom="point", fill="black", shape=21, size=5) + 
  stat_summary(fun.y=mean, geom="point", fill="red", shape=23, size=3)
```
![](violin/violin-median-mean.png)
