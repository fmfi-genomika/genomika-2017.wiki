# Step 1: get proteins from database

```bash
getRnaPred -peptides sacCer3 ensGene 'all' proteins_sacCer3.fa
getRnaPred -peptides yarLip1 ensGenesLocal 'all' proteins_yarLip1.fa
```
# Step 2: get proteins to compbio server

# Step 3: run interproscan on the compbio server
Interproscan needs Java 1.6 or 1.7, so you need to install a local copy of Java 1.7 (from official page)

```bash
qsub -b y -cwd /home/askar/interproscan -i /home/askar/genomika_task2/protein_lessshort.fa -b /home/askar/genomika_task2/output_lessshort -dp  -f TSV -f GFF3
```

# Step 4: get protein positions
```bash
hgsql sacCer3 -B -e "SELECT * FROM ensGene" > sacCer3_gene_positions.txt
hgsql yarLip1 -B -e "SELECT * FROM ensGenesLocal" > yarLip1_gene_positions.txt
```

# Step 5: convert positions to bed
```bash
./run_eval_pfam.sh
```

# Step 6: get stuff to DB
```bash
hgLoadBed yarLip1 pfam yarLip1_pfam.bed -tab
hgLoadBed sacCer3 pfam sacCer3_pfam.bed -tab
```
add stuff to `trackDb.ra`:

```
track pfam
shortLabel Pfam
longLabel Pfam
group genes
visibility full
autoScale Off
maxHeightPixels 128:36:16
graphTypeDefault Bar
gridDefault OFF
windowingFunction Mean
color 0,0,0
altColor 128,128,128
viewLimits 30:70
type bed 12
html pfam
```