# Visualization Options

## Stats
This displays information output by either MELT or TIPseqHunter regarding the currently selected insertion.

## Display
Sets whether the main visualization is showing histograms or individual reads.

Currently individual reads can only be viewed for the junction regions between the mobile element and reference genome.

### Text formatting of bases when viewing individual reads

+ black characters indicate that the bases matches the reference sequence
+ Red characters indicate soft clipped bases
+ Orange chracters indicate substitutions
+ Brown 'X' characters indiciate deletions
+ Underlined characters indicate that an insertion is present to the right of the character
  + Hovering the mouse over the underlined character will display a popup showing the inserted sequence


## Histograms
This panel controls which histograms are displayed in the visualization.

Genome reads are reads that do not have any overlap with the mobile element
Mobile reads are reads that overlap entirely with the mobile element
Junction reads are reads that overlap the junction regions between the mobile element and the reference genome

Bridging indicates that in a read pair one read aligns to the reference genome on the 5 prime end of the mobile element and the other aligns to the 3 prime end of the insertion

Toggeling the checkboxes will either display or hide the relavant histograms.

## Style
Style controls the type of plot being shown by the histograms

### Stacked
Stacked histograms have the base set to zero. This can result in neighbouring histograms of the same type not aligning correctly especially around the junction regions.

### Stream
The stream plot attemps to keep each class of histogram being displayed aligned and continuous and is zero centered.
