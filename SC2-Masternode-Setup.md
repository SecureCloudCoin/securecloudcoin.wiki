# SC2 Masternode Setup Guide

## Prerequisites

1) a wallet in sync on your local client: [get it here](https://github.com/SecureCloudCoin/securecloudcoin/releases/)
2) 12345 SC2 -> [buy now in presale!](https://bitcointalk.org/index.php?topic=4597563.msg41497230#msg41497230)
3) a VPS running ubuntu 16.04 and ssh root access
---

## Operations

1) fully unlock your local wallet
2) generate a new address with "_File -> receiveing addresses -> new_" and label it **mn1**
3) go to the _Send_ tab, and make a transaction of exactly **12345 SC2** to the **mn1** address
4) wait for confirmations, then open the _Debug console_ and type `masternode outputs`
5) take a note of the **txhash:** `123xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxdf` and the **outputidx:** usually `0` or `1`
6) in the local debug console type `masternode genkey` and take note of the `8xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxbf` key
7) go at the VPS where you have ssh root access and type `wget https://securecloudcoin.com/mninstall.sh`
8) then type `bash ./mninstall.sh` and follow the onscreen instructions
9) type `watch -n 10 securecloudcoin-cli mnsync status` and wait for full sync: `RequestedMasternodeAssests: 999`
10) go again at the local wallet's debug console and type `startmasternode alias "0" mn1`

### Output will be:
            `"alias" : "mn1",`
            `"result" : "successful",`
            `"error" : ""`

## You're succesfully running an SC2 Masternode!