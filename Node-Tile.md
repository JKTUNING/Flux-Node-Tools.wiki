![Flux Node View - Node Tile](https://user-images.githubusercontent.com/26805518/196849074-b6d11edb-ecbe-4b51-b4f5-c23e04236976.PNG)

***

### `Flux Node Status`

Confirmed - the node is working properly and the node has been confirmed on the block chain.

Started - the node has been started in Zelcore but not yet confirmed on the blockchain.

Expired - the node missed it's last confirmation block because of either failed benchmarks or it wasn't online. To fix this you need to investigate why the node went offline and once fixed it must be restarted in Zelcore.

DOS - the node was started before it was ready and wasn't confirmed on the blockchain. The DOS timer lasts 180 blocks. You will not be able to restart the node until that timer is 0 and your issues with the node have been fixed.

***
### `Node Maintenance Window`

This is the amount of time you have to perform necessary maintenance on your node or network before your node is up to confirm on the blockchain (which is around 120 blocks).

Maintenance Window is calculated with this equation (120 - (currentHeight - lastConfirmedHeight)) * 2 