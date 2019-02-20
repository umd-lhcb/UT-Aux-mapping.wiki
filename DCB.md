* `J3` is the connector on the DCB that connect DCB with (pathfinder/normal) backplanes.
* We are only interested in data GBTxs, which are labeled as `U{1-6}_IC2`.
* `GND` can be removed by requiring node `(J3, B3)` not in list.