# What can nashville.plots do?
Quickly and easily generate two sided manhattan plots like this!

Plot gwas data vs metaxcan data
```r
nashville.plot(data1 = gwas.obj, data2 = meta.obj)
```
<img width="838" alt="whole genome" src="https://user-images.githubusercontent.com/22983567/173254034-6188f184-084f-4ec9-8e90-792d24e1367b.png">


Single chromosome
```r
mygraph <- nashville.plot(data1 = gwas.obj, data2 = meta.obj, chr = 7)
```
<img width="838" alt="single chromosome" src="https://user-images.githubusercontent.com/22983567/173254039-d8718dc9-d1dd-4029-82ec-1989ef3b220d.png">



Plot the region between 0 and 5e6 on chromosome 6 drawing genes as their length and flip which data goes on top.
```r zoom to region
nashville.plot(data1 = gwas.obj, data2 = meta.obj, chr = 6, data1_direction = -1, zoom_left = 0, zoom_right = 5e6, draw_genes = TRUE)
```
<img width="843" alt="zoom" src="https://user-images.githubusercontent.com/22983567/173254043-2023e667-e1ce-41e5-9819-88195072232b.png">


# Nashville Plots Developer's Guide

Nashville Plots is a graphing utility for analysis and exploration of GWAS and TWAS results. This guide is made to help understand how the Nashville Plots object is created and how to interact with it.

## Functions

### read_gwas_file()
`read_gwas_file` takes gwas results in `plink --assoc` format which is a 4 column tab separated values file with columns CHR, SNP, BP, and P and makes an object for graphing with nashville.plot()

| Argument        | Purpose                                                                                                   |
|-----------------|-----------------------------------------------------------------------------------------------------------|
| file            | file path to gwas data                                                                                    |



### read_metaXcan_folder() 
`read_metaXcan_folder` takes twas results formatted as MetaXcan output and makes an object for graphing with nashvile.plot()

```
gene,gene_name,zscore,effect_size,pvalue,VAR_g,pred_perf_R2,pred_perf_p,pred_perf_q,n_snps_used,n_snps_in_cov,n_snps_in_model
ENSG00000150938,CRIM1,-4.19069760413,-0.231471478373,2.78098095601e-05,0.0983344808163,0.13320775358,1.97496173512e-30,7.47907447189e-30,37,37,37
```

| Argument        | Purpose                                                                                                   |
|-----------------|-----------------------------------------------------------------------------------------------------------|
| directory       | file path to directory containing MetaXcan results                                                        |
| map_df          | 37 or 38 depending on the human genome reference build that the data was created with                     |
| pattern         | character string containing a regular expression. Files in `directory` matching the regex will be read    |


### read_config() 
The configuration file is a tab separated values file with 3 columns: file name, group name, color. Values will be labeled with the group name in the legend, and plotted with the given color.

| Argument        | Purpose                                                                                                   |
|-----------------|-----------------------------------------------------------------------------------------------------------|
| directory       | file path to configuration file                                                                           |

### nashville.plot()
The `nashville.plot` object is a ggplot2 graph object and should be printed or saved the same way as any such object. For exmaple, to write `myplot` to a file named myplot.tiff in the Tag Image File Format:

```r
tiff('myplot.tiff')
myplot
dev.off()
```
| Argument        | Purpose                                                                                                   |
|-----------------|-----------------------------------------------------------------------------------------------------------|
| data1           | GWAS or TWAS results imported from read_gwas_file or read_metaXcan_folder                                 |
| data2           | GWAS or TWAS results imported from read_gwas_file or read_metaXcan_folder. Optional.                      |
| data1_direction | direction for data1 to be drawn, 1 is up and -1 is down                                                   |
| map_df          | which human reference genome data1 and data2 were generated with. Currently only 37 and 38 are supported. |
| chr             | If provided, only data from that chromosome will be graphed                                               |
| zoom_ensg       | if `chr` is set this will graph around the gene described by ensembl ID                                   |
| zoom_gene       | zoom_gene: if `chr` is set this willgraph around the gene described by name                               |              
| zoom_left       | if `chr` is set this will graph points to the right of this base pair number                              |
| zoom_right      | if `chr` is set this will graph points to the left of this base pair number                               |
| draw_genes      | draw lines along the length of each gene instead of a dot at the midpoint                                 |
| sig_line1       | draw a horizontal line at -log(sig_line)                                                                  |
| sig_line2       | draw a horizontal line at -log(sig_line2)                                                                 |
| sig_line1_color | color for sig_line1                                                                                       |
| sig_line2_color | color for sig_line2                                                                                       |
| gene_tag_1      | numeric, annotate the SNPs with P-values more extreme than log(gene_tag_1)                                |
| gene_tag_2      | numeric, annotate the SNPs with P-values more extreme than log(gene_tag_2)                                |
| config          | config object generated by read_config                                                                    |

