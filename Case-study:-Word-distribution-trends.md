
* Efter 45 direktiv: “Utred allt möjligt”*.

## Research Questions

* Stämmer det att mediarelaterade begrepp används i allt högre grad i SOU:rna?
* Stämmer det att en ny vokabulär infördes under 1960-talet för att beskriva den faktiska samhällsutvecklingen. Ex. begrepp, förväntningar: ex. begrepp relaterade till “kommunikation, media och information” blev helt centralt för att hantera all slags typ av politiska frågor.
* Analogt till digitalt.
* Mer globalt? Mer specifikt? Skiftningar politik?

## Data

* Use the all data fin westac folder.
* Use 5 random documents per year as test data.
* Use raw text data with minimal text preprocessing:
  - Transform to lowercase
  - Remove one character tokens (letters, numerals, signs)
  - Only keep tokens that contain at least two letters

## Method

1. Create **word frequency distributions** for each year between 1945 - 1989.
1. Select words that occur more than X (e.g. 10000) times.
1. Compute per word variance using chi-square against uniform distribution.
1. Select Y words with highest variance.
1. Create N clusters of the Y words using some kind of distribution metric.
   *. Create cluster from “relative frequency” (normalized frequencies)

## Implementation

1. Create test corpus
1. Convert all document to DTM BoW (document-term matrix) 
1. Sum up documents per year to YTM (year-term matrix)
1. Find terms that occur more than X times in total
1. Compute

Use a clustering algorithm that allows varying number of clusters?

## Analyze & Visualization

