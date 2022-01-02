µProteInS is a proteogenomics pipeline that covers every step necessary to identify novel ORFs with less than 100 codons (smORFs) in bacteria. Although it was designed with this cutoff in mind, keep in mind that you can still change however you want the ORF length for your analysis. It is divided in five modes: assembly, database, ms, postms, and validate. These should be run in order and must use the same folder as the output directory. 
[[https://github.com/Eduardo-vsouza/uproteins/blob/master/images/figure_1_no_layers.png|Workflow]]
To check the modes available for µProteInS at any time, type at the command line: python uProteInS.py --help To see what are the arguments for each different mode, run:
```
$ python uProteInS.py --help 
```
For instance, to check the available parameters for the database mode, run:
```
$ python uProteInS database --help
```