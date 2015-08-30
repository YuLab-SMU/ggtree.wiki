## OutbreakTools example
This example is presented in [vignette](https://github.com/cran/OutbreakTools/blob/master/vignettes/OutbreakTools.Rnw) of `OutbreakTools`.

```r
library(OutbreakTools)
data(FluH1N1pdm2009)
attach(FluH1N1pdm2009)

x <- new("obkData", individuals = individuals, dna = FluH1N1pdm2009$dna,
      dna.individualID = samples$individualID, dna.date = samples$date,
      trees = FluH1N1pdm2009$trees)

p <- plotggphy(x, ladderize = TRUE, branch.unit = "year",
               tip.color = "location", tip.size = 3, tip.alpha = 0.75)
```
![](https://raw.githubusercontent.com/GuangchuangYu/ygc_name/master/Bioconductor/ggtree/related_pkg/OutbreakTools/example.png)

In this figure, it use `Date` as x-axis and annotate the tree with `Location`. In epidemic `time` and `location` that isolate the virus is important information and `plotggphy` is designed for viewing such information.

## reproduce using ggtree

In `ggtree`, it's very easy to reproduce such figure by adding a layer of location information.

```r
library(ggtree)
g <- ggtree(x@trees[[1]], right=T) + theme_tree2()
## convert x axis to corresponding date
g$data$x <- g$data$x * 365 + as.Date("2009-02-01")
g <- g + theme(panel.grid.major = element_line(color="grey"), 
               panel.grid.major.y=element_blank())
## attach additional information to tree view via %<+% operator 
## that was created in ggtree
loc <- data.frame(tip=tree$tip.label, location=x@individuals)
g <- g %<+% loc
g + geom_tippoint(aes(color=location), size=3, alpha=.75) + 
    theme(legend.position="right")
```
![](https://raw.githubusercontent.com/GuangchuangYu/ygc_name/master/Bioconductor/ggtree/reproduce_outbreaktools.png)