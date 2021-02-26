# Types

  - [RequestApplySnapshotChunk](./RequestApplySnapshotChunk):
    The application can choose to refetch chunks and/or ban P2P peers as appropriate.
    Tendermint will not do this unless instructed by the application.
  - [ResponseApplySnapshotChunk](./ResponseApplySnapshotChunk):
    The application can choose to refetch chunks and/or ban P2P peers as appropriate.
    Tendermint will not do this unless instructed by the application.
  - [ResponseApplySnapshotChunk.Result](./ResponseApplySnapshotChunk_Result)
  - [RequestBeginBlock](./RequestBeginBlock)
  - [ResponseBeginBlock](./ResponseBeginBlock):
    Signals the beginning of a new block.
  - [RequestCheckTx](./RequestCheckTx)
  - [ResponseCheckTx](./ResponseCheckTx):
    Technically optional, since `CheckTx` is not involved in processing blocks.
    The transactions may come from an external user or another node.
    `CheckTx` need not execute the transaction in full, but rather a light-weight
    yet stateful validation, like checking signatures and account balances,
    but not running code in a virtual machine.
    Transactions where `ResponseCheckTx.code` is not zero will be rejected.
    They will not be broadcasted to other nodes or included in a proposal block.
  - [ResponseCommit](./ResponseCommit):
    Persists the application state.
  - [RequestDeliverTx](./RequestDeliverTx)
  - [ResponseDeliverTx](./ResponseDeliverTx):
    Executes transactions in full.
  - [RequestEcho](./RequestEcho):
    Echoes a string to test an abci client/server implementation.
  - [ResponseEcho](./ResponseEcho):
    Echoes a string to test an abci client/server implementation.
  - [RequestEndBlock](./RequestEndBlock)
  - [ResponseEndBlock](./ResponseEndBlock)
  - [RequestInfo](./RequestInfo)
  - [ResponseInfo](./ResponseInfo):
    Returns information about the application state.
  - [RequestInitChain](./RequestInitChain)
  - [ResponseInitChain](./ResponseInitChain):
    Initializes the chain.
  - [ResponseListSnapshots](./ResponseListSnapshots):
    Used during state sync to discover available snapshots on peers.
  - [RequestLoadSnapshotChunk](./RequestLoadSnapshotChunk):
    Used during state sync to retrieve snapshot chunks from peers.
  - [ResponseLoadSnapshotChunk](./ResponseLoadSnapshotChunk):
    Used during state sync to retrieve snapshot chunks from peers.
  - [RequestOfferSnapshot](./RequestOfferSnapshot)
  - [ResponseOfferSnapshot](./ResponseOfferSnapshot):
    `OfferSnapshot` is called when bootstrapping a node using state sync.
    The application may accept or reject snapshots as appropriate.
    Upon accepting, Tendermint will retrieve and apply snapshot chunks via `ApplySnapshotChunk`.
    The application may also choose to reject a snapshot in the chunk response,
    in which case it should be prepared to accept further `OfferSnapshot` calls.
  - [ResponseOfferSnapshot.Result](./ResponseOfferSnapshot_Result)
  - [RequestQuery](./RequestQuery)
  - [ResponseQuery](./ResponseQuery):
    Queries data from the application at current or past height.
  - [BlockID](./BlockID)
  - [BlockParams](./BlockParams)
  - [CheckTxType](./CheckTxType)
  - [ConsensusParams](./ConsensusParams)
  - [Event](./Event)
  - [EventAttribute](./EventAttribute)
  - [Evidence](./Evidence)
  - [EvidenceParams](./EvidenceParams)
  - [EvidenceType](./EvidenceType)
  - [Header](./Header)
  - [LastCommitInfo](./LastCommitInfo)
  - [PartSetHeader](./PartSetHeader)
  - [Proof](./Proof)
  - [ProofOp](./ProofOp)
  - [ProofOps](./ProofOps)
  - [PublicKey](./PublicKey)
  - [Snapshot](./Snapshot):
    Used for state sync snapshots.
  - [Validator](./Validator)
  - [ValidatorParams](./ValidatorParams)
  - [ValidatorUpdate](./ValidatorUpdate)
  - [Version](./Version)
  - [VoteInfo](./VoteInfo)
  - [NIOABCIChannelHandler](./NIOABCIChannelHandler)
  - [NIOABCIServer](./NIOABCIServer)
  - [ABCI\_REST](./ABCI_REST)
  - [ErrorWrapper](./ErrorWrapper)
  - [RESTRequestError](./RESTRequestError)
  - [RESTRequest](./RESTRequest)
  - [RESTResponse](./RESTResponse)
  - [ResponseResult](./ResponseResult)
  - [ABCIInfoParameters](./ABCIInfoParameters)
  - [ABCIInfoResponse](./ABCIInfoResponse)
  - [BlockParameters](./BlockParameters)
  - [BlockResponse](./BlockResponse)
  - [BlockByHashParameters](./BlockByHashParameters)
  - [BlockByHashResponse](./BlockByHashResponse)
  - [BlockResultsParameters](./BlockResultsParameters)
  - [BlockResultsResponse](./BlockResultsResponse)
  - [BlockchainParameters](./BlockchainParameters)
  - [BlockchainResponse](./BlockchainResponse)
  - [BroadcastEvidenceParameters](./BroadcastEvidenceParameters)
  - [BroadcastEvidenceResponse](./BroadcastEvidenceResponse)
  - [BroadcastTransactionAsyncParameters](./BroadcastTransactionAsyncParameters)
  - [BroadcastTransactionAsyncResponse](./BroadcastTransactionAsyncResponse)
  - [BroadcastTransactionCommitParameters](./BroadcastTransactionCommitParameters)
  - [BroadcastTransactionCommitResponse](./BroadcastTransactionCommitResponse)
  - [BroadcastTransactionSyncParameters](./BroadcastTransactionSyncParameters)
  - [BroadcastTransactionSyncResponse](./BroadcastTransactionSyncResponse)
  - [CheckTransactionParameters](./CheckTransactionParameters)
  - [CheckTransactionResponse](./CheckTransactionResponse)
  - [CommitParameters](./CommitParameters)
  - [CommitResponse](./CommitResponse)
  - [ConsensusParametersParameters](./ConsensusParametersParameters)
  - [ConsensusParametersResponse](./ConsensusParametersResponse)
  - [ConsensusStateParameters](./ConsensusStateParameters)
  - [ConsensusStateResponse](./ConsensusStateResponse)
  - [DumpConsensusStateParameters](./DumpConsensusStateParameters)
  - [DumpConsensusStateResponse](./DumpConsensusStateResponse)
  - [GenesisParameters](./GenesisParameters)
  - [GenesisResponse](./GenesisResponse)
  - [HealthParameters](./HealthParameters)
  - [HealthResponse](./HealthResponse)
  - [NetInfoParameters](./NetInfoParameters)
  - [NetInfoResponse](./NetInfoResponse)
  - [NumUnconfirmedTransactionsParameters](./NumUnconfirmedTransactionsParameters)
  - [NumUnconfirmedTransactionsResponse](./NumUnconfirmedTransactionsResponse)
  - [StatusParameters](./StatusParameters)
  - [StatusResponse](./StatusResponse)
  - [SubscribeParameters](./SubscribeParameters)
  - [SubscribeResponse](./SubscribeResponse)
  - [TransactionParameters](./TransactionParameters)
  - [TransactionResponse](./TransactionResponse)
  - [TransactionSearchParameters](./TransactionSearchParameters)
  - [TransactionSearchResponse](./TransactionSearchResponse)
  - [UnconfirmedTransactionsParameters](./UnconfirmedTransactionsParameters)
  - [UnconfirmedTransactionsResponse](./UnconfirmedTransactionsResponse)
  - [UnsubscribeParameters](./UnsubscribeParameters)
  - [UnsubscribeResponse](./UnsubscribeResponse)
  - [UnsubscribeAllParameters](./UnsubscribeAllParameters)
  - [UnsubscribeAllResponse](./UnsubscribeAllResponse)
  - [ValidatorsParameters](./ValidatorsParameters)
  - [ValidatorsResponse](./ValidatorsResponse)
  - [ABCIProcessor](./ABCIProcessor)
  - [Store](./Store)
  - [Store.Transaction](./Store_Transaction)
  - [KeyValueStoreApp](./KeyValueStoreApp)

# Protocols

  - [RequestParameters](./RequestParameters)
  - [RequestWrapper](./RequestWrapper)
  - [ResponseWrapper](./ResponseWrapper)
  - [ABCIApplication](./ABCIApplication):
    ABCI apps should comply to the following protocol.
  - [ABCIServer](./ABCIServer)
  - [DataConvertible](./DataConvertible)
