## Installing the development version alongside your regular installation of ggplot2

To install the development version of ggplot2 from GitHub without interfering with your regular installation of ggplot2:

```R
install.packages("devtools")
library(devtools)
dev_mode()
install_github("scales")
install_github("gtable")
install_github("ggplot2")
```

In each R session where you want to use this version, run:

```R
library(devtools)
dev_mode()
library(ggplot2)
```

To use your regular ggplot2 installation, just restart R.


## Replacing your regular installation of ggplot2 with the development version


If you want to *replace* your regular installation of ggplot2 with the development version, don't run `dev_mode()`:

```R
install.packages("devtools")
library(devtools)
install_github("scales")
install_github("gtable")
install_github("ggplot2")
```

Then use ggplot2 as you normally would.
