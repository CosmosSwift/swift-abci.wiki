# ABCIApplication

ABCI apps should comply to the following protocol

``` swift
public protocol ABCIApplication
```

## Requirements

## initChain(\_:\_:\_:\_:\_:)

Called only once usually at genesis or when blockheight == 0
see info()

``` swift
func initChain(_ time: Date, _ chainId: String, _ consensusParams: ConsensusParams, _ updates: [ValidatorUpdate], _ appStateBytes: Data) -> ResponseInitChain
```

### Parameters

  - time: - time: The time of initialisation.
  - chainId: - chainId: The unique identifier of the chain.
  - consensusParams: - consensusParams: Starting Consensus Parameters.
  - updates: - updates: Array of Validator Updates.
  - appStateBytes: - appStateBytes: Initial application state.

### Returns

The message sent with the command.

## info(\_:\_:\_:)

Called by ABCI when the app first starts. A stateful application
should alway return the last blockhash and blockheight to prevent Tendermint
replaying from the beginning. If blockheight == 0, Tendermint will call init\_chain

``` swift
func info(_ version: String, _ blockVersion: UInt64, _ p2pVersion: UInt64) -> ResponseInfo
```

### Parameters

  - version: - version: The message to echo.
  - blockVersion: - blockVersion: The message to echo.
  - p2pVersion: - p2pVersion: The message to echo.

### Returns

The message sent with the command.

## echo(\_:)

Echos the provided message through the Redis instance.

``` swift
func echo(_ message: String) -> ResponseEcho
```

### Parameters

  - message: - message: The message to echo.

### Returns

The message sent with the command.

## flush()

Flushes the server.
Usually sent after every message.

``` swift
func flush()
```

## setOption(\_:\_:)

Can be used to set key value pairs in storage. Not always used.

``` swift
func setOption(_ key: String, _ value: String) -> ResponseSetOption
```

### Parameters

  - key: - key:
  - value: - value:

### Returns

## deliverTx(\_:)

Process the tx and apply state changes.
This is called via the consensus connection.
A non-zero response code implies an error and will reject the tx

``` swift
func deliverTx(_ tx: Data) -> ResponseDeliverTx
```

### Parameters

  - tx: - tx:

### Returns

## checkTx(\_:)

Use to validate incoming transactions.  If Result.ok is returned,
the Tx will be added to Tendermint's mempool for consideration in a block.
A non-zero response code implies an error and will reject the tx

``` swift
func checkTx(_ tx: Data) -> ResponseCheckTx
```

### Parameters

  - tx: - tx:

### Returns

## query(\_:)

This is commonly used to query the state of the application.
A non-zero 'code' in the response is used to indicate and error.

``` swift
func query(_ q: Query) -> ResponseQuery
```

### Parameters

  - q: - q:

### Returns

## beginBlock(\_:\_:\_:\_:)

Called during the consensus process.  The overall flow is:
begin\_block()
for each tx:
deliver\_tx(tx)
end\_block()
commit()

``` swift
func beginBlock(_ hash: Data, _ header: Header, _ lastCommitInfo: LastCommitInfo, _ byzantineValidators: [Evidence]) -> ResponseBeginBlock
```

### Parameters

  - hash: - hash:
  - header: - header:
  - lastCommitInfo: - lastCommitInfo:
  - byzantineValidators: - byzantineValidators:

### Returns

## endBlock(\_:)

Called at the end of processing. If this is a stateful application
you can use the height from here to record the last\_block\_height
Consensus parameters update

``` swift
func endBlock(_ height: Int64) -> ResponseEndBlock
```

### Parameters

  - height: - height:

### Returns

## commit()

Called to get the result of processing transactions.  If this is a
stateful application using a Merkle Tree, this method should return
the root hash of the Merkle Tree in the Result data field

``` swift
func commit() -> ResponseCommit
```

### Returns
