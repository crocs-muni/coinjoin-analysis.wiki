# WIP: False positives and negatives filtering

A heuristic detection of coinjoin transactions from on-chain data is error prone and results in both false positives (transactions which are not coinjoins) and negatives (missed real coinjoin transactions). Additional misclassifications happen when more specific _type _of coinjoin is established (e.g., Wasabi 1.0 (WW1), Wasabi 2.0 (WW2), Whirlpool (SW) or JoinMarket (JM) coinjoins). The error rate differs among different coinjoin designs. 

Note: we consider only equal output coinjoins (with one or more possible output denominations). We do not consider PayJoin style of transactions.  

## False positives filtering

We use the following multi-step detection:
1. Extraction of potential coinjoin transactions (using Dumplings) based primarily on equal outputs heuristic with additional limitations rules to decrease number of false positives (e.g., minimal number of inputs/outputs for Wasabi 2.0). We get set of candidate transactions for each coinjoin design (WW1, WW2, SW, JM). Additionally, corresponding _postmix_ (transactions spending outputs from candidate coinjoins) and premix (split of funds before mixing, only for SW) are extracted. 
2. Filtering of false positives in each set (e.g, WW2) separately, based on additional heuristics not present in previous steps (low rate of address reuse, high ratio of connectivity to other coinjoin transactions...).
3. Correction of pre-mix and postmix misclassifications (transactions initially placed as postmix while still being coinjoin instead).
4. Correction of design misclassifications: correctly identified coinjoins, but with misclassified type of coinjoin design (e.g, WW2 instead of JM). 


## False positives restoration
Initial Dumplings classification of coinjoin design may insert coinjoin transaction into the output files of an incorrect coinjoin type (e.g., JoinMarket transaction with equal output value around 0.1btc is placed into Wasabi 1 files). Such transactions are later classified as false positives, but are already missing from Dumpling's output files for JoinMarket transactions (e.g., OtherCoinJoins.txt and OtherCoinJoinPostMixTxs.txt), resulting in false negatives. To compensate, we first process Wasabi 1 and Wasabi 2 coinjoins, detect false positives, and return these into input files for JoinMarket processing. For Wasabi 1, we additionally do consider all non-zkSNACKs coinjoins as potential false positives and propagate it to JoinMarket processing.
   
The concrete steps are (```--env_vars="RESTORE_FALSE_POSITIVES_FOR_OTHERS=True"```):
1. Completely process WW1 and WW2 coinjoins, including detection of false positives (expected to be done before calling ```RESTORE_FALSE_POSITIVES_FOR_OTHERS```), 
2. Collect false positives from WW1 (```wasabi1_false_filtered_cjtxs.json```, ```wasabi1/false_filtered_cjtxs_manual.json```, ```wasabi1_others/coinjoin_tx_info.json```) and WW2, extract corresponding records from Dumplings artifacts (of WW1 and WW2) and store it as input for JoinMarket processing (e.g., ```OtherCoinJoins.txt.from_wasabi1```)
3. Loading function of Dumplings artifacts is modified to accept not only ```OtherCoinJoins.txt``` but also all files with ```OtherCoinJoins.txt.*``` as a prefix (e.g., ```OtherCoinJoins.txt.from_wasabi1``` and ```OtherCoinJoins.txt.from_wasabi2```). Similarly for postmix transactions. 
4. JoinMarket processing is fully performed from original Dumplings **and** restored WW1+WW2 false positives.  

Evaluation performed on 2025-08-10 showed the following impact of false positives restoration on JoinMarket results:
| Stat | # | note |
|:---------|:---------:|:---------|
| Total coinjoins **before** false positives restoring | **20584** | Processed filtering coinjoins using original Dumplings files only |
| Total coinjoins **after** false positives restoring | **22116** | Processed filtering coinjoins using original and restored Dumplings files (~7.4% increase) |
| Fresh inputs **before** false positives restoring | 578738.6 btc |  |
| Fresh inputs **after** false positives restoring | 610830.1 btc |  ~5.5% increase |
| Unmoved outputs **before** false positives restoring | 7943.1 btc |  |
| Unmoved outputs **after** false positives restoring | 8211.5 btc | ~3.4% increase  |
| Candidate coinjoins moved from WW1 to Others | 1682 |  |
| Candidate coinjoins moved from WW2 to Others | 1120 |  |


## False negatives
The primary source of false negatives (missed real coinjoins) is initial filtering (step 1., Dumplings) which will not add transaction into initial candidate set, typically due to application of additional limitation rules (e.g., less than 20 inputs for WW2 transaction). For WW1 and WW2 designs, the problem of false negatives seems to be limited only to small coordinators producing small coinjoins. For SW, coinjoin transactions are easily recognizable due to their specific structure (same number of inputs and outputs, no change outputs, specific output denomination, graph connectivity) and not misclassified as other designs. The most problematic design is JoinMarket (JM) without any fixed output denomination, variable number of inputs and outputs and occasional incidental appearance of its transactions as transactions from other designs (e.g., as WW2 or WW1). 

For now, we do add missing transactions for JoinMarket design from identified false positives of WW1 and WW2 as described [here](https://github.com/crocs-muni/coinjoin-analysis/wiki/WIP:-False-positives-and-negatives#false-positives-restoration) 

We plan to add adjacent transactions passing coinjoin based on referenced inputs/outputs if they conform to expected coinjoin design structure, even if some (optional) heuristic initially rejected such transaction (e.g., not enough inputs for small WW2 coordinators).   


 