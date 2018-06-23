1. Clone SourceCode from hexcoin-core to your server
2. cd into it
3. Install required libs.
`sudo apt-get install build-essential libssl-dev libdb-dev libdb++-dev libboost-all-dev git libssl1.0.0-dbg`
and
`sudo apt-get install libdb-dev libdb++-dev libboost-all-dev libminiupnpc-dev libminiupnpc-dev libevent-dev libcrypto++-dev libgmp3-dev`
4. create `obj/` folder in `src/` (see https://github.com/hexcoin-base/hexcoin-core/issues/1)
5. run `make -f makefile.unix RELEASE=1` in `src/` folder