## Dependencies
  - .NET Core 2.0 or higher.
  - Solidity compiler __v0.4.24__. Download the Solc binary for Mac OSX from [here](https://github.com/ethereum/solidity/releases/tag/v0.4.24). Place the executable `solc` in the **Tool** folder as `solc-mac`.
  - Corral verifier. Download and build the Corral sources from [here](https://github.com/boogie-org/corral
). Build Corral by following the [instructions for Linux](https://github.com/boogie-org/corral#building-and-running-corral-on-linux-using-mono). It has dependencies on [Z3](https://github.com/Z3Prover/z3) SMT solver and [Mono](https://www.mono-project.com).

<!---
(I need to test this) Optionally you can follow windows instruction and build using Visual Studio for Mac.
-->

## Build VeriSol
Enter the root directory of the VeriSol repository and run

`dotnet build Sources/SolToBoogie.sln`

## Run regressions
Assuming the root directory of the VeriSol repository is `$VeriSolPath`, run

`dotnet $VeriSolPath/Sources/SolToBoogieTest/bin/Debug/netcoreapp2.0/SolToBoogieTest.dll <Path To Corral Executable> $VeriSolPath`

All regressions are expected to pass.

