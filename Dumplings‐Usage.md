# Dumplings setup and usage

## Dumplings modifications

### Addition of [Ashigaru pools](https://ashigaru.rs/news/announcement-whirlpool/) (operational from 05/2025)
1. Perform desired Dumplings code change (*.cs)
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
2. Compile new binary: ```dotnet build Dumplings.sln -c Release```  

3. (Optional) Dumplings continue from last processed block (Dumplings/Dumplings.Cli/Scanner/LastProcessedBlockHeight.txt). If changes require rerun scanning from a particular block (e.g., addition of new Ashigaru pool, not before block 899205), then modify LastProcessedBlockHeight.txt to the last block *before* first block of interest. 

3. Rerun ```dotnet run -- sync   --rpcuser=<user> --rpcpassword=<pass>``` (or ```update-dumplings.sh``` if used)

