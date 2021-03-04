# RESTClient

``` swift
public struct RESTClient
```

## Initializers

### `init(url:httpClient:)`

``` swift
public init(url: String, httpClient: HTTPClient)
```

## Methods

### `abciInfo(id:)`

``` swift
public func abciInfo(id: Int) throws -> EventLoopFuture<RESTResponse<ABCIInfoResponse>>
```

### `abciQuery(id:params:)`

``` swift
public func abciQuery<ParamsPayload: Codable, ResponsePayload: Codable>(id: Int, params: RequestQuery<ParamsPayload>) throws -> EventLoopFuture<RESTResponse<ResponseQuery<ResponsePayload>>>
```

### `block(id:params:)`

``` swift
public func block(id: Int, params: BlockParameters) throws -> EventLoopFuture<RESTResponse<BlockResponse>>
```

### `blockByHash(id:params:)`

``` swift
public func blockByHash(id: Int, params: BlockByHashParameters) throws -> EventLoopFuture<RESTResponse<BlockByHashResponse>>
```

### `blockResults(id:params:)`

``` swift
public func blockResults(id: Int, params: BlockResultsParameters) throws -> EventLoopFuture<RESTResponse<BlockResultsResponse>>
```

### `blockchain(id:params:)`

``` swift
public func blockchain(id: Int, params: BlockchainParameters) throws -> EventLoopFuture<RESTResponse<BlockchainResponse>>
```

### `broadcastEvidence(id:params:)`

``` swift
public func broadcastEvidence(id: Int, params: BroadcastEvidenceParameters) throws -> EventLoopFuture<RESTResponse<BroadcastEvidenceResponse>>
```

### `broadcastTransactionAsync(id:params:)`

``` swift
public func broadcastTransactionAsync(id: Int, params: BroadcastTransactionAsyncParameters) throws -> EventLoopFuture<RESTResponse<BroadcastTransactionAsyncResponse>>
```

### `broadcastTransactionCommit(id:params:)`

``` swift
public func broadcastTransactionCommit(id: Int, params: BroadcastTransactionCommitParameters) throws -> EventLoopFuture<RESTResponse<BroadcastTransactionCommitResponse>>
```

### `broadcastTransactionSync(id:params:)`

``` swift
public func broadcastTransactionSync(id: Int, params: BroadcastTransactionSyncParameters) throws -> EventLoopFuture<RESTResponse<BroadcastTransactionSyncResponse>>
```

### `checkTransaction(id:params:)`

``` swift
public func checkTransaction(id: Int, params: CheckTransactionParameters) throws -> EventLoopFuture<RESTResponse<CheckTransactionResponse>>
```

### `commit(id:params:)`

``` swift
public func commit(id: Int, params: CommitParameters) throws -> EventLoopFuture<RESTResponse<CommitResponse>>
```

### `consensusParameters(id:params:)`

``` swift
public func consensusParameters(id: Int, params: ConsensusParametersParameters) throws -> EventLoopFuture<RESTResponse<ConsensusParametersResponse>>
```

### `consensusState(id:)`

``` swift
public func consensusState(id: Int) throws -> EventLoopFuture<RESTResponse<ConsensusStateResponse>>
```

### `dumpConsensusState(id:)`

``` swift
public func dumpConsensusState(id: Int) throws -> EventLoopFuture<RESTResponse<DumpConsensusStateResponse>>
```

### `genesis(id:)`

``` swift
public func genesis(id: Int) throws -> EventLoopFuture<RESTResponse<GenesisResponse>>
```

### `health(id:)`

``` swift
public func health(id: Int) throws -> EventLoopFuture<RESTResponse<HealthResponse>>
```

### `netInfo(id:)`

``` swift
public func netInfo(id: Int) throws -> EventLoopFuture<RESTResponse<NetInfoResponse>>
```

### `numUnconfirmedTransactions(id:)`

``` swift
public func numUnconfirmedTransactions(id: Int) throws -> EventLoopFuture<RESTResponse<NumUnconfirmedTransactionsResponse>>
```

### `status(id:)`

``` swift
public func status(id: Int) throws -> EventLoopFuture<RESTResponse<StatusResponse>>
```

### `subscribe(id:params:)`

``` swift
public func subscribe(id: Int, params: SubscribeParameters) throws -> EventLoopFuture<RESTResponse<SubscribeResponse>>
```

### `transaction(id:params:)`

``` swift
public func transaction(id: Int, params: TransactionParameters) throws -> EventLoopFuture<RESTResponse<TransactionResponse>>
```

### `transactionSearch(id:params:)`

``` swift
public func transactionSearch(id: Int, params: TransactionSearchParameters) throws -> EventLoopFuture<RESTResponse<TransactionSearchResponse>>
```

### `unconfirmedTransactions(id:params:)`

``` swift
public func unconfirmedTransactions(id: Int, params: UnconfirmedTransactionsParameters) throws -> EventLoopFuture<RESTResponse<UnconfirmedTransactionsResponse>>
```

### `unsubscribe(id:params:)`

``` swift
public func unsubscribe(id: Int, params: UnsubscribeParameters) throws -> EventLoopFuture<RESTResponse<UnsubscribeResponse>>
```

### `unsubscribeAll(id:)`

``` swift
public func unsubscribeAll(id: Int) throws -> EventLoopFuture<RESTResponse<UnsubscribeAllResponse>>
```

### `validators(id:params:)`

``` swift
public func validators(id: Int, params: ValidatorsParameters) throws -> EventLoopFuture<RESTResponse<ValidatorsResponse>>
```
