# Visualization Panel

INSERT TIPseq IMAGE WITH NUMBERS

## Histograms

### Terminology

+ Reference Genome: This refers to the reference genome initially used to align the reads such as hg19
+ Mobile Element: This is novel element that has been inserted into the reference genome
+ Junction Region: This is the dividing point between the reference genome sequence and the mobile elements sequence

### Orientations

There are two junction regions for whole genome sequencing data while there is only one for TIPseq.
This is due to TIPseq only sequencing the 3' end of the LINE-1 mobile element.

Individual reads are binned into histograms depending on their orientation relative to the mobile element.

IMAGE OF READS ALIGNMENTS

Possible read configurations:
+ Genome | Genome
  + Both reads align to the reference genome on the same side of the insertion
+ Genome | Genome (bridging)
  + One read aligns to the reference genome on the 5' end of the insertion and the other aligns to the reference genome on the 3' end
+ Genome | Junction
  + One read aligns to the reference genome and its mate overlaps with the junction region on the same side of the insertion
+ Genome | Junction (bridging)
  + One read aligns to the reference genome and its mate overlaps with the junction region on the oposite side of the insertion
+ Genome | Mobile
  + One read aligns to the reference genome and its mate aligns to the mobile elements sequence
+ Genome | Unmapped
  + One read aligns to the reference genome and its mate is unmapped

+ Junction | Mobile
  + One read overlaps the junction region and its mate aligns to the mobile element
+ Junction | Junction
  + Both reads overlap the same junction region
+ Junction | Junction (bridging)
  + One of the reads overlaps the 5' junction region and the other overlaps the 3' junction region
+ Junction | Unmapped
  + One of the reads overlaps the junction region and the other is unmapped

+ Mobile | Mobile
  + Both of the reads align to the mobile element
Mobile | Unmapped
  + One read aligns to the mobile element and the other is unmapped

Each configuration is colored differently to make it easy to distinguish
Table of color mappings:

| Configuration | Color |
| - | - |
|Genome / Genome | ![gg] |
|Genome / Genome (bridging) | ![gbg] |
|Genome / Junction | ![gj] |
|Genome / Junction (bridging) | ![gbj] |
|Genome / Mobile | ![gmG] ![gmM] |
|Genome / Junction | ![gj] |



[gg]: https://placehold.it/15/999999/000000?text=+
[gbg]: https://placehold.it/15/ff2222/000000?text=+
[gj]: https://placehold.it/15/fc8803/000000?text=+
[gbj]: https://placehold.it/15/aa0000/000000?text=+
[gmG]: https://placehold.it/15/b707e3/000000?text=+
[gmM]: https://placehold.it/15/3399cc/000000?text=+
[gg]: https://placehold.it/15/999999/000000?text=+
