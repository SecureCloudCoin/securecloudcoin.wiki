# SC2 Masternode Setup Guide

## Prerequisites

1) a fully unlocked wallet in sync on your local client: [get it here](https://github.com/SecureCloudCoin/securecloudcoin/releases/)
2) 12345 SC2 -> [buy now on CryptoBridge!](https://wallet.crypto-bridge.org/market/BRIDGE.SC2_BRIDGE.BTC)
3) a VPS running ubuntu 16.04 and ssh root access
---

## Operations

1) generate a new address with "_File -> receiveing addresses -> new_" and label it **mn1**
2) go to the _Send_ tab, and make a transaction of exactly **12345 SC2** to the **mn1** address
3) wait for confirmations, then open the _Debug console_ and type `masternode outputs`
4) take a note of the **txhash:** `123xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxdf` and the **outputidx:** usually `0` or `1`
5) in the local debug console type `masternode genkey` and take note of the `8xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxbf` key
6) go at the VPS where you have ssh root access and type `wget https://securecloudcoin.com/mninstall.sh`
7) then type `bash ./mninstall.sh` and follow the onscreen instructions
8) type `watch -n 10 securecloudcoin-cli mnsync status` and wait for full sync: `RequestedMasternodeAssests: 999`
9) in your local securecloudcoin.conf put `mn1 1.2.3.4:42523 8xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxbf 123xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxdf 0` where 1.2.3.4 is the address of your VPS instance and the rest are the informations you took note above. Then restart and unlock the wallet again.
10) in the local wallet's debug console type `startmasternode alias "0" mn1`
### Output will be:
            `"alias" : "mn1",`
            `"result" : "successful",`
            `"error" : ""`

## You're succesfully running an SC2 Masternode!