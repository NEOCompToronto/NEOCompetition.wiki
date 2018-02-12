# Steps

1. download source code of neondebug and neondebuggui  
https://github.com/NewEconoLab/neondebug

2. build neodebug

3. build neondebuggui  
tip: install .net framework developer pack if prompeted

4. change environment variable to add this version of neon into PATH

5. build smart contract and noticed that besides avm it generates abi, cs and map files with the same name

6. use neondebuggui to "check contract", it shows you the mapping between assembly and cs source (a functionality which may not interest us much)

7. download and build neon-gui-nel  
https://github.com/NewEconoLab/neo-gui-nel

8. replace its Chain and protocol.json, so that it points to our private chain

9. open wallet and test or invoke a previously deployed smart contract

10. use neondebuggui to "debug transaction", open the llvmhex file generated in the above step and see how the smart contract was executed

# Reference:

https://v.qq.com/x/page/r0537xvmwm1.html





