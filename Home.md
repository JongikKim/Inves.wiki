Inves is a research prototype for a graph similarity search technique with graph edit distance constraints.

# How to build
> make

# How to run
> inves  max_threshold  data_file

data_file should be prepared in MOLFILE format.
Inves randomly selects 100 queries from dataset and perform graph similarity searches for each threshold unto max_ged_threshold. 