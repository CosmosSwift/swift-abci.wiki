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
public func abciInfo(id: Int) -> EventLoopFuture<RESTResponse<ABCIInfoResponse>>
```

### `abciQuery(id:parameters:)`

``` swift
public func abciQuery<RequestPayload: Codable, ResponsePayload: Codable>(id: Int, parameters: ABCIQueryParameters<RequestPayload>) -> EventLoopFuture<RESTResponse<ABCIQueryResponse<ResponsePayload>>>
```

### `block(id:params:)`

``` swift
public func block(id: Int, params: BlockParameters) -> EventLoopFuture<RESTResponse<BlockResponse>>
```

### `blockByHash(id:params:)`

``` swift
public func blockByHash(id: Int, params: BlockByHashParameters) -> EventLoopFuture<RESTResponse<BlockByHashResponse>>
```

### `blockchain(id:params:)`

``` swift
public func blockchain(id: Int, params: BlockchainParameters) -> EventLoopFuture<RESTResponse<BlockchainResponse>>
```

### `blockResults(id:params:)`

``` swift
public func blockResults(id: Int, params: BlockResultsParameters) -> EventLoopFuture<RESTResponse<BlockResultsResponse>>
```

### `broadcastEvidence(id:params:)`

``` swift
public func broadcastEvidence(id: Int, params: BroadcastEvidenceParameters) -> EventLoopFuture<RESTResponse<BroadcastEvidenceResponse>>
```

### `broadcastTransactionAsync(id:params:)`

``` swift
public func broadcastTransactionAsync(id: Int, params: BroadcastTransactionAsyncParameters) -> EventLoopFuture<RESTResponse<BroadcastTransactionAsyncResponse>>
```

### `broadcastTransactionCommit(id:params:)`

``` swift
public func broadcastTransactionCommit(id: Int, params: BroadcastTransactionCommitParameters) -> EventLoopFuture<RESTResponse<BroadcastTransactionCommitResponse>>
```

### `broadcastTransactionSync(id:params:)`

``` swift
public func broadcastTransactionSync(id: Int, params: BroadcastTransactionSyncParameters) -> EventLoopFuture<RESTResponse<BroadcastTransactionSyncResponse>>
```

### `checkTransaction(id:params:)`

``` swift
public func checkTransaction(id: Int, params: CheckTransactionParameters) -> EventLoopFuture<RESTResponse<CheckTransactionResponse>>
```

### `commit(id:params:)`

``` swift
public func commit(id: Int, params: CommitParameters) -> EventLoopFuture<RESTResponse<CommitResponse>>
```

### `consensusParameters(id:params:)`

``` swift
public func consensusParameters(id: Int, params: ConsensusParametersParameters) -> EventLoopFuture<RESTResponse<ConsensusParametersResponse>>
```

### `consensusState(id:)`

``` swift
public func consensusState(id: Int) -> EventLoopFuture<RESTResponse<ConsensusStateResponse>>
```

### `dumpConsensusState(id:)`

``` swift
public func dumpConsensusState(id: Int) -> EventLoopFuture<RESTResponse<DumpConsensusStateResponse>>
```

### `genesis(id:)`

``` swift
public func genesis(id: Int) -> EventLoopFuture<RESTResponse<GenesisResponse>>
```

### `health(id:)`

``` swift
public func health(id: Int) -> EventLoopFuture<RESTResponse<HealthResponse>>
```

### `netInfo(id:)`

``` swift
public func netInfo(id: Int) -> EventLoopFuture<RESTResponse<NetInfoResponse>>
```

### `numUnconfirmedTransactions(id:)`

``` swift
public func numUnconfirmedTransactions(id: Int) -> EventLoopFuture<RESTResponse<NumUnconfirmedTransactionsResponse>>
```

### `status(id:)`

``` swift
public func status(id: Int) -> EventLoopFuture<RESTResponse<StatusResponse>>
```

### `subscribe(id:params:)`

``` swift
public func subscribe(id: Int, params: SubscribeParameters) -> EventLoopFuture<RESTResponse<SubscribeResponse>>
```

### `transaction(id:params:)`

``` swift
public func transaction(id: Int, params: TransactionParameters) -> EventLoopFuture<RESTResponse<TransactionResponse>>
```

### `transactionSearch(id:params:)`

``` swift
public func transactionSearch(id: Int, params: TransactionSearchParameters) -> EventLoopFuture<RESTResponse<TransactionSearchResponse>>
```

### `unconfirmedTransactions(id:params:)`

``` swift
public func unconfirmedTransactions(id: Int, params: UnconfirmedTransactionsParameters) -> EventLoopFuture<RESTResponse<UnconfirmedTransactionsResponse>>
```

### `unsubscribe(id:params:)`

``` swift
public func unsubscribe(id: Int, params: UnsubscribeParameters) -> EventLoopFuture<RESTResponse<UnsubscribeResponse>>
```

### `unsubscribeAll(id:)`

``` swift
public func unsubscribeAll(id: Int) -> EventLoopFuture<RESTResponse<UnsubscribeAllResponse>>
```

### `validators(id:params:)`

``` swift
public func validators(id: Int, params: ValidatorsParameters) -> EventLoopFuture<RESTResponse<ValidatorsResponse>>
```
