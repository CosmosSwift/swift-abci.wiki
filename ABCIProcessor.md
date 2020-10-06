# ABCIProcessor

``` swift
public struct ABCIProcessor
```

## Methods

### `process(_:_:_:)`

Proceses the incoming ABCI messages from Tendermint Core.

``` swift
public static func process(_ bytes: [UInt8], _ application: ABCIApplication, _ logger: Logger) -> [UInt8]
```

#### Parameters

  - bytes: the message.
  - application: the ABCI Server processing the messages.
  - logger: Logger.

#### Returns

the serialized response from the the ABCI server .
