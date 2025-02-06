## Why does detectEVE get killed during the diamond sensitivity search?
If you experience a kill status during a diamond search, it could be that you are running out of memory space. `--block-size/-b` is the main parameter for controlling the program’s memory and disk space usage. _detectEVE_ as a default has a larger `-b` value for increased performance. Reduce this value in the `config.yaml` file for reducing memory use. 

---
## Can I use detectEVE to screen for retroviral elements?

In theory, yes, however detectEVE is not optimized yet to distinguish between retrotransposable elements or retroviral elements and does not have additional search criteria for target genes, such as gag and pol. As of now, all retroviral EVEs are categorized as low confidence hits in our output.tsv file. Several specialized approaches have been developed for the identification of retroviral elements such as RetroSeq, or ERVcaller. 

---

## Why were EVEs from dsDNA viruses excluded?

We have specifically chosen to exclude viral dsDNA virus-derived from the default analysis in _detectEVE_. While it is theoretically possible to use detectEVE for these detections, the differentiation between partial sequences of exogenous dsDNA viruses in genome assemblies and viral integrations remains challenging. Several specialized approaches have been developed for the identification of prophages in complete microbial genomes (e.g. Phage_Finder or Prophinder, _detectEVE_, however, provides an open framework for future developments which can include the detection of all EVE types.

---

## Can I restart a run if it stopped/failed without starting from scratch again?

It is possible to restart a run and skip steps that have already been completed, if for some reason it did not reach full completion. To do so, specify the same output folder when you execute _detectEVE_:
```
./detectEVE -o previous-output-folder [<in.fa> ...]
```