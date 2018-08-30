# SC2 Masternode Setup Guide

## Prerequisites

1) a fully unlocked wallet in sync on your local client: [get it here](https://github.com/SecureCloudCoin/securecloudcoin/releases/)
2) 12345 SC2 -> [buy now on CryptoBridge!](https://wallet.crypto-bridge.org/market/BRIDGE.SC2_BRIDGE.BTC)
3) a VPS running ubuntu 16.04 and ssh root access
---

# WALLET COMMANDS
### 1.  Create an address named `MN1` and send `12345` coins to it. Wait for 16 confirmations. -> [buy now on CryptoBridge!](https://wallet.crypto-bridge.org/market/BRIDGE.SC2_BRIDGE.BTC)

### 2.  In debug console type: 
`masternode genkey`

Save the generated private key on notepad

Exemple: `8xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxbf`

### 3. In debug console type: 
`masternode outputs`

Save it on notepad.

Exemple:
`"txhash" : "fi62af6630d1ddf7c3d00b9f52a3ga7dc6cf819e05f04fff4cc1e1048607c5c9",`
`"outputidx" : 1`

### 4. Go to Tools - Open Masternode Configuration, type in your masternode info:
`ALIAS IP:PORT MasternodeGenkeyResult Txhash Outputidx`
Example: 

`MN1 49.111.111.11:42523 8xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxbf fi62af6630d1ddf7c3d00b9f52a3ga7dc6cf819e05f04fff4cc1e1048607c5c9 1`

### 5. Save and restart the wallet.

***

# VPS SETUP
### 1. Run each line one at a time in putty:
`wget -N https://securecloudcoin.com/mninstall.sh`

and then

`bash mninstall.sh`

### 2. You will be prompted to type **YES** to use precompiled binaries. **Type YES. In caps.**

_NOTE:  Expect the script to run 1H more if you don't type the full cap YES_
_Just open another console and type `top` to check what's going on_

### 3. You will be prompted for private key, paste it and hit enter.
(See above where you take note of the MN generated key)

When its done type: 
`watch securecloudcoin-cli getinfo`

Look at the Block number until the blocks catch up  with the current block. Check it out on our [Block Explorer](https://explorer.securecloudcoin.com/)
When synced, hit `CTRL + C` to quit the getinfo window.

### 4a. Go to your wallet on the Mastenodes tab. 
Click on the Start Missing button. That should work, if not you will start it manually:

### 4b. If the masternode is not starting: start it manually
Go to debug console  and type:
`startmasternode alias 0 <alias>`

Example: `startmasternode alias 0 MN1`

### 5. Go back to Putty and run the command:
`securecloudcoin-cli masternode status`

If you got status 4 then congratulations, your SC2 node is running fine.