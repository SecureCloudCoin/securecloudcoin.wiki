# WALLET COMMANDS
1.  Create a wallet named `MN1` and send `12345` coins to it. Wait for 16 confirmations. -> [buy now on CryptoBridge!](https://wallet.crypto-bridge.org/market/BRIDGE.SC2_BRIDGE.BTC)

### 2.  In debug console type: 
`masternode genkey`

Save the generated private key on notepad

### 3. In debug console type: 
`masternode outputs`

Save it on notepad.

### 4. Go to Tools - Open Masternode Configuration, type in your masternode info:
`ALIAS IP:PORT PRIVATEKEY MASTERNODEOUTPUT INDEX`
Example: 

`MN1 49.111.111.11:42523 GBHXXXXXXXXXXXXXXXXXXXJHGT HYTXXXXXXXXXXXXXXXXXHHYGF 1`

### 5. Save and restart wallet.

***

# VPS SETUP
### 1. Run each line one at a time in putty:
`wget -N https://securecloudcoin.com/mninstall.sh`
`bash mninstall.sh`

### 2. You will be prompted to type **YES** to use precompiled binaries. **Type YES. In caps.**

_NOTE:  Expect the script to run 1H more if you don't type the full cap YES_
_Just open another console and type top to check what's going on_

### 3. You will be prompted for private key, paste it and hit enter.
(See above how to get private key)

When its done type: 
`securecloudcoin-cli getinfo`

Look at the Blocks number, keep running the command until the blocks catch up  with the current block. Check the current block on the explorer: [Block Explorer](https://explorer.securecloudcoin.com/)

### 4. Now run:
`securecloudcoin-cli masternode status`

### 5a. If masternode has not started go to your wallet to the Mastenodes tab. 
Click on the button Start Missing. That should work if not you will start it manually.

### 5b. If the masternode is not starting: start MN manually
Go to debug console  and type:
`startmasternode alias 0 <alias>`

Example: `startmasternode alias 0 MN1`

### 6. Go back to Putty and run the command:
`securecloudcoin-cli masternode status`

If you got status 4 then congratulations your node is running well 