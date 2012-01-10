To install Hadley's master branch from GitHub, without interfering with your regular installation of ggplot2:

```R
install.packages("devtools")
library(devtools)
dev_mode()
install_github("ggplot2", "hadley", "master")
```

To install my experimental development branch instead:

```R
install_github("ggplot2", "wch", "experimental")
```


In each R session where you want to use this version, run:

```R
library(devtools)
dev_mode()
library(ggplot2)
```

To use your regular ggplot2 installation, just restart R.

