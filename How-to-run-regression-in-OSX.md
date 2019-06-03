

## Dependencies
 - .NET Core 2.2. Download and install the OSX version from [here](https://dotnet.microsoft.com/download/dotnet-core/2.2#sdk-2.2.106).
  - Solidity compiler __v0.4.24__. Download the Solc binary for Linux from [here](https://github.com/ethereum/solidity/releases/tag/v0.4.24). Place the executable `solc` in the **Tool** folder as `solc-mac`. `chmod +x solc-mac` to grant execution permission (if necessary)
  - Corral verifier. Since Corral is used as a git submodule and it in turn uses Boogie as a submodule, we run a recursive git submodule update command from the root folder
    ```
    git submodule update --recursive --init
    ```

    Make sure that `corral` and `corral/boogie` folders are populated and follow the [instructions for building Corral on Linux](https://github.com/boogie-org/corral#building-and-running-corral-on-linux-using-mono) (they also work for OSX).
    Note that it has dependencies on [Z3](https://github.com/Z3Prover/z3) SMT solver and [Mono](https://www.mono-project.com).

<!---
(I need to test this) Optionally you can follow windows instruction and build using Visual Studio for Mac.
-->

## Build VeriSol
Enter the root directory of the VeriSol repository and run

`dotnet build Sources/SolToBoogie.sln`

## Run regressions
Assuming the root directory of the VeriSol repository is `$VeriSolPath` (provide the full and not relative path), run

`dotnet $VeriSolPath/Sources/SolToBoogieTest/bin/Debug/netcoreapp2.2/SolToBoogieTest.dll $VeriSolPath/corral/bin/Debug/corral.exe $VeriSolPath $VeriSolPath/Test`

All regressions are expected to pass.

