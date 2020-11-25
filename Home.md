# Types

  - [ABCIProcessor](./ABCIProcessor)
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
  - [RequestEcho](./RequestEcho)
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
  - [Validator](./Validator)
  - [ValidatorParams](./ValidatorParams)
  - [ValidatorUpdate](./ValidatorUpdate)
  - [Version](./Version)
  - [VoteInfo](./VoteInfo)
  - [NIOABCIChannelHandler](./NIOABCIChannelHandler)
  - [NIOABCIServer](./NIOABCIServer)
  - [Store](./Store)
  - [Store.Transaction](./Store_Transaction)
  - [KeyValueStoreApp](./KeyValueStoreApp)

# Protocols

  - [ABCIApplication](./ABCIApplication):
    ABCI apps should comply to the following protocol.
  - [ABCIServer](./ABCIServer)
  - [DataConvertible](./DataConvertible)
