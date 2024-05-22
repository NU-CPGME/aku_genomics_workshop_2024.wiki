**May 2024**

_Egon A. Ozer, MD PhD_ (e-ozer@northwestern.edu)  
_Ramon Lorenzo-Redondo, Ph.D._ (ramon.lorenzo@northwestern.edu)


## R Basics

We will test data representation with the mpg data frame found in
ggplot2 (aka ggplot2::mpg). A data frame is a rectangular collection of
variables (in the columns) and observations (in the rows).

mpg contains observations collected by the US Environmental Protection
Agency on 38 models of car.

``` r
list.of.packages <- c("tidyverse", "ggsci","ggtree","ggtreeExtra","treeio",
                      "ape","RColorBrewer","lubridate","ggpubr")
new.packages <- list.of.packages[!(list.of.packages %in% installed.packages()[,"Package"])]
if(length(new.packages)) install.packages(new.packages)
```

``` r
library(tidyverse)
```

    ## Warning: package 'tidyverse' was built under R version 4.1.2

    ## Warning: package 'tibble' was built under R version 4.1.2

    ## Warning: package 'forcats' was built under R version 4.1.2

    ## ── Attaching core tidyverse packages ──────────────────────── tidyverse 2.0.0 ──
    ## ✔ dplyr     1.1.4     ✔ readr     2.1.5
    ## ✔ forcats   1.0.0     ✔ stringr   1.5.1
    ## ✔ ggplot2   3.5.1     ✔ tibble    3.2.1
    ## ✔ lubridate 1.9.3     ✔ tidyr     1.3.1
    ## ✔ purrr     1.0.2     
    ## ── Conflicts ────────────────────────────────────────── tidyverse_conflicts() ──
    ## ✖ dplyr::filter() masks stats::filter()
    ## ✖ dplyr::lag()    masks stats::lag()
    ## ℹ Use the conflicted package (<http://conflicted.r-lib.org/>) to force all conflicts to become errors

``` r
library(ggsci)
```

    ## Warning: package 'ggsci' was built under R version 4.1.2

### View mpg data frame
``` r
mpg
```

    ## # A tibble: 234 × 11
    ##    manufacturer model      displ  year   cyl trans drv     cty   hwy fl    class
    ##    <chr>        <chr>      <dbl> <int> <int> <chr> <chr> <int> <int> <chr> <chr>
    ##  1 audi         a4           1.8  1999     4 auto… f        18    29 p     comp…
    ##  2 audi         a4           1.8  1999     4 manu… f        21    29 p     comp…
    ##  3 audi         a4           2    2008     4 manu… f        20    31 p     comp…
    ##  4 audi         a4           2    2008     4 auto… f        21    30 p     comp…
    ##  5 audi         a4           2.8  1999     6 auto… f        16    26 p     comp…
    ##  6 audi         a4           2.8  1999     6 manu… f        18    26 p     comp…
    ##  7 audi         a4           3.1  2008     6 auto… f        18    27 p     comp…
    ##  8 audi         a4 quattro   1.8  1999     4 manu… 4        18    26 p     comp…
    ##  9 audi         a4 quattro   1.8  1999     4 auto… 4        16    25 p     comp…
    ## 10 audi         a4 quattro   2    2008     4 manu… 4        20    28 p     comp…
    ## # ℹ 224 more rows

``` r
summary(mpg)
```

    ##  manufacturer          model               displ            year     
    ##  Length:234         Length:234         Min.   :1.600   Min.   :1999  
    ##  Class :character   Class :character   1st Qu.:2.400   1st Qu.:1999  
    ##  Mode  :character   Mode  :character   Median :3.300   Median :2004  
    ##                                        Mean   :3.472   Mean   :2004  
    ##                                        3rd Qu.:4.600   3rd Qu.:2008  
    ##                                        Max.   :7.000   Max.   :2008  
    ##       cyl           trans               drv                 cty       
    ##  Min.   :4.000   Length:234         Length:234         Min.   : 9.00  
    ##  1st Qu.:4.000   Class :character   Class :character   1st Qu.:14.00  
    ##  Median :6.000   Mode  :character   Mode  :character   Median :17.00  
    ##  Mean   :5.889                                         Mean   :16.86  
    ##  3rd Qu.:8.000                                         3rd Qu.:19.00  
    ##  Max.   :8.000                                         Max.   :35.00  
    ##       hwy             fl               class          
    ##  Min.   :12.00   Length:234         Length:234        
    ##  1st Qu.:18.00   Class :character   Class :character  
    ##  Median :24.00   Mode  :character   Mode  :character  
    ##  Mean   :23.44                                        
    ##  3rd Qu.:27.00                                        
    ##  Max.   :44.00

``` r
colnames(mpg)
```

    ##  [1] "manufacturer" "model"        "displ"        "year"         "cyl"         
    ##  [6] "trans"        "drv"          "cty"          "hwy"          "fl"          
    ## [11] "class"

## Basic Data transformation

As datasets normally do not come in the format we need for analysis, R allows us to modify, transform, add new data among many other options. Here we will explore a few

Using dplyr we can generate pipelines with `%>%` that allow us to perform various consecutive tasks with one command

### Filtering 

``` r
mpg_new<-mpg%>%filter(year>2006)
dim(mpg_new)
```

    ## [1] 117  11

``` r
summary(mpg_new$year)
```

    ##    Min. 1st Qu.  Median    Mean 3rd Qu.    Max. 
    ##    2008    2008    2008    2008    2008    2008

### Select columns, summarize and reshape

``` r
mpg_1<-mpg%>%dplyr::select(model,cty)%>%
  summarise(Mean_cty = dplyr::n(), .by = c(model))%>%
  pivot_wider(names_from = model, values_from = Mean_cty)
```

## Basic Data representation

``` r
ggplot(data = mpg) + 
  geom_point(mapping = aes(x = displ, y = hwy))
```

![](AKU_Rbasics_files/figure-gfm/Basic%20representation-1.png)<!-- -->

We can represent class by color:

``` r
ggplot(data = mpg) + 
  geom_point(mapping = aes(x = displ, y = hwy, color = class))
```

![](AKU_Rbasics_files/figure-gfm/Basic%20representation-2.png)<!-- -->

We can improve colors by using libraries such as ggpubr:

``` r
ggplot(data = mpg) + 
  geom_point(mapping = aes(x = displ, y = hwy, color = class))+
  scale_color_aaas()
```

![](AKU_Rbasics_files/figure-gfm/Basic%20representation-3.png)<!-- -->

We can also represent class by size:

``` r
ggplot(data = mpg) + 
  geom_point(mapping = aes(x = displ, y = hwy, size = class))
```

    ## Warning: Using size for a discrete variable is not advised.

![](AKU_Rbasics_files/figure-gfm/Basic%20representation-4.png)<!-- -->

Or by shade:

``` r
ggplot(data = mpg) + 
  geom_point(mapping = aes(x = displ, y = hwy, alpha = class))
```

    ## Warning: Using alpha for a discrete variable is not advised.

![](AKU_Rbasics_files/figure-gfm/Basic%20representation-5.png)<!-- -->

Or by shape: 

``` r
ggplot(data = mpg) + 
  geom_point(mapping = aes(x = displ, y = hwy, shape = class))
```

    ## Warning: The shape palette can deal with a maximum of 6 discrete values because more
    ## than 6 becomes difficult to discriminate
    ## ℹ you have requested 7 values. Consider specifying shapes manually if you need
    ##   that many have them.

    ## Warning: Removed 62 rows containing missing values or values outside the scale range
    ## (`geom_point()`).

![](AKU_Rbasics_files/figure-gfm/Basic%20representation-6.png)<!-- -->

We can also set the aesthetic properties of our geom manually:

``` r
ggplot(data = mpg) + 
  geom_point(mapping = aes(x = displ, y = hwy), color = "blue")
```

![](AKU_Rbasics_files/figure-gfm/Basic%20representation-7.png)<!-- -->

We can split using facets:

``` r
ggplot(data = mpg) + 
  geom_point(mapping = aes(x = displ, y = hwy)) + 
  facet_wrap(~ class, nrow = 2)
```

![](AKU_Rbasics_files/figure-gfm/Basic%20representation-8.png)<!-- -->

``` r
ggplot(data = mpg) + 
  geom_point(mapping = aes(x = displ, y = hwy)) + 
  facet_grid(drv ~ cyl)
```

![](AKU_Rbasics_files/figure-gfm/Basic%20representation-9.png)<!-- -->

### Geometric objects

A geom is the geometrical object that a plot uses to represent data.


People often describe plots by the type of geom that the plot uses.

``` r
ggplot(data = mpg, mapping = aes(x = displ, y = hwy)) + 
  geom_point(mapping = aes(color = class)) + 
  geom_smooth()
```

    ## `geom_smooth()` using method = 'loess' and formula = 'y ~ x'

![](AKU_Rbasics_files/figure-gfm/geometric%20objects-1.png)<!-- -->

Add statistical transformations:

``` r
ggplot(data = mpg) + 
  geom_bar(mapping = aes(x = class))
```

![](AKU_Rbasics_files/figure-gfm/geometric%20objects-2.png)<!-- -->

``` r
ggplot(data = mpg) + 
  geom_bar(mapping = aes(x = class, y = after_stat(prop), group = 1))
```

![](AKU_Rbasics_files/figure-gfm/geometric%20objects-3.png)<!-- -->

We can also change position:

``` r
ggplot(data = mpg) + 
  geom_bar(mapping = aes(x = class, fill = trans), position = "dodge")
```

![](AKU_Rbasics_files/figure-gfm/geometric%20objects-4.png)<!-- -->

### Now that we have been introduced to R, let’s work with our SARS-CoV-2 metadata

We will analyze the spatio-temporal distribution of our sequences. 

``` r
#Packages

library("treeio")

```

    ## Warning: package 'treeio' was built under R version 4.1.2

    ## Registered S3 methods overwritten by 'treeio':
    ##   method              from    
    ##   MRCA.phylo          tidytree
    ##   MRCA.treedata       tidytree
    ##   Nnode.treedata      tidytree
    ##   Ntip.treedata       tidytree
    ##   ancestor.phylo      tidytree
    ##   ancestor.treedata   tidytree
    ##   child.phylo         tidytree
    ##   child.treedata      tidytree
    ##   full_join.phylo     tidytree
    ##   full_join.treedata  tidytree
    ##   groupClade.phylo    tidytree
    ##   groupClade.treedata tidytree
    ##   groupOTU.phylo      tidytree
    ##   groupOTU.treedata   tidytree
    ##   is.rooted.treedata  tidytree
    ##   nodeid.phylo        tidytree
    ##   nodeid.treedata     tidytree
    ##   nodelab.phylo       tidytree
    ##   nodelab.treedata    tidytree
    ##   offspring.phylo     tidytree
    ##   offspring.treedata  tidytree
    ##   parent.phylo        tidytree
    ##   parent.treedata     tidytree
    ##   root.treedata       tidytree
    ##   rootnode.phylo      tidytree
    ##   sibling.phylo       tidytree

    ## treeio v1.18.1  For help: https://yulab-smu.top/treedata-book/
    ## 
    ## If you use treeio in published research, please cite:
    ## 
    ## LG Wang, TTY Lam, S Xu, Z Dai, L Zhou, T Feng, P Guo, CW Dunn, BR Jones, T Bradley, H Zhu, Y Guan, Y Jiang, G Yu. treeio: an R package for phylogenetic tree input and output with richly annotated and associated data. Molecular Biology and Evolution 2020, 37(2):599-603. doi: 10.1093/molbev/msz240

``` r
library("ggtree")
```

    ## Warning: package 'ggtree' was built under R version 4.1.2

    ## Registered S3 method overwritten by 'ggtree':
    ##   method      from 
    ##   identify.gg ggfun

    ## ggtree v3.2.1  For help: https://yulab-smu.top/treedata-book/
    ## 
    ## If you use ggtree in published research, please cite the most appropriate paper(s):
    ## 
    ## 1. Guangchuang Yu. Using ggtree to visualize data on tree-like structures. Current Protocols in Bioinformatics. 2020, 69:e96. doi:10.1002/cpbi.96
    ## 2. Guangchuang Yu, Tommy Tsan-Yuk Lam, Huachen Zhu, Yi Guan. Two methods for mapping and visualizing associated data on phylogeny using ggtree. Molecular Biology and Evolution. 2018, 35(12):3041-3043. doi:10.1093/molbev/msy194
    ## 3. Guangchuang Yu, David Smith, Huachen Zhu, Yi Guan, Tommy Tsan-Yuk Lam. ggtree: an R package for visualization and annotation of phylogenetic trees with their covariates and other associated data. Methods in Ecology and Evolution. 2017, 8(1):28-36. doi:10.1111/2041-210X.12628

    ## 
    ## Attaching package: 'ggtree'

    ## The following object is masked from 'package:tidyr':
    ## 
    ##     expand

``` r
library("ape")
```

    ## Warning: package 'ape' was built under R version 4.1.2

    ## 
    ## Attaching package: 'ape'

    ## The following object is masked from 'package:ggtree':
    ## 
    ##     rotate

    ## The following object is masked from 'package:treeio':
    ## 
    ##     drop.tip

    ## The following object is masked from 'package:dplyr':
    ## 
    ##     where

``` r
library(ggtreeExtra)
```

    ## Warning: package 'ggtreeExtra' was built under R version 4.1.2

    ## ggtreeExtra v1.4.2 For help: https://yulab-smu.top/treedata-book/
    ## 
    ## If you use the ggtree package suite in published research, please cite
    ## the appropriate paper(s):
    ## 
    ## S Xu, Z Dai, P Guo, X Fu, S Liu, L Zhou, W Tang, T Feng, M Chen, L
    ## Zhan, T Wu, E Hu, Y Jiang, X Bo, G Yu. ggtreeExtra: Compact
    ## visualization of richly annotated phylogenetic data. Molecular Biology
    ## and Evolution. 2021, 38(9):4039-4042. doi: 10.1093/molbev/msab166

``` r
library(RColorBrewer)
```

    ## Warning: package 'RColorBrewer' was built under R version 4.1.2

``` r
library(lubridate)
library(FastaUtils)
library(ape)
library(TreeTools)
```

    ## 
    ## Attaching package: 'TreeTools'

    ## The following object is masked from 'package:ggtree':
    ## 
    ##     MRCA

    ## The following object is masked from 'package:treeio':
    ## 
    ##     MRCA

``` r
library(phylotools)
```

    ## 
    ## Attaching package: 'phylotools'

    ## The following objects are masked from 'package:treeio':
    ## 
    ##     read.fasta, read.phylip

``` r
library(RColorBrewer)
library(ggpubr)
```

    ## Warning: package 'ggpubr' was built under R version 4.1.2

    ## 
    ## Attaching package: 'ggpubr'

    ## The following object is masked from 'package:ape':
    ## 
    ##     rotate

    ## The following object is masked from 'package:ggtree':
    ## 
    ##     rotate

``` r
#Read the Metadata: 

Metadata<-read.csv("../../../Workshop2024/Workshop2024_Materials_Phylo_Part/SARSCoV2_BA4.metadata.tsv",sep = "\t")

#Transform collection date into a date format with lubridate

Metadata$Date<-ymd(Metadata$date)

#Group dates in weeks

Metadata$Week<-cut(Metadata$Date,breaks ="week")

#Summarize country data by week

MetadataCountries<-Metadata%>%drop_na(Week)
MetadataCountries<-MetadataCountries %>% dplyr::count(country, Week)%>%group_by(Week)%>%as.data.frame()
MetadataCountries <- MetadataCountries %>%
  tidyr::spread(key = country, value = n, fill = 0) %>%
  tidyr::gather(key = country, value = n, - Week) %>%
  arrange(Week, country) %>%group_by(Week)%>%
  mutate(freq = n / sum(n))%>%as.data.frame()
MetadataCountries$Week<-ymd(MetadataCountries$Week)

#Generate colors for all countries

colourCount = length(unique(MetadataCountries$country))
getPalette = colorRampPalette(brewer.pal(12, "Paired"))

#Plot weekly sequence frequency by country


MetadataCountries%>%
  ggplot(aes(fill=country, y=freq, x=Week,order = dplyr::desc(n))) + 
  geom_bar(position="stack", stat="identity")+theme_pubr(legend = "right")+
  scale_fill_manual(values = getPalette(colourCount))+
  scale_x_date(date_labels = "%b-%Y")+
  ylab("Frequency")+
  theme(axis.text.x = element_text(angle = 45, vjust = 1, hjust=1))+ ggtitle("Countries per time")
```

![](AKU_Rbasics_files/figure-gfm/Metadata%20Analysis-1.png)<!-- -->

``` r
#Plot weekly number of sequences per country

MetadataCountries%>%
  ggplot(aes(fill=country, y=n, x=Week,order = dplyr::desc(n))) + 
  geom_bar(position="stack", stat="identity")+theme_pubr(legend = "right")+
  scale_fill_manual(values = getPalette(colourCount))+
  scale_x_date(date_labels = "%b-%Y")+
  ylab("Number of Sequences")+
  theme(axis.text.x = element_text(angle = 45, vjust = 1, hjust=1))+ ggtitle("Countries per time")
```

![](AKU_Rbasics_files/figure-gfm/Metadata%20Analysis-2.png)<!-- -->

## Tree Visualization

Now, we will visualize our temporal tree.

``` r
#Read the tree

time_tree <- read.nexus("../../../Workshop2024/Phylodynamics/timetree_out/timetree.nexus")
TreeData<-as.data.frame(as_tibble(time_tree))
names(TreeData)[4]<-"strain"

#Add the Metadata


Metadata_Tree<-inner_join(TreeData,Metadata,by="strain")

rownames(Metadata_Tree) <- Metadata_Tree$name


colourCount = length(unique(Metadata_Tree$country))
getPalette = colorRampPalette(brewer.pal(12, "Paired"))

#Plot a rectangular tree showing country and region

p<-ggtree(time_tree,options(ignore.negative.edge=TRUE))%<+% Metadata_Tree +
  geom_tippoint(aes(color=country),show.legend = T)+scale_color_manual(values = getPalette(colourCount))

p + geom_fruit(
  geom=geom_tile,
  mapping=aes(fill=region),
  width=0.1,offset = 0.2)+scale_fill_lancet()
```

![](AKU_Rbasics_files/figure-gfm/tree-1.png)<!-- -->

``` r
#Plot a circular tree showing country and region


p1<-ggtree(time_tree,layout = "circular",options(ignore.negative.edge=TRUE))%<+% Metadata_Tree +
  geom_tippoint(aes(color=country),show.legend = T)+scale_color_manual(values = getPalette(colourCount))

p1 + geom_fruit(
  geom=geom_tile,
  mapping=aes(fill=region),
  width=0.1,offset = 0.1)+scale_fill_lancet()
```

![](AKU_Rbasics_files/figure-gfm/tree-2.png)<!-- -->
