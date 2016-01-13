```r
set.seed(1)
tr = rtree(30)
p = ggtree(tr, ladderize=F) + geom_tiplab() + ggtitle("ggtree")
edge=data.frame(tr$edge, edge_num=1:nrow(tr$edge))
colnames(edge)=c("parent", "node", "edge_num")
p %<+% edge + geom_label(aes(x=branch, label=edge_num))

## open new windows in OSX
## if Windows, using windows()
## if Linux, using X11()
quartz()

plot(tr, main="ape")
edgelabels()
```

![screenshot 2016-01-13 10 05 51](https://cloud.githubusercontent.com/assets/626539/12283009/e5870c1c-b9dd-11e5-9de5-52d88b555270.png)



