# Dumplings setup and usage

## Dumplings code modifications

1. Perform desired Dumplings code change (*.cs)

2. Compile new binary: ```dotnet build Dumplings.sln -c Release``` or ```dotnet publish -c Release -r linux-x64 --self-contained true``` depending on target 

3. (Optional) Dumplings continue from the last processed block (```Dumplings/Dumplings.Cli/Scanner/LastProcessedBlockHeight.txt```). If changes require rerun scanning from a particular block (e.g., addition of new Ashigaru pool, not before block 899205), then modify ```LastProcessedBlockHeight.txt``` to the last block *before* first block of interest. Note that this will not start creating content of ```xxxCoinJoins.txt``` files from scratch, but will append data detected at the end of these files, creating duplicates in ```xxxCoinJoins.txt``` files. These duplicates can be simply removed in post-processing (e.g., coinjoin-analysis loads each line into dictionary records - duplicates will simply overwrite earlier inserts).  

4. (Optional) If a complete new rescan is required, then simply delete all files from ```Dumplings/Dumplings.Cli/Scanner/``` folder.

4. Rerun ```dotnet run -- sync   --rpcuser=<user> --rpcpassword=<pass>``` (or ```update-dumplings.sh``` if used)


### Addition of [Ashigaru pools](https://ashigaru.rs/news/announcement-whirlpool/) (operational from 05/2025)

The Ashigaru pools are a continuation of the Whirlpool project, with only some parameters changed, so their transactions will be collected by the Whirlpool detection algorithm. However, Ashigaru uses different pool sizes (0.25btc and 0.025btc), which need to be added to the `SamouraiPools` constant. 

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



### JoinMarket scanning

The Dumplings project already contains support for the detection of JoinMarket-like transactions, but several changes are required:
1. By default, Dumplings starts scanning from ```FirstWasabiBlock = 530500```, but JoinMarket coinjoins are present earlier. Dumplings contains constant ```FirstJoinMarketBlock = 392300``` but even that is too late according to blog post. Set starting height to ```FirstJoinMarketBlock =  355412``` (first known [joinmarket transaction](https://mempool.space/tx/2e2cd9204f97a2260ba5b1fd446f394eeff79daa973e37dd29794a9ee667bf64) ): and then set startingHeight  to this constant ```ulong startingHeight = Constants.FirstJoinMarketBlock ;```
2. Detection condition for Other equal-output coinjoins is too strict and excludes a significant number of (potential) JoinMarket conditions. Relaxed condition is ```... || mostFrequentEqualOutputCount == outputCount - mostFrequentEqualOutputCount + 1 ``` which corresponds to the sweep operation by Taker. 
3. Transactions detected by Dumplings are *not* JoinMarket specific, further filtering is required (inscriptions, too small numbers of same outputs...). We perform such filtering later in ```coinjoin-analysis::load_coinjoins()``` as described. 
4. The inclusion of earlier transactions than the default FirstWasabiBlock requires a complete rescan of the blockchain by Dumplings even if already scanned and synchronized (~20 hours in July 2025).
 
Required code changes:
```csharp
// Dumplings/Constants.cs

public const ulong FirstJoinMarketBlock = 355412;  // <------ 
```

```csharp
// Dumplings/Scanning/Scanner.cs

public async Task ScanAsync(bool rescan)
...
    ulong startingHeight = Constants.FirstJoinMarketBlock ; // <-----
    ulong height = startingHeight;
...
}
```

```csharp
// Dumplings/Scanning/Scanner.cs

public async Task ScanAsync(bool rescan)
...
  // IDENTIFY OTHER EQUAL OUTPUT COINJOIN LIKE TRANSACTIONS
  if (!isWasabi2Cj && !isWasabiCj && !isSamouraiCj)
  {
      isOtherCj =
      indistinguishableOutputs.Length == 1 // If it isn't, then it'd be likely a multidenomination CJ, which only Wasabi does.
      && (mostFrequentEqualOutputCount == outputCount - mostFrequentEqualOutputCount || mostFrequentEqualOutputCount == outputCount - mostFrequentEqualOutputCount + 1) // <------ 
      && outputs.Select(x => x.ScriptPubKey).Distinct().Count() >= mostFrequentEqualOutputCount // Otherwise more participants would be single actors which makes no sense.
      && inputs.Select(x => x.ScriptPubKey).Distinct().Count() >= mostFrequentEqualOutputCount // Otherwise more participants would be single actors which makes no sense.
      && inputValues.Max() <= mostFrequentEqualOutputValue + outputValues.Where(x => x != mostFrequentEqualOutputValue).Max() - Money.Coins(0.0001m); // I don't want to run expensive subset sum, so this is a shortcut to at least filter out false positives.
  }
...
}
```
