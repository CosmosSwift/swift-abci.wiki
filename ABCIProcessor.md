# ABCIProcessor

``` swift
public struct ABCIProcessor 
```

## Methods

### `process(bytes:application:logger:)`

Proceses the incoming ABCI messages from Tendermint Core.

``` swift
public static func process(
        bytes: [UInt8],
        application: ABCIApplication,
        logger: Logger
    ) -> [UInt8] 
```

#### Parameters

  - bytes: the message.
  - application: the ABCI Server processing the messages.
  - logger: Logger.

#### Returns

the serialized response from the the ABCI server .
