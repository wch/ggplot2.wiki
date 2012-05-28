# New theme system

This is a description of the changes for the new ggplot2 theming system, to be in version 0.9.2.
It shouldn't break any code from the previous versions of ggplot2, but it adds some new features, and makes some things easier.


## Renamed `theme_xx` functions

The functions `theme_text`, `theme_rect`, `theme_line`, and `theme_segment` have been renamed to `element_xx`.
These new names are less confusing than the old ones -- these are theme *elements* as opposed to *themes*, like `theme_grey()`.

The `theme_xx` functions still work, but they now print deprecation messages.


## Theme objects are simple nested lists

Theme objects are now simple nested lists.
Previously, a theme (such as the one returned by `theme_grey()`) was a list of mostly functions, which return grobs.
Functions like `theme_rect()` would return functions which returned grobs.

Now a theme is a list of lists.
`element_rect()` returns a list (of class `element_rect`), instead of a function that returns a grob.


## Inheritance

The theme system supports inheritance.
That is, theme elements can inherit properties from other theme elements.
For example, `axis.title.x` and `axis.title.y` inherit their properties from `axis.title`, which in tun inherits properties from `text`.
If for `axis.title.x`, you set just the size with:


```R
opts(axis.title.x = element_text(size = 8))
```

Then `axis.title.x` will inherit all the other properties (family, face, colour, etc) but `size` will be set to 8.

Some elements are never used directly, but are *only* used for inheritance.
Examples include `text` and the `axis.title`.

All of the elements with text inherit from `text`, directly or indirectly.
Here is a graph of the inheritance structure, generated with igraph:

![Element inheritance graph](New-theme-system/element_graph.png)

Multiple inheritance is also supported by this system but it's not actually used for any existing elements.


## Relative sizing

Relative sizing is specified with `rel()`.
For example, `axis.text` inherits from `text`, and this would make `axis.text` have a font size that is half the size of `text`.

```
opts(axis.text = element_text(size=rel(0.5)))
```

It would also directly inherit all other properties, like `family` and `colour`.


## Modifying a theme

You can still use `opts()` to modify theme settings for a particular graph.

To modify a theme *object*, you can do something like the following:

```R
mytheme <- theme_grey()

mytheme$text <- element_text(family="Times", face="plain", colour="red", 
  size=16, hjust=0.5, vjust=0.5, angle=0, lineheight=0.9)
```

This is actually how `theme_bw()` is [now defined](https://github.com/wch/ggplot2/blob/newtheme/R/theme-defaults.r).
Notice that, for a top-level element like `text`, it's necessary to specify all the properties.


Another way to modify a theme is to change the nested list items directly, but I'm not sure this is a good way to do it in the long term.
For example, this would have the same effect as above:

```R
mytheme <- theme_grey()

mytheme$text$family <- "Times"
mytheme$text$colour <-"red"
mytheme$text$size   <- 16
```

I would like to have a better system for modifying parts of an element, but it's not obvious to me at this point how to do that.


## Independent control over x and y elements

It's now possible to independently control the x and y components of following:

* `panel.grid.major.x` and `.y`
* `panel.grid.minor.x` and `.y`
* `axis.ticks.x` and `.y`
* `axis.ticks.length.x` and `.y`

You don't have to set the x and y versions independently.
For example, `panel.grid.major.x` inherits from `panel.grid.major`, and so if you the .x version is not specified, it simply inherits all properties from `panel.grid.major`.

Now it is possible to disable just horizontal or just vertical grid lines.
For example:

```R
# Remove horizontal grid lines
qplot(1:5, 1:5) +
  opts(panel.grid.major.y = element_blank(),
       panel.grid.minor.y = element_blank())
```


# Notes

## Element graph

This is the code that generates the element inheritance graph.

```R
build_element_graph <- function(tree) {
  require(igraph)

  inheritdf <- function(name, item) {
    if (length(item$inherits) != 0)
      data.frame(child = name, parent = item$inherits)
    else
      data.frame()
  }

  edges <- rbind.fill(mapply(inheritdf, names(tree), tree))

  # Explicitly add vertices (since not all are in edge list)
  vertices <- data.frame(name = names(tree))
  graph.data.frame(edges, vertices = vertices)
}

g <- build_element_graph(.element_tree)
V(g)$label <- V(g)$name

png('element_graph.png', width=700, height=600)
set.seed(323)
par(mar=c(0,0,0,0)) # Remove unnecessary margins
plot(g, layout=layout.fruchterman.reingold, vertex.size=4, vertex.label.dist=.4)
dev.off()
```
