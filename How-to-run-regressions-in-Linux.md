## Dependencies
  - .NET Core 2.0 or higher.
  - Corral verifier. Download and build the Corral sources from [here](https://github.com/boogie-org/corral
).

## Build VeriSol
Enter the root directory of the VeriSol repository and run

`dotnet build Sources/SolToBoogie.sln`

## Run regressions
Assuming the root directory of the VeriSol repository is `$VeriSolPath`, run

`dotnet $VeriSolPath/Sources/SolToBoogieTest/bin/Debug/netcoreapp2.0/SolToBoogieTest.dll <Path To Corral Executable> $VeriSolPath`

All regressions are expected to pass.

