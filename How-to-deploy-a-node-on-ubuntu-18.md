Download last release here: https://github.com/paprika-network/paprikacoin/releases/tag/v1.1.3

unzip the content and move file paprikacoind and paprikacoin-cli to folder/usr/bin, then chmod +x both

install dependencies:

sudo apt-get install build-essential libtool autotools-dev automake pkg-config libssl-dev libevent-dev bsdmainutils python3

sudo apt-get install libboost-all-dev

sudo apt-get install software-properties-common


sudo add-apt-repository ppa:bitcoin/bitcoin


sudo apt-get update


sudo apt-get install libdb4.8-dev libdb4.8++-dev

sudo apt-get install libminiupnpc-dev

sudo apt-get install libzmq3-dev

if you need also gui:

sudo apt-get install libqt5gui5 libqt5core5a libqt5dbus5 qttools5-dev qttools5-dev-tools libprotobuf-dev protobuf-compiler

go on root and start daemon with paprikacoind -daemon

open ports if needed

ufw allow 9898 and 9899

