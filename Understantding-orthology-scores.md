[Parent page - Interpreting results](https://github.com/hillerlab/TOGA/wiki/Interpreting-results)

For each pair of reference annotation transcript and intersecting genome alignment chain TOGA computes an "orthology score" - a numeric feature, that may be: (1) a number between 0.0 and 1.0, (2) be a number -1.0, and (3) be equal to -2.0

The assigned scores can be found in the `${toga_output_dir}/temp/orthology_scores.tsv`.
The scores are used later to decide what exactly to annotate.

An overview of different values is provided below (in progress).

# Range from 0.0 to 1.0

Assigned using XGBoost model.
To be filled.
Normal range.
0.0 - minimal score, highly unlikely an ortholog
1.0 - maximal score, most likely an ortholog

By default, 0.5 is used as a threshold to differentiate orthologs from paralogs.

# -1

Spanning chains.
In this case, chain covers the gene entirely, however, there is no alignment between chain and exons.

# -2

Processed pseudogenes.
They have a very specific set of features so Machine Learning was not used to identify them.
