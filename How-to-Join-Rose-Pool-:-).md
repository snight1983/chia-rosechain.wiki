### 1. 安装运行 chia-rosechain-pool，确保区块和钱包已经完整同步
###    Install and run chia-rosechain-pool to ensure that the block and wallet have been fully synchronized。


![](https://github.com/snight1983/chia-rosechain/blob/main/pic/1.png)



### 2. 添加农田，并在Plots tab 拷贝 Pool Key(旧plots) 或者 Pool Contract Address(新plots)
###    Add plots, and copy Pool Key (old plots) or Pool Contract Address (new plots) in the Plots tab 


eg， My 'Pool Key'              0x847f8da6eef5dc618b358ce15c07e7d103eef27aada2df45919b6f48eddbcb70b54796d8f679ab9972ddbead0547f8a6

eg， My 'Pool Contract Address' xcr1lh5k8uvqxvtdutauxpust8d4fycl4h7r27tqvmhz2ekhezvqkevsk7wxjk
![](https://github.com/snight1983/chia-rosechain/blob/main/pic/2.1.png)
![](https://github.com/snight1983/chia-rosechain/blob/main/pic/2.2.png)


### 3. 在 pool 分页 点击 +ADD A PlOT NFT,将拷贝的 "key or address" 黏贴到如图指定位置,如果此时想加入矿池子，则选择Connect to pool。点击CREATE ，然后就等待它成功创建吧。In the pool tab, click +ADD A PlOT NFT, and paste the copied "key or address" to the specified location as shown in the figure. If you want to join the mining pool at this time, select Connect to pool. Click CREATE, and then wait for it to be successfully created. 
![](https://github.com/snight1983/chia-rosechain/blob/main/pic/3.jpg)


### 4. 如果成功接入矿池运行一段时间，则显示如下图。If it is successfully connected to the mining pool to run for a period of time, the following figure will be displayed. 


![](https://github.com/snight1983/chia-rosechain/blob/main/pic/4.1.png)

![](https://github.com/snight1983/chia-rosechain/blob/main/pic/4.2.png)


### 5. 如果你喜欢solo 可以直接选择安装 或者编译 solo版本。If you like solo, you can directly choose to install or compile the solo version. 


### 6.  Rose的解决方案，具备矿工打包欺骗漏洞，没法直接防御多挖。这可以通过矿池P2P方式防御，考虑Rose只是个娱乐项目，先不防御，大家开开心心玩耍就好。
###     Rose 的矿池相对Chia，增加了白名单限制，具体见代码，如果您有一群要好的矿工小伙伴，可以自己联合起来建立个小矿池，大家联合种植吧。Rose's solution has vulnerabilities in miner packaging to deceive, and cannot directly defend against multi-mining. This can be defended by the P2P method of the mining pool. Considering Rose is just an entertainment project, don't defend it first, just play happily.
###      Compared with Chia, Rose’s mining pool has increased the whitelist restriction. See the code for details. If you have a group of good miners, you can join together to build a small mining pool. Let’s plant it together. 



