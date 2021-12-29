Welcome to the differential expression wiki!


Load in file with both GENEID and TRANSCRIPTID

`tx2gene = read.csv("/Users/garrettcooper/Documents/Emory/Rotations/hong-rotation/Data/tx2gene_table-1.csv")`


Load in your metadata containing Filename, Samplename, and other data for each sample

`meta_data = read_csv("/Users/garrettcooper/Google\ Drive/Hong\ Lab\ Project\ Folders/Results\ KM\ /shTRIP13\ RNAseq/20211005_BL_metadata_2.csv")`

Load in file names into a new object and add path to each respective file

`file_names = metadata_both$FileName`

`file_names = file.path("data/quant_files/", file_names)`

`names(file_names) = metadata_both$FileName`



