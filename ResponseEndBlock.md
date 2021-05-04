# ResponseEndBlock

``` swift
public struct ResponseEndBlock 
```

## Initializers

### `init(updates:consensusUpdates:events:)`

Signals the end of a block.

``` swift
public init(
        updates: [ValidatorUpdate] = [],
        consensusUpdates: ConsensusParams = ConsensusParams(),
        events: [Event] = []
    ) 
```

Called after all transactions, prior to `Commit`.
Validator updates returned by block `H` impact blocks `H+1`, `H+2` and `H+3`, but only
affects changes on the validator set of `H+2`:

  - `H+1`: `nextValidatorHash`.

  - `H+2`: `validatorHash` and thus the validator set.

  - `H+3`: `lastCommitInfo` ie. the last validator set.
    Consensus params returned for block `H` apply for block `H+1`.

#### Parameters

  - updates: Changes to the validator set. Set voting power to `0` to remove a validator from the validator set. Defaults to an empty array.
  - consensusUpdates: Changes to consensus-critical time, size and other parameters. This parameter is optional.
  - events: Type and Key-Value events for indexing. Defaults to an empty array.

## Properties

### `updates`

Changes to the validator set. Set voting power to `0` to remove a validator from the validator set.

``` swift
public let updates: [ValidatorUpdate]
```

### `consensusUpdates`

Changes to consensus-critical time, size and other parameters.

``` swift
public let consensusUpdates: ConsensusParams
```

### `events`

Type and Key-Value events for indexing.

``` swift
public let events: [Event]
```
