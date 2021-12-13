The main script of this repository `org_script.py` is supposed to provide a simpler method to interact with the data found in RAxML Grove. Since the data sets in RAxML Grove are split on a job by job basis, and basically contain raw output only, we put the relevant information of the output logs into a SQLite database (`latest.db`) and let the script execute queries on it to extract information. The basic call structure of the main script is the following:
```
org_script.py operation [additional args]
```

The different operations and arguments can be displayed using the `--help` argument. Currently usable arguments look as follows:
```
positional arguments (mutually exclusive):
  {create,add,execute,find,generate,stats}
  'create'                        iterates over a RAxML out files archive parametrized with '-a' and writes a database (db) file
                                  (the name can be parametrized with '-n'). Default db name: latest.db. 
  'add'                           adds trees from archive path to the db. 
  'execute'                       executes a command parametrized with '-c' on the db. 
  'find'                          tries to find trees in the db satisfying the conditions set with '-q'. 
  'generate'                      generates sequences with Dawg using randomly drawn trees from the db. 
  'stats'                         prints some statistical information about the database entries.

optional arguments:
  -h, --help                      show the help message and exit
  -n DB_NAME, --db-name NAME      sets the name of the database file. If not set, this tool will try to 
                                  create/access the 'latest.db' file.
  -a PATH, --archive-path PATH    sets the RAxML out files archive path. (create)
  --force-rewrite                 forces to rewrite the default db or the db specified using '-n'. (create)
  -c COMMAND, --command COMMAND   executes COMMAND on the SQLite database. (execute)
  -q QUERY, --query QUERY         uses QUERY as the part of the statement after the 'WHERE' clause (in a SQLite command) 
                                  to find trees in the db. 
                                  CAUTION: We do not sanitize, don't break your own database...
  --list                          lists all found trees, without asking for download. (find)
  --num-sequences NUM_SEQUENCES   amount of MSA to be generated. To generate a MSA we randomly draw a tree from the db 
                                  (can be used with -q) and run a sequence generator with that tree. (generate)
  --seq-len SEQ_LEN               default generated sequence length if it is not specified in the tree log data. (generate)
  --filter-outliers               filters trees with uncommon characteristics (using Tukey's fences). (find, generate)
  --insert-matrix-gaps            uses the presence/absence matrices to insert gaps into the simulated sequences. (generate)
  --use-all-trees                 forces the usage of all found trees iteratively (up to the number specified with 
                                  --num-sequences) instead of pulling trees randomly from the set of found trees. (generate)
  -o OUT_DIR, --out-dir OUT_DIR   output directory (default: ./out). (find, generate)
  --seed SEED                     sets the seed for the random number generator of this script, 
                                  as well as the sequence generators. (generate)
```

## Examples

1. To find and download data sets with a number of taxa above 100 generated using the GTR model, the following command can be used:
```
./org_script.py find -q "NUM_TAXA > 100 and MODEL = 'GTR'"
```
The script will print a subset of the trees found and ask for user input to decide whether some, or all, of the trees should be downloaded. To list all of
the trees found, without requiring the user input, the flag ”–-list” can be used.

For the example above, the output (using `--list`) would look like this:
```
No output directory specified. Using default './out'.
{'TREE_ID': '3193', 'NUM_TAXA': 111, 'TREE_LENGTH': 0.633423, 'TREE_DIAMETER': 0.284047, 'TREE_HEIGHT': 0.259514, 'BRANCH_LENGTH_MEAN': 0.0028923427022559548, 'BRANCH_LENGTH_VARIANCE': 0.0002276261348693264, 'IS_INDELIBLE_COMPATIBLE': 0, 'OVERALL_NUM_ALIGNMENT_SITES': 1761, 'OVERALL_NUM_PATTERNS': 455, 'OVERALL_GAPS': 29.5, 'INVARIANT_SITES': 'None', 'RAXML_NG': 0, 'OVERALL_NUM_PARTITIONS': 1, 'MISSING_DATA_RATE': 'None', 'MODEL': 'GTR', 'ALPHA': 0.243305, 'RATE_AC': 0.738539, 'RATE_AG': 2.1497, 'RATE_AT': 0.561638, 'RATE_CG': 0.571823, 'RATE_CT': 2.977144, 'RATE_GT': 1.0, 'FREQ_A': 0.237706, 'FREQ_C': 0.243805, 'FREQ_G': 0.247948, 'FREQ_T': 0.270541, 'NUM_ALIGNMENT_SITES': 1761, 'NUM_PATTERNS': 455, 'GAPS': 29.5, 'DATA_TYPE': 'DNA', 'RATE_STR': 'GTR{0.738539/2.1497/0.561638/0.571823/2.977144/1.0}', 'FREQ_STR': '{0.237706/0.243805/0.247948/0.270541}', 'PARTITION_NUM': 'None', 'STATIONARY_FREQ_STR': 'None', 'PROPORTION_INVARIANT_SITES_STR': 'None', 'AMONG_SITE_RATE_HETEROGENEITY_STR': 'None', 'ASCERTAINMENT_BIAS_CORRECTION_STR': 'None', 'CUSTOM_CHAR_TO_STATE_MAPPING': 'None', 'PARENT_ID': 3193}
{'TREE_ID': '6213', 'NUM_TAXA': 219, 'TREE_LENGTH': 22.3301, 'TREE_DIAMETER': 1.24861, 'TREE_HEIGHT': 0.797095, 'BRANCH_LENGTH_MEAN': 0.05121572548031118, 'BRANCH_LENGTH_VARIANCE': 0.004518377053473042, 'IS_INDELIBLE_COMPATIBLE': 0, 'OVERALL_NUM_ALIGNMENT_SITES': 2486, 'OVERALL_NUM_PATTERNS': 1537, 'OVERALL_GAPS': 25.74, 'INVARIANT_SITES': 'None', 'RAXML_NG': 0, 'OVERALL_NUM_PARTITIONS': 1, 'MISSING_DATA_RATE': 'None', 'MODEL': 'GTR', 'ALPHA': 0.326626, 'RATE_AC': 1.935542, 'RATE_AG': 3.626012, 'RATE_AT': 1.055955, 'RATE_CG': 1.19271, 'RATE_CT': 8.041348, 'RATE_GT': 1.0, 'FREQ_A': 0.244828, 'FREQ_C': 0.248636, 'FREQ_G': 0.289921, 'FREQ_T': 0.216615, 'NUM_ALIGNMENT_SITES': 2486, 'NUM_PATTERNS': 1537, 'GAPS': 25.74, 'DATA_TYPE': 'DNA', 'RATE_STR': 'GTR{1.935542/3.626012/1.055955/1.19271/8.041348/1.0}', 'FREQ_STR': '{0.244828/0.248636/0.289921/0.216615}', 'PARTITION_NUM': 'None', 'STATIONARY_FREQ_STR': 'None', 'PROPORTION_INVARIANT_SITES_STR': 'None', 'AMONG_SITE_RATE_HETEROGENEITY_STR': 'None', 'ASCERTAINMENT_BIAS_CORRECTION_STR': 'None', 'CUSTOM_CHAR_TO_STATE_MAPPING': 'None', 'PARENT_ID': 6213}
{'TREE_ID': '20166', 'NUM_TAXA': 104, 'TREE_LENGTH': 5.67782, 'TREE_DIAMETER': 1.16823, 'TREE_HEIGHT': 0.947555, 'BRANCH_LENGTH_MEAN': 0.027562225189866965, 'BRANCH_LENGTH_VARIANCE': 0.0020260872140815335, 'IS_INDELIBLE_COMPATIBLE': 0, 'OVERALL_NUM_ALIGNMENT_SITES': 0, 'OVERALL_NUM_PATTERNS': 741, 'OVERALL_GAPS': 27.13, 'INVARIANT_SITES': 'None', 'RAXML_NG': 0, 'OVERALL_NUM_PARTITIONS': 2, 'MISSING_DATA_RATE': 0.21634615384615385, 'MODEL': 'GTR', 'ALPHA': 0.158576, 'RATE_AC': 1.191004, 'RATE_AG': 1.834346, 'RATE_AT': 1.141408, 'RATE_CG': 0.310947, 'RATE_CT': 18.531556, 'RATE_GT': 1.0, 'FREQ_A': 0.251044, 'FREQ_C': 0.207538, 'FREQ_G': 0.308994, 'FREQ_T': 0.232424, 'NUM_ALIGNMENT_SITES': 'None', 'NUM_PATTERNS': 243, 'GAPS': 27.13, 'DATA_TYPE': 'DNA', 'RATE_STR': 'GTR{1.191004/1.834346/1.141408/0.310947/18.531556/1.0}', 'FREQ_STR': '{0.251044/0.207538/0.308994/0.232424}', 'PARTITION_NUM': 1, 'STATIONARY_FREQ_STR': 'None', 'PROPORTION_INVARIANT_SITES_STR': 'None', 'AMONG_SITE_RATE_HETEROGENEITY_STR': 'None', 'ASCERTAINMENT_BIAS_CORRECTION_STR': 'None', 'CUSTOM_CHAR_TO_STATE_MAPPING': 'None', 'PARENT_ID': 20166}

[...]
```


2. To generate 10 sequences (using [Dawg](https://github.com/reedacartwright/dawg)) with incomplete data for data sets which have a missing data rate above 80%, the following command can be used:
```
./org_script.py generate -q "MISSING_DATA_RATE != 'None' and MISSING_DATA_RATE > 0.8" --num-sequences 10 --insert-matrix-gaps
```
The script will then search for data sets satisfying these conditions, randomly select 10 of them and generate sequences using Dawg (default) for every
data set. There is a chance that the same data set will be selected multiple times. This will however, with near certainty, lead to different generated 
sequences since the sequence generators Dawg and [Seq-Gen](https://github.com/rambaut/Seq-Gen) will use different seeds for their random number generator on every execution. To set a specific 
seed use the argument "--seed s".

The above command should print something like this:
```
No output directory specified. Using default './out'.
Found 13 trees
Using dawg.

Run 0. Selected tree:
 {'TREE_ID': '22412', 'NUM_TAXA': 144, 'TREE_LENGTH': 12.0278, 'TREE_DIAMETER': 1.0295, 'TREE_HEIGHT': 0.741253, 'BRANCH_LENGTH_MEAN': 0.04220295614714569, 'BRANCH_LENGTH_VARIANCE': 0.0029993077548068313, 'IS_INDELIBLE_COMPATIBLE': 0, 'OVERALL_NUM_ALIGNMENT_SITES': 182620, 'OVERALL_NUM_PATTERNS': 88299, 'OVERALL_GAPS': 83.53, 'INVARIANT_SITES': 'None', 'RAXML_NG': 0, 'OVERALL_NUM_PARTITIONS': 306, 'MISSING_DATA_RATE': 0.8156545025417574, 'MODEL': 'GTR', 'ALPHA': 0.12015, 'RATE_AC': 2.81632, 'RATE_AG': 37.983901, 'RATE_AT': 8.934691, 'RATE_CG': 0.0001, 'RATE_CT': 22.673556, 'RATE_GT': 1.0, 'FREQ_A': 0.292808, 'FREQ_C': 0.221468, 'FREQ_G': 0.250843, 'FREQ_T': 0.23488, 'NUM_ALIGNMENT_SITES': 558, 'NUM_PATTERNS': 159, 'GAPS': 83.53, 'DATA_TYPE': 'DNA', 'RATE_STR': 'GTR{2.81632/37.983901/8.934691/0.0001/22.673556/1.0}', 'FREQ_STR': '{0.292808/0.221468/0.250843/0.23488}', 'PARTITION_NUM': 200, 'STATIONARY_FREQ_STR': 'None', 'PROPORTION_INVARIANT_SITES_STR': 'None', 'AMONG_SITE_RATE_HETEROGENEITY_STR': 'None', 'ASCERTAINMENT_BIAS_CORRECTION_STR': 'None', 'CUSTOM_CHAR_TO_STATE_MAPPING': 'None', 'PARENT_ID': 22412}

Run 1. Selected tree:
 {'TREE_ID': '40115', 'NUM_TAXA': 1063, 'TREE_LENGTH': 47.905, 'TREE_DIAMETER': 1.84676, 'TREE_HEIGHT': 1.77978, 'BRANCH_LENGTH_MEAN': 0.02255416385390608, 'BRANCH_LENGTH_VARIANCE': 0.001382597121008823, 'IS_INDELIBLE_COMPATIBLE': 0, 'OVERALL_NUM_ALIGNMENT_SITES': 35128, 'OVERALL_NUM_PATTERNS': 19170, 'OVERALL_GAPS': 89.8, 'INVARIANT_SITES': 'None', 'RAXML_NG': 0, 'OVERALL_NUM_PARTITIONS': 21, 'MISSING_DATA_RATE': 0.8177216323970793, 'MODEL': 'GTR', 'ALPHA': 0.02, 'RATE_AC': 0.576929, 'RATE_AG': 4.27001, 'RATE_AT': 0.409007, 'RATE_CG': 0.766713, 'RATE_CT': 3.552455, 'RATE_GT': 1.0, 'FREQ_A': 0.252497, 'FREQ_C': 0.245827, 'FREQ_G': 0.247471, 'FREQ_T': 0.254204, 'NUM_ALIGNMENT_SITES': 709, 'NUM_PATTERNS': 46, 'GAPS': 89.8, 'DATA_TYPE': 'DNA', 'RATE_STR': 'GTR{0.576929/4.27001/0.409007/0.766713/3.552455/1.0}', 'FREQ_STR': '{0.252497/0.245827/0.247471/0.254204}', 'PARTITION_NUM': 20, 'STATIONARY_FREQ_STR': 'None', 'PROPORTION_INVARIANT_SITES_STR': 'None', 'AMONG_SITE_RATE_HETEROGENEITY_STR': 'None', 'ASCERTAINMENT_BIAS_CORRECTION_STR': 'None', 'CUSTOM_CHAR_TO_STATE_MAPPING': 'None', 'PARENT_ID': 40115}

Run 2. Selected tree:
 {'TREE_ID': '40115', 'NUM_TAXA': 1063, 'TREE_LENGTH': 47.905, 'TREE_DIAMETER': 1.84676, 'TREE_HEIGHT': 1.77978, 'BRANCH_LENGTH_MEAN': 0.02255416385390608, 'BRANCH_LENGTH_VARIANCE': 0.001382597121008823, 'IS_INDELIBLE_COMPATIBLE': 0, 'OVERALL_NUM_ALIGNMENT_SITES': 35128, 'OVERALL_NUM_PATTERNS': 19170, 'OVERALL_GAPS': 89.8, 'INVARIANT_SITES': 'None', 'RAXML_NG': 0, 'OVERALL_NUM_PARTITIONS': 21, 'MISSING_DATA_RATE': 0.8177216323970793, 'MODEL': 'GTR', 'ALPHA': 0.02, 'RATE_AC': 0.576929, 'RATE_AG': 4.27001, 'RATE_AT': 0.409007, 'RATE_CG': 0.766713, 'RATE_CT': 3.552455, 'RATE_GT': 1.0, 'FREQ_A': 0.252497, 'FREQ_C': 0.245827, 'FREQ_G': 0.247471, 'FREQ_T': 0.254204, 'NUM_ALIGNMENT_SITES': 709, 'NUM_PATTERNS': 46, 'GAPS': 89.8, 'DATA_TYPE': 'DNA', 'RATE_STR': 'GTR{0.576929/4.27001/0.409007/0.766713/3.552455/1.0}', 'FREQ_STR': '{0.252497/0.245827/0.247471/0.254204}', 'PARTITION_NUM': 20, 'STATIONARY_FREQ_STR': 'None', 'PROPORTION_INVARIANT_SITES_STR': 'None', 'AMONG_SITE_RATE_HETEROGENEITY_STR': 'None', 'ASCERTAINMENT_BIAS_CORRECTION_STR': 'None', 'CUSTOM_CHAR_TO_STATE_MAPPING': 'None', 'PARENT_ID': 40115}

Run 3. Selected tree:
 {'TREE_ID': '5658', 'NUM_TAXA': 143, 'TREE_LENGTH': 12.0824, 'TREE_DIAMETER': 1.05706, 'TREE_HEIGHT': 0.78511, 'BRANCH_LENGTH_MEAN': 0.04269385899761995, 'BRANCH_LENGTH_VARIANCE': 0.003102265113573971, 'IS_INDELIBLE_COMPATIBLE': 0, 'OVERALL_NUM_ALIGNMENT_SITES': 182614, 'OVERALL_NUM_PATTERNS': 88249, 'OVERALL_GAPS': 83.43, 'INVARIANT_SITES': 'None', 'RAXML_NG': 0, 'OVERALL_NUM_PARTITIONS': 306, 'MISSING_DATA_RATE': 0.8144796380090498, 'MODEL': 'GTR', 'ALPHA': 0.12009, 'RATE_AC': 2.828526, 'RATE_AG': 38.125195, 'RATE_AT': 8.966173, 'RATE_CG': 0.0001, 'RATE_CT': 22.775426, 'RATE_GT': 1.0, 'FREQ_A': 0.293051, 'FREQ_C': 0.221306, 'FREQ_G': 0.250848, 'FREQ_T': 0.234795, 'NUM_ALIGNMENT_SITES': 558, 'NUM_PATTERNS': 159, 'GAPS': 83.43, 'DATA_TYPE': 'DNA', 'RATE_STR': 'GTR{2.828526/38.125195/8.966173/0.0001/22.775426/1.0}', 'FREQ_STR': '{0.293051/0.221306/0.250848/0.234795}', 'PARTITION_NUM': 200, 'STATIONARY_FREQ_STR': 'None', 'PROPORTION_INVARIANT_SITES_STR': 'None', 'AMONG_SITE_RATE_HETEROGENEITY_STR': 'None', 'ASCERTAINMENT_BIAS_CORRECTION_STR': 'None', 'CUSTOM_CHAR_TO_STATE_MAPPING': 'None', 'PARENT_ID': 5658}

[...]
```
and generate 10 folders in the ./out directory, each of which should contain a `assembled_sequences.fasta`. This file contains the concatenated per-partition-MSAs. For the description of the other files found in the folder, see below.

3. To generate 10 sequences using data sets which are not considered outliers (i.e., number of taxa, tree diameter, branch length variance, number of patterns, percentage of
gaps, model rates and base frequencies are not outliers):
```
./org_script.py generate --num-sequences 10 --filter-outliers
```

4. To print statistical information about the columns contained in RAxMLGrove:
```
./org_script.py stats
```

```
NUM_TAXA:
    min 4.0 max 37849.0
    mean 179.18610972525676 median 68.0
  without outliers:
    lower/upper fence (-119.0, 289.0)
    min 4.0 max 289.0
    mean 77.8970926664621 median 59.0

TREE_LENGTH:
    min 1.1e-05 max 7052.54
    mean 14.063688029696285 median 2.10067
  without outliers:
    lower/upper fence (-9.01963875, 16.85922325)
    min 1.1e-05 max 16.8558
    mean 2.9533512882509028 median 1.53731

TREE_DIAMETER:
    min 6e-06 max 610.118
    mean 2.785261921557056 median 0.585074
  without outliers:
    lower/upper fence (-1.67883125, 3.4306747499999997)
    min 6e-06 max 3.43051
    mean 0.716180765931303 median 0.46332300000000004

TREE_HEIGHT:
    min 5.5e-06 max 476.549
    mean 2.2590811669770434 median 0.438135
  without outliers:
    lower/upper fence (-1.3005200000000001, 2.6387280000000004)
    min 5.5e-06 max 2.63856
    mean 0.540394506992877 median 0.350943

BRANCH_LENGTH_MEAN:
    min 9.16667125019255e-07 max 19.060918964864864
    mean 0.06340143491802917 median 0.015784938302863278
  without outliers:
    lower/upper fence (-0.051890821018309566, 0.10188948308650511)
    min 9.16667125019255e-07 max 0.10187383951977663
    mean 0.020580183756432942 median 0.012470064667994798

[...]

MODEL: [('GTR', 53389, '91.85%'), ('LG', 1382, '2.38%'), ('DAYHOFF', 1042, '1.79%'), ('JTT', 981, '1.69%'), ('WAG', 243, '0.42%'), ('BLOSUM62', 131, '0.23%'), ('HKY85', 127, '0.22%'), ('AUTO', 107, '0.18%'), ('VT', 101, '0.17%'), ('K80', 76, '0.13%'), ('MK model', 65, '0.11%'), ('LG4X', 55, '0.09%'), ('HKY', 54, '0.09%'), ('SYM', 53, '0.09%'), ('RTREV', 42, '0.07%'), ('TVM', 28, '0.05%'), ('TIM2', 27, '0.05%'), ('JC69', 25, '0.04%'), ('MTART', 22, '0.04%'), ('MTMAM', 19, '0.03%'), ('MTZOA', 19, '0.03%'), ('TIM1', 18, '0.03%'), ('TN93', 14, '0.02%'), ('MTREV', 14, '0.02%'), ('TPM2uf', 9, '0.02%'), ('LG4M', 9, '0.02%'), ('CPREV', 9, '0.02%'), ('F81', 8, '0.01%'), ('Uncorrected', 6, '0.01%'), ('MULTI9_GTR', 6, '0.01%'), ('TN93ef', 6, '0.01%'), ('PMB', 5, '0.01%'), ('"JC', 4, '0.01%'), ('HIVW', 3, '0.01%'), ('BIN', 3, '0.01%'), ('GTGTR4', 3, '0.01%'), ('FLU', 3, '0.01%'), ('MULTI4_GTR', 2, '0.00%'), ('TPM3', 2, '0.00%'), ('TIM1uf', 2, '0.00%'), ('TPM3uf', 2, '0.00%'), ('JTTDCMUT', 1, '0.00%'), ('TVMef', 1, '0.00%'), ('MULTI4_MK', 1, '0.00%'), ('PROTGTR', 1, '0.00%'), ('K81uf', 1, '0.00%'), ('TPM2', 1, '0.00%'), ('JC', 1, '0.00%'), ('HIVB', 1, '0.00%')]

DATA_TYPE: [('DNA', 53764, '92.56%'), ('AA', 4218, '7.26%'), ('Multi-State with 5 distinct states in use (maximum 32)', 57, '0.10%'), ('Multi-State with 4 distinct states in use (maximum 32)', 9, '0.02%'), ('Multi-State with 6 distinct states in use (maximum 32)', 8, '0.01%'), ('Multi-State with 3 distinct states in use (maximum 32)', 7, '0.01%'), ('BINARY/MORPHOLOGICAL', 6, '0.01%'), ('Multi-State with 9 distinct states in use (maximum 32)', 6, '0.01%'), ('69.23', 4, '0.01%'), ('BIN', 3, '0.01%'), ('UNPHASED_DIPLOID_GENOTYPES', 3, '0.01%'), ('Multi-State with 18 distinct states in use (maximum 32)', 2, '0.00%'), ('Multi-State with 8 distinct states in use (maximum 32)', 1, '0.00%')]
```

The values from this list could be then used to get an intuition about empirical tree parameter distributions (which then, for example, could be used to parametrize sequence generators).


5. Additional arguments can be displayed with 
```
./org_script.py -h
```

## Available Tree Parameters

Currently, when using `-q`, the user needs to provide the "WHERE" part of a SQL query to find trees (which might be changed in future). The following tables and columns are available right now:
```
Table TREE
("TREE_ID", "CHAR(255)"), ("NUM_TAXA", "INT"), ("TREE_LENGTH", "FLOAT"), ("TREE_DIAMETER", "FLOAT"),
("TREE_HEIGHT", "FLOAT"), ("BRANCH_LENGTH_MEAN", "FLOAT"), ("BRANCH_LENGTH_VARIANCE", "FLOAT"),
("IS_INDELIBLE_COMPATIBLE", "INT"), ("OVERALL_NUM_ALIGNMENT_SITES", "INT"), ("OVERALL_NUM_PATTERNS", "INT"),
("OVERALL_GAPS", "FLOAT"), ("INVARIANT_SITES", "FLOAT"), ("RAXML_NG", "INT"),
("OVERALL_NUM_PARTITIONS", "INT"), ("MISSING_DATA_RATE", "FLOAT")

Table PARTITION
("MODEL", "CHAR(50)"), ("ALPHA", "FLOAT"), ("RATE_AC", "FLOAT"), ("RATE_AG", "FLOAT"), ("RATE_AT", "FLOAT"),
("RATE_CG", "FLOAT"), ("RATE_CT", "FLOAT"), ("RATE_GT", "FLOAT"), ("FREQ_A", "FLOAT"), ("FREQ_C", "FLOAT"),
("FREQ_G", "FLOAT"), ("FREQ_T", "FLOAT"), ("NUM_ALIGNMENT_SITES", "INT"), ("NUM_PATTERNS", "INT"),
("GAPS", "FLOAT"), ("INVARIANT_SITES", "FLOAT"), ("DATA_TYPE", "CHAR(50)"),
("RATE_STR", "CHAR(5000)"), ("FREQ_STR", "CHAR(2000)"), ("PARTITION_NUM", "INT"),
("STATIONARY_FREQ_STR", "CHAR(100)"), ("PROPORTION_INVARIANT_SITES_STR", "CHAR(100)"),
("AMONG_SITE_RATE_HETEROGENEITY_STR", "CHAR(100)"), ("ASCERTAINMENT_BIAS_CORRECTION_STR", "CHAR(100)"),
("CUSTOM_CHAR_TO_STATE_MAPPING", "CHAR(100)"), ("PARENT_ID", "INT")
```

Or in a more readable way:

#### Table TREE
| Column                      | Notes                                                        |
|:----------------------------|:-------------------------------------------------------------|
| TREE_ID                     | |
| NUM_TAXA                    | |
| TREE_LENGTH                 | |
| TREE_DIAMETER               | |
| TREE_HEIGHT                 | |
| BRANCH_LENGHT_MEAN          | |
| BRANCH_LENGHT_VARIANCE      | |
| OVERALL_NUM_ALIGNMENT_SITES | number of sites summed over all partitions |
| OVERALL_NUM_PATTERNS        | |
| OVERALL_GAPS                | proportion of gaps present in the sequences in percent |
| INVARIANT_SITES             | |
| RAXML_NG                    | boolean, true if tree was generated using RAxML-NG |
| OVERALL_NUM_PARTITIONS      | |
| MISSING_DATA_RATE           | available for partitioned data sets with presence/absence matrices |

#### Table PARTITION
| Column                      | Notes                                                        |
|:----------------------------|:-------------------------------------------------------------|
| PARENT ID                   |  ID of the tree this partition belongs to                    |
| PARTITION NUM               | |
| DATA TYPE                   |  DNA, AA, Binary, Unphased diploid genotypes, or Multistate  |
| MODEL                       | substitution model                                           |
| ALPHA                       | α shape parameter of the Γ model of rate heterogeneity       |
| RATE_AC, RATE_AG, RATE_AT, RATE_CG, RATE_CT, RATE_GT | only for the GTR model              |
| FREQ_A, FREQ_C, FREQ_G, FREQ_T | |
| NUM_ALIGNMENT_SITES         | |
| NUM_PATTERNS                | |
| GAPS                        | proportion of gaps present in the sequences in percent       |
| INVARIANT_SITES             | | 
| RATE_STR                    | only for RAxML-NG generated trees                            |
| STATIONARY_FREQ_STR         | only for RAxML-NG generated trees                            |
| PROPORTION_INVARIANT_SITES_STR | only for RAxML-NG generated trees                           |
| AMONG_SITE_RATE_HETEROGENEITY_STR | only for RAxML-NG generated trees                          |
| ASCERTAINMENT_BIAS_CORRECTION_STR | only for RAxML-NG generated trees                          |
| CUSTOM_CHAR_TO_STATE_MAPPING      | only for RAxML-NG generated trees                          |

## Generated Files

The following files could be generated when using `find` or `generate` operations in the directory specified by `-o` (if no directory is specified, a default is used).

| Filename                    | Description                                                  |
|:----------------------------|:-------------------------------------------------------------|
| `tree_best.newick`          | the anonymized "best tree" found by the RAxML tree inference |
| `log_0.txt`                 | the "relevant" parts of the RAxML output log                 |
| `model_0.txt`               | contains the inferred model parameters (file available if tree was inferred using RAxML-NG) |
| `tree_dict.json`            | a list of json dicts containing parsed log information (one dict per partition) |
| `iqr.pr_ab_matrix`          | for partitioned data sets this file contains a presence/absence matrix (where entries of the matrix denote whether for a sequence i and a partition p data is missing or not) |
| `template_modified.dawg`    | a Dawg configuration file which is used to generate sequences |
| `seq_[n].part[p].Fasta`     | MSA generated for partition p |
| `assembled_sequences.fasta` | concatenated partition MSAs |