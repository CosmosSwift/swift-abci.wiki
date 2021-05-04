# Types

  - [NIOABCIChannelHandler](./NIOABCIChannelHandler)
  - [NIOABCIServer](./NIOABCIServer)
  - [Store](./Store)
  - [Store.Transaction](./Store_Transaction)
  - [KeyValueStoreApp](./KeyValueStoreApp)
  - [ResponseApplySnapshotChunk.Result](./ResponseApplySnapshotChunk_Result)
  - [ResponseOfferSnapshot.Result](./ResponseOfferSnapshot_Result)
  - [CheckTxType](./CheckTxType)
  - [EvidenceType](./EvidenceType)
  - [PublicKey](./PublicKey)
  - [RequestApplySnapshotChunk](./RequestApplySnapshotChunk):
    The application can choose to refetch chunks and/or ban P2P peers as appropriate.
    Tendermint will not do this unless instructed by the application.
  - [ResponseApplySnapshotChunk](./ResponseApplySnapshotChunk):
    The application can choose to refetch chunks and/or ban P2P peers as appropriate.
    Tendermint will not do this unless instructed by the application.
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
  - [RequestQuery](./RequestQuery)
  - [ResponseQuery](./ResponseQuery):
    Queries data from the application at current or past height.
  - [IntToStringCoder](./IntToStringCoder)
  - [BlockID](./BlockID)
  - [BlockParams](./BlockParams)
  - [ConsensusParams](./ConsensusParams)
  - [Event](./Event)
  - [EventAttribute](./EventAttribute)
  - [Evidence](./Evidence)
  - [EvidenceParams](./EvidenceParams)
  - [Header](./Header)
  - [LastCommitInfo](./LastCommitInfo)
  - [PartSetHeader](./PartSetHeader)
  - [Proof](./Proof)
  - [ProofOp](./ProofOp)
  - [ProofOps](./ProofOps)
  - [Snapshot](./Snapshot):
    Used for state sync snapshots.
  - [Validator](./Validator)
  - [ValidatorParams](./ValidatorParams)
  - [ValidatorUpdate](./ValidatorUpdate)
  - [Version](./Version)
  - [VoteInfo](./VoteInfo)
  - [ABCIProcessor](./ABCIProcessor)

# Protocols

  - [ABCIApplication](./ABCIApplication):
    ABCI apps should comply to the following protocol.
  - [ABCIServer](./ABCIServer)
  - [DataConvertible](./DataConvertible)

# Global Typealiases

  - [StringBackedInt](./StringBackedInt)
  - [OptionalStringBackedInt](./OptionalStringBackedInt)

# Extensions

  - [Data](./Data)
  - [String](./String)
  - [SwiftProtobuf.Google\_Protobuf\_Duration](./SwiftProtobuf_Google_Protobuf_Duration)
  - [TimeInterval](./TimeInterval)
