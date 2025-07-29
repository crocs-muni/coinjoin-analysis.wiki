# WIP: False positives and negatives filtering

A heuristic detection of coinjoin transactions from on-chain data is error prone and results in both false positives (transactions which are not coinjoins) and negatives (missed real coinjoin transactions). Additional misclassifications happen when more specific _type _of coinjoin is established (e.g., Wasabi 1.0 (WW1), Wasabi 2.0 (WW2), Whirlpool (SW) or JoinMarket (JM) coinjoins). The error rate differs among different coinjoin designs. 

Note: we consider only equal output coinjoins (with one or more possible output denominations). We do not consider PayJoin style of transactions.  

## False positives filtering

We use the following multi-step detection:
1. Extraction of potential coinjoin transactions (using Dumplings) based primarily on equal outputs heuristic with additional limitations rules to decrease number of false positives (e.g., minimal number of inputs/outputs for Wasabi 2.0). We get set of candidate transactions for each coinjoin design (WW1, WW2, SW, JM). Additionally, corresponding _postmix_ (transactions spending outputs from candidate coinjoins) and premix (split of funds before mixing, only for SW) are extracted. 
2. Filtering of false positives in each set (e.g, WW2) separately, based on additional heuristics not present in previous steps (low rate of address reuse, high ratio of connectivity to other coinjoin transactions...).
3. Correction of pre-mix and postmix misclassifications (transactions initially placed as postmix while still being coinjoin instead).
4. Correction of design misclassifications: correctly identified coinjoins, but with misclassified type of coinjoin design (e.g, WW2 instead of JM). 

## False negatives
The primary source of false negatives (missed real coinjoins) is initial filtering (step 1., Dumplings) which will not add transaction into initial candidate set, typically due to application of additional limitation rules (e.g., less than 20 inputs for WW2 transaction). For WW1 and WW2 designs, the problem of false negatives seems to be limited only to small coordinators producing small coinjoins. For SW, coinjoin transactions are easily recognizable due to their specific structure (same number of inputs and outputs, no change outputs, specific output denomination, graph connectivity) and not misclassified as other designs. The most problematic design is JoinMarket (JM) without any fixed output denomination, variable number of inputs and outputs and occasional incidental appearance of its transactions as transactions from other designs (e.g., as WW2 or WW1). 

For now, we do not add any missing transactions in the later processing steps. We plan to add adjacent transactions passing coinjoin based on referenced inputs/outputs if they conform to expected coinjoin design structure, even if some (optional) heuristic initially rejected such transaction (e.g., not enough inputs for small WW2 coordinators).   


 