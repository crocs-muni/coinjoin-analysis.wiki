# Dumplings setup and usage

## Dumplings code modifications

1. Perform desired Dumplings code change (*.cs)

2. Compile new binary: ```dotnet build Dumplings.sln -c Release```  

3. (Optional) Dumplings continue from last processed block (Dumplings/Dumplings.Cli/Scanner/LastProcessedBlockHeight.txt). If changes require rerun scanning from a particular block (e.g., addition of new Ashigaru pool, not before block 899205), then modify LastProcessedBlockHeight.txt to the last block *before* first block of interest. Note that this will not start creating content of xxxCoinJoins.txt files from scratch, but will append data detected at the end of these files, creating duplicates in xxxCoinJoins.txt files. These duplicates can be simply removed in post-processing (e.g., coinjoin-analysis loads each line into dictionary records - duplicates will simply overwrite earlier insert).  

4. Rerun ```dotnet run -- sync   --rpcuser=<user> --rpcpassword=<pass>``` (or ```update-dumplings.sh``` if used)


### Addition of [Ashigaru pools](https://ashigaru.rs/news/announcement-whirlpool/) (operational from 05/2025)

The Ashigaru pools are continuation of Whirlpool project with only some parameters changed, so their transactions will be collected by Whirlpool detection algorithm. However, Ashigaru uses different pool sizes (0.25btc and 0.025btc) which needs to be added to ```SamouraiPools``` constant. 

Required code changes:
```csharp
// Dumplings/Constants.cs

public static IEnumerable<Money> SamouraiPools = new Money[]
{
    Money.Coins(0.001m), // Samourai pools
    Money.Coins(0.01m),  // Samourai pools
    Money.Coins(0.05m),  // Samourai pools
    Money.Coins(0.5m),   // Samourai pools
    Money.Coins(0.25m),  // Ashigaru pools <-----
    Money.Coins(0.025m)  // Ashigaru pools <-----
};
```
