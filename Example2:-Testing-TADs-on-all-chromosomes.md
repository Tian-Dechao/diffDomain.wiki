
Data is using Amazon.

- Identify TADs in multiple chromosomes simultaneously. 

```
python diffdomain-py3/diffdomains.py dvsd multiple https://hicfiles.s3.amazonaws.com/hiseq/gm12878/in-situ/combined.hic https://hicfiles.s3.amazonaws.com/hiseq/k562/in-situ/combined.hic data/GSE63525_GM12878_primary+replicate_Arrowhead_domainlist.txt --ofile res/temp/temp.txt
```
The final output is saved to `<res/temp/temp.txt>`.

- MultiComparison adjustment.

```
python diffdomain-py3/diffdomains.py adjustment fdr_bh res/temp/temp.txt res/adjusted_TADs2.txt 
```
The final output is saved to `<res/adjusted_TADs2.txt>`.

- optional parameter **[--filter]**, Filtering out reorganized TADs with *BH < 0.05*.

```
python diffdomain-py3/diffdomains.py adjustment fdr_bh res/temp/temp.txt res/reorganized_TADs_GM12878_K562.tsv --filter true
```
The final output is saved to `<res/reorganized_TADs_GM12878_K562.tsv>`.


- Classification of TADs

In this step, you will need the tadlist of the second hic file.

Running the command:

```
python diffdomain-py3/classification.py -d res/adjusted_TADs2.txt -t data/GSE63525_K562_Arrowhead_domainlist.txt --out res/
```
The final output is saved to `<res/adjusted_TADs2.txt_types.txt>`.

- Subdivide the strength-change type into two categories

Running the command:

```
python diffdomain-py3/subdivide_strength_change.py -f res/adjusted_TADs2.txt_types.txt -h1 https://hicfiles.s3.amazonaws.com/hiseq/gm12878/in-situ/combined.hic -h2 https://hicfiles.s3.amazonaws.com/hiseq/k562/in-situ/combined.hic -t1 data/GSE63525_GM12878_primary+replicate_Arrowhead_domainlist.txt -t2 data/GSE63525_K562_Arrowhead_domainlist.txt --out res/
```
The final output is saved to `<res/_subdivide_strength_change.bed>`.

**Note:**
  1. The output file consists of multiple columns, including chromosome number(chr), start position(start), end position(end), range, type, origin, subtype, and significant. 
  2. Reorganized TADs are categorized into six types: loss, merge, split, complex, zoom, and strength-change.The type column includes loss, merge, split, and complex. The subtype column includes zoom and strength-change types. The subdivide_strength_change column includes two subtypes of strength-change: strength-change up and strength-change down.
  3. Except for loss type, all other types of reorganized TADs have corresponding TADs in biological condition 2.
