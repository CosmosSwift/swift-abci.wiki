# ResponseBeginBlock

Signals the beginning of a new block.

``` swift
public struct ResponseBeginBlock 
```

NOTICE:

  - Called prior to any `DeliverTx` message.

  - The header contains the height, timestamp, and more - it exactly matches the Tendermint block header.

  - `RequestBeginBlock.lastCommitInfo` and `RequestBeginBlock.byzantineValidators` can be used to determine rewards and punishments for the validators.

  - Validators here do not include public keys.

## Initializers

### `init(events:)`

Signals the beginning of a new block.

``` swift
public init(events: [Event] = []) 
```

NOTICE:

  - Called prior to any `DeliverTx` message.

  - The header contains the height, timestamp, and more - it exactly matches the Tendermint block header.

  - `RequestBeginBlock.lastCommitInfo` and `RequestBeginBlock.byzantineValidators` can be used to determine rewards and punishments for the validators.

  - Validators here do not include public keys.

#### Parameters

  - events: Type and Key-Value events for indexing. Defaults to an empty array.

## Properties

### `events`

Type and Key-Value events for indexing.

``` swift
public let events: [Event]
```
