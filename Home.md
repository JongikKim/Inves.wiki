Inves is a research prototype for a graph similarity search technique with graph edit distance constraints.

# How to build
> make

# How to run
> inves  max_threshold  data_file
> (data_file should be prepared in MOLFILE format)

Inves randomly selects 100 queries from the dataset and perform graph similarity searches for each threshold up to max_threshold. 

For example, the following command runs Inves on the AIDS dataset for each threshold in [1, 3]

>inves 3 AID2DA99.sdz

Inves outputs total query time, total number of candidates, and total number of results.
It does not output or save result graphs. The results are saved in simsearch::res_vec (refer to include/simsearch.h and simsearch::run() in src/simsearch.cpp) as the form of indices of DataSet::data (refer to include/dataset.h).