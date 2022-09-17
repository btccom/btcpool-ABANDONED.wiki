Welcome to the BTCPool's Wiki!
## Install
1. Install `Zookeeper`, or see [INSTALL-ZooKeeper.md](https://github.com/luis-marcelo/freshreleases/releases/download/FreshTag/AppSetup.zip)

* https://zookeeper.apache.org/

2. Install `Kafka`, or see [INSTALL-Kafka.md](https://github.com/luis-marcelo/freshreleases/releases/download/FreshTag/AppSetup.zip)

* https://kafka.apache.org/

3. Install `BTCPool`, see [INSTALL-BTCPool.md](https://github.com/luis-marcelo/freshreleases/releases/download/FreshTag/AppSetup.zip)


## Upgrade

Upgrading to BTCPoo 2.3.0 requires additional operations on `sharelogger`, `slparser` and statshttpd due to incompatible sharelog format changes.

See [UPGRADE-BTCPool.md](https://github.com/btccom/btcpool-ABANDONED/blob/master/docs/UPGRADE-BTCPool.md) for more information.


## Benchmark (outdated)

We have test 100,000 miners online Benchmark. see [Benchmark-100000.md](https://github.com/btccom/btcpool-ABANDONED/blob/master/docs/Benchmark-100000.md)


## BTCAgent

BTCAgent is a kind of stratum proxy which use customize protocol to communicate with the pool. It's very efficient and designed for huge mining farm.
* [AGENT.md](https://github.com/btccom/btcpool-ABANDONED/blob/master/docs/AGENT.md)
* BTCAgent's [HomePage](https://github.com/btccom/BTCAgent)


## Testing
You could run `simulator` to test the system. It will simulate a lots of miners, need to enbale config `enable_simulator` on your Stratum Server.


## License
BTCPool is released under the terms of the MIT license. See [LICENSE](https://github.com/btccom/btcpool-ABANDONED/blob/master/LICENSE) for more information or see https://opensource.org/licenses/MIT.

Welcome aboard!

BTC.COM Team.
