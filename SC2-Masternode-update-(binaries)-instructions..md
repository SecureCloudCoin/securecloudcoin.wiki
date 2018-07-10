# Backup your wallet.dat and private keys!

## Prerequisites

`apt install -y unrar && mkdir -p /tmp/sc2bin101 && cd /tmp/sc2bin101`

## Get binaries and prepare

`wget https://github.com/SecureCloudCoin/securecloudcoin/releases/download/v1.0.1/ubuntu.rar -O ubuntu.rar`

`unrar x ubuntu.rar`

`cd ubuntu`

`chmod +x securecloudcoin*`

## Update

`service SecureCloudCoin stop` #(if you installed via mninstall.sh you have it)

### Check this way there's actually no daemon running

`ps waux |grep -v grep|grep securecloudcoind`

### confirm there is no output, or:

`/usr/local/bin/securecloudcoin-cli stop`

`killall -9 securecloudcoind` multiple times, until output is `no process killed`

`mv -v securecloudcoin* /usr/local/bin`

## confirm you are running 1.0.1

`/usr/local/bin/securecloudcoin-cli --version `

### reload systemctl (if you installed via mninstall.sh you have it) and start services

`systemctl daemon-reload`

`service SecureClouCoin start`

# verify

## Wait for full sync: `RequestedMasternodeAssests: 999`

`watch securecloudcoin-cli mnsync status`

## Cleanup

`cd ~ && rm -rf /tmp/scbuild101`