In this page, we describe some of the options that are not exercised by default. 

# Install VeriSol
Follow instructions [INSTALL.md](https://github.com/microsoft/verisol/blob/master/INSTALL.md)

# Run VeriSol
Assuming *VeriSol.exe* is in your path. Change current directory to **Test\regressions** folder. 

## Modeling unknown fallback functions as callbacks
The following example illustrates a specification that is violated in the presence of reentrancy. The `/stubModel:callback` uses a model of the environment where a *fallback* function of an unknown dynamic type can call back into the callers public APIs. 

```
VeriSol.exe DAO-demo.sol SimpleDAO /stubModel:callback
```

## Modular arithmetic
The ERC20 [OpenZeppelin implementation](https://github.com/OpenZeppelin/openzeppelin-contracts/blob/master/contracts/token/ERC20/ERC20.sol) optimizes the check for enough balance in *_transfer* through the use of SafeMath.sol. The following example shows a specification that breaks when SafeMath is not used. The `ignoreMethod` are needed as VeriSol is unable to rule out some disjointness between a nested mapping and an array. Related to issue [188](https://github.com/microsoft/verisol/issues/188)
```
VeriSol.exe ERC20-demo.sol ERC20 /ignoreMethod:approve@ERC20 /ignoreMethod:transferFrom@ERC20 /ignoreMethod:increaseAllowance@ERC20 /ignoreMethod:decreaseAllowance@ERC20 /useModularArithmetic	
```

## Scalable counterexample finding for AssetTransfer
The following example shows that the default bound on the number of transactions considered for finding a specification violation may not suffice, and the bound may need to be increased. 
```
VeriSol.exe A__AssetTransfer_Workbench.sol AssetTransferWrper /txBound:7
```