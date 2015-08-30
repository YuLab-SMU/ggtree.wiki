The innovation of `ggtree` including 

+ parsing data from several evolution software.
    * not only for visualization in `ggtree`, but also bring these data to `R` user for further analysis (e.g. summation, visualization)
+ viewing and annotating phylogenetic tree programmatically in `R`.
+ support grammar of graphics implemented in `ggplot2`. 

see [user comments](https://github.com/GuangchuangYu/ggtree/wiki/user-comments).

It's differ from other tree viewers which contain pre-defined specific cases of tree view. `ggtree` doesn't define how annotation should be presented. Users have no restriction of presenting data in their favorite way and complex tree view can be achieved via multiple layers of annotation.

The grammar is extended from `ggplot2` which has been widely used in [biomedince and ecology](https://github.com/hadley/ggplot2/wiki/Publication-list). Many researchers in this field already familiar with the grammar.

There are several packages that implemented tree viewer using `ggplot2`, including [ggphylo](https://github.com/gjuggler/ggphylo), [OutbreakTools](http://cran.fhcrc.org/web/packages/OutbreakTools/index.html) and [phyloseq](http://bioconductor.org/packages/release/bioc/html/phyloseq.html).

Using `ggplot2` can't guarantee that the grammar of graphics is supported. Among these packages, only `ggtree` supports grammar of graphics, while others only implemented tree viewer for specific need. 

## ggphylo
![](https://raw.githubusercontent.com/GuangchuangYu/ygc_name/master/Bioconductor/ggtree/related_pkg/ggphylo/Screenshot%202015-08-05%2011.47.36.png)
This package is designed for viewing phylogenetic tree with alignment.
It stopped updating since 2012 and the alignment part is not yet implemented.
![](https://raw.githubusercontent.com/GuangchuangYu/ygc_name/master/Bioconductor/ggtree/related_pkg/ggphylo/Screenshot%202015-08-05%2013.41.25.png)

> PS. Viewing phylogenetic tree with alignment is supported in `ggtree`.

![](https://raw.githubusercontent.com/GuangchuangYu/ygc_name/master/Bioconductor/ggtree/related_pkg/ggphylo/Screenshot%202015-08-05%2013.28.46.png)

For the tree viewer, it mimic the function call of `plot.phylo` defined in `ape`. The [ggphylo](https://github.com/gjuggler/ggphylo/blob/master/R/tree.plot.r) function is complex and how to view a tree is pre-defined with parameter to control it's behavior. 

As showed in the screenshot, it created several `data.frame` and the tree was draw by `q <- ggplot(lines.df)`. `ggphylo` parses a tree as a collection of lines which is meaningless (information only related to taxa).

## OutbreakTools
![](https://raw.githubusercontent.com/GuangchuangYu/ygc_name/master/Bioconductor/ggtree/related_pkg/OutbreakTools/Screenshot%202015-08-05%2011.39.41.png)

[OutbreakTools](https://github.com/cran/OutbreakTools) is designed for disease outbreak analysis and viewing phylogenetic tree is not their major focus.

![](https://raw.githubusercontent.com/GuangchuangYu/ygc_name/master/Bioconductor/ggtree/related_pkg/OutbreakTools/Screenshot%202015-08-30%2018.41.00.png)

The tree view function `plotggphy` is only applicable to `obkData` class defined within this package.

![](https://raw.githubusercontent.com/GuangchuangYu/ygc_name/master/Bioconductor/ggtree/related_pkg/OutbreakTools/Screenshot%202015-08-05%2014.11.27.png)

As showed in the screenshot, it has similar design as in `ggphylo` that creates several `data.frame` and draws the tree via `p <- ggplot(data=df.edge)`. It also parse a tree as a collection of lines.

## phyloseq
![](https://raw.githubusercontent.com/GuangchuangYu/ygc_name/master/Bioconductor/ggtree/related_pkg/phyloseq/Screenshot%202015-08-05%2014.18.33.png)

[phyloseq](https://github.com/joey711/phyloseq) is designed for viewing microbiome census data. 
![](https://raw.githubusercontent.com/GuangchuangYu/ygc_name/master/Bioconductor/ggtree/related_pkg/phyloseq/Screenshot%202015-08-30%2018.34.28.png)

The tree viewer defined in `phyloseq` only applied to `phyloseq` class. It can be used to view tree parsed by `newick` file.

Internally, it called `ape` to calculate edge positions.
![](https://raw.githubusercontent.com/GuangchuangYu/ygc_name/master/Bioconductor/ggtree/related_pkg/phyloseq/Screenshot%202015-08-05%2014.46.20.png)

It draw horizontal lines followed by vertical lines.
![](https://raw.githubusercontent.com/GuangchuangYu/ygc_name/master/Bioconductor/ggtree/related_pkg/phyloseq/Screenshot%202015-08-05%2014.49.09.png)

## Common drawbacks 
1. designed for specific need
   + ggphylo for alignment (not implemented yet)
   + OutbreakTools for outbreak data
   + phyloseq for microbiome census data 
2. not applicable for widely use tree file format
   + plotggphy in OutbreakTools assumes input as an instance of obkData
   + plot_tree in phyloseq assumes input as an instance of phyloseq
3. not extensible
   + tree is draw by lines, but information is related to taxa (nodes & tips)
   + data was separated in different data.frame/data.table, make it impossible for user to further modify the tree

## Grammar of Graphics

>Using `ggplot2` can't guarantee that the grammar of graphics is supported. Among these packages, only `ggtree` supports grammar of graphics, while others only implemented tree viewer for specific need. 


As I mentioned in the beginning, only `ggtree` supports grammar of graphics.

