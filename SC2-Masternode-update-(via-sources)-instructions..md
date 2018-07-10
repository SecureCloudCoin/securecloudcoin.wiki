# Backup your wallet.dat and private keys!

## Prepare

`mkdir -p /tmp/sc2build101 && cd /tmp/sc2build101 && git clone https://github.com/SecureCloudCoin/securecloudcoin.git`

## Compile

`cd securecloudcoin`

`chmod +x ./autogen.sh`

`chmod +x ./share/genbuild.sh`

`chmod +x ./src/leveldb/build_detect_platform`

`./autogen.sh`

`./configure`

`./make`

## Update

`service SecureCloudCoin stop` #(if you installed via mninstall.sh you have it)

### Check this way there's actually no daemon running

`ps waux |grep -v grep|grep securecloudcoind`

### confirm there is no output, or 

`/usr/local/bin/securecloudcoin-cli stop`

`killall -9 securecloudcoind` multiple times, until output is `no process killed`

`./make install`

### confirm you are running 1.0.1

`/usr/local/bin/securecloudcoind --version`

### reload systemctl (if you installed via mninstall.sh you have it) and start services

`systemctl daemon-reload`

`service SecureCloudCoin start`

## Wait for full sync: `RequestedMasternodeAssests: 999`

`watch securecloudcoin-cli mnsync status`

## Cleanup

`cd ~ && rm -rf /tmp/scbuild101`