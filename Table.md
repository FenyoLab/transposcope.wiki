# Table of Insertions

# ID

Each insertion is identified by its insertion site in genomic coordinates with the following format:
`<chromosome>:<coordinate>`

# Gene names
## Description
When the --gene flag is passed the path to refFlat.txt the nearest gene to each insertion is added to the table of insertions in the visualization.

ADD IMAGE 

Many genome assembelies contain annotation information. Currently TranspoScope makes use of the refFlat.txt annation file for identifying the nearest gene.
It is also possible to download the refFlat.txt file from the UCSC genome portal ([hg19][hg19 genes], [hg38][hg38 genes]).

The gene name is colored red when the insertion is found within the exon of the gene.
The gene name is colored orange when the insertion is found within the intronic regeion

When the insertion falls outside of a gene the nearest gene is displayed and the color demonstrates the distance from that gene. The colors range from green (closer) to blue (further).

|Distance | Color |
|-:|-|
|    1 - 300   bps | ![grad1] |
|  301 - 1000  bps | ![grad2] |
| 1001 - 3000  bps | ![grad3] |
| 3001 - 10000 bps | ![grad4] |
| > 10001 bps | ![grad5] |

# Pr or Assess

When using TIPseqHunter this column is named Pr and the values represent the probability that this is a real insertion defined by TIPseqHunter.
When using MELT this column is named Assess and displays the 'assess' metric output by melt for the insertion

# UCSC

This column provides a link to the UCSC genome browser viewing the same region of the genome as seen in TranspoScope.




[hg19 genes]: https://genome.ucsc.edu/cgi-bin/hgTables?clade=mammal&org=Human&db=hg19
[hg38 genes]: https://genome.ucsc.edu/cgi-bin/hgTables?clade=mammal&org=Human&db=hg38
[grad1]: https://placehold.it/15/b4da04/000000?text=+
[grad2]: https://placehold.it/15/87c132/000000?text=+
[grad3]: https://placehold.it/15/5ba861/000000?text=+
[grad4]: https://placehold.it/15/2f8f8f/000000?text=+
[grad5]: https://placehold.it/15/0377be/000000?text=+
