# Connections

To be able to communicate with the Aergo blockchain we need to specify the host address and the TCP port.

We create an instance object using the `Aergo` class.

Example:

```swift
  var aergo = Aergo(host: "testnet-api.aergo.io", port: 7845)
```


## Asynchronous Calls

Blockchains have many advantages but they are slower than traditional databases.

One request using a transaction can take up to 1 second. If you want to make your
application responsive while a transaction is being processed on the blockchain
you can use asynchronous calls and receive a transaction receipt on a callback
function.

As there is no global cross-platform message loop, libaergo has a function to be
called to check for incoming results and notifications:

```swift
func process_requests(timeout: Int32) -> Int32
```

If your application uses a message loop, put a call to this function on a timer
and use the `timeout` argument `0`

```swift
func on_timer() {
    aergo.process_requests(timeout: 5000)
}
```

This function returns the number of active requests. If it is zero, you can stop the timer.

You can also use it in a loop and set a value for the timeout.



------

# Accounts

If your application will call smart contract functions (not query) or if it will hold and transfer
tokens then it will need an account.

An account is based on a secret+public key pairs. It has an address used to identify the account
and it is generated from the public key.

The account objects are allocated by your application. This is the class:

```swift
class AergoAccount {
  var use_ledger: Bool
  var index: UInt32
  var privkey: [UInt8]
  var pubkey: [UInt8]
  var address: String
  var nonce: UInt64
  var balance: Double
  var state_root: [UInt8]
  var is_updated: Bool
}
```


## Using Ledger Nano

If the account is stored on a Ledger Nano device you can access it by setting this element:

```swift
  account.use_ledger = true
```

It is also possible to select the Aergo account index on the device:

```swift
  account.index = <number>
```

The default account index is zero.


## Private key

When not using a hardware wallet it is required to inform the account private key.

The private/secret key is a random 32 byte byte array.

Your application is responsible for generating a true random private key, storing it into persistent storage and loading it into the account object.

It is **very important** to to use a very strong source of randomness to generate the private key.

On Linux you can use `getrandom` if available

On Mac you can use `SecRandomCopyBytes`

On Windows you can use `RtlGenRandom`

As not any random 32 bytes are valid private keys, we must verify if the generated random bytes are valid:

```swift
  repeat {
      random_fill(account.privkey, 32)
  } while aergo.check_private_key(account) == false
```


## Account state

After loading the private key into the account structure we can fill the remaining fields by requesting
information about the state of the account to the blockchain.

```swift
  var success = aergo.get_account_state(account: account)
```

Now you can check the account address, the balance, the nonce and the account's state root.

You can check and run the [blockchain account info example](https://github.com/aergoio/libaergo/blob/master/examples/account_info/main.swift)

For details about the history of transactions for a specific account please access the [aergoscan](http://aergoscan.io)

To add balance to a specific account on the testnet please access the [faucet](http://faucet.aergoscan.io)


------

# Transaction Receipts

Transactions are used for value transfers and smart contract execution (call).

A receipt is generated when a transaction is processed by the the blockchain network.

Your application will receive the receipt with this format:

```swift
class TransactionReceipt {
  var contractAddress: String
  var status: String
  var ret: String
  var blockNo: UInt64
  var blockHash: [UInt8]
  var txIndex: Int32
  var gasUsed: UInt64
  var feeUsed: Double
  var feeDelegation: Bool
}
```

The received `status` can be:

* `SUCCESS`

    For smart contract calls the result is available in the `ret` field

* `ERROR`

    Failed transfer or smart contract execution. The error message can be found in the `ret` field

On synchronous calls the receipt is returned as the function return value.

On asynchronous calls the receipt is available on the callback function.


------

# Smart Contracts

Smart contracts are a group of functions stored on the blockchain that can be called by
external applications or users.

Aergo uses Lua as the programming language for these contracts and they support SQL.

You can write a smart contract, publish it on the blockchain and call it from your
application.

There are 2 types of function calls on smart contracts:

Those who `write` to the blockchain are named `calls`

Those who `just read` from the blockchain are named `queries`

Calls are made via blockchain transactions and they consume tokens from the caller account.

Queries are made without transactions and they don't need to be signed by an account. They
do not require payment for the processing.


## Smart Contract Calls

They are used when your application will send data to be processed by and stored into the blockchain.

The application needs to specify the contract address and the smart contract function name. The
arguments to the function call are optional.

The arguments can be passed using a variadic function call.

Here is an example of a synchronous call using this method:

```swift
var receipt = aergo.call(
    account: account,
    contractAddress: "AmgLnRaGFLyvCPCEMHYJHooufT1c1pENTRGeV78WNPTxwQ2RYUW7",
    function: "my_function",
    args: [123, "testing", 2.5])
```

You can check and compile the [smart contract call example](https://github.com/aergoio/libaergo/blob/master/examples/contract_call/main.swift)

And here is the asynchronous version of this call:

```swift
var ret = aergo.call_async(
    account: account,
    contractAddress: "AmgLnRaGFLyvCPCEMHYJHooufT1c1pENTRGeV78WNPTxwQ2RYUW7",
    function: "my_function",
    args: [123, "testing", 2.5],
    callback:
{ context, receipt in

  ...

})
```

Don't forget to call the `process_requests()` function on a timer or a loop
to process the incoming result.

You can check and compile the [smart contract asynchronous call example](https://github.com/aergoio/libaergo/blob/master/examples/contract_call_async/main.swift)



## Smart Contract Query

They are used when your application will just read data from the blockchain.

The API are similar to the functions used to smart contract calls.

Here is an example of a synchronous query:

```swift
var ret = aergo.query(
    contractAddress: "AmgLnRaGFLyvCPCEMHYJHooufT1c1pENTRGeV78WNPTxwQ2RYUW7",
    function: "my_function",
    args: [123, "testing", 2.5])
```

You can check and compile the [smart contract query example](https://github.com/aergoio/libaergo/blob/master/examples/contract_query/main.swift)

And here is the asynchronous version of this call:

```swift
var ret = aergo.query_async(
    contractAddress: "AmgLnRaGFLyvCPCEMHYJHooufT1c1pENTRGeV78WNPTxwQ2RYUW7",
    function: "my_function",
    args: [123, "testing", 2.5],
    callback:
{ context, success, result in

  ...

})
```

Don't forget to call the `process_requests()` function on a timer or a loop
to process the incoming result.

You can check and compile the [smart contract asynchronous query example](https://github.com/aergoio/libaergo/blob/master/examples/contract_query_async/main.swift)



## Smart contract events

Smart contracts can generate events and your application can subscribe
to receive event notifications.

The notification data is presented to the application as a `ContractEvent` object:

```swift
class ContractEvent {
  var contractAddress: String
  var eventName: String
  var jsonArgs: String
  var eventIdx: Int32
  var blockNo: UInt64
  var blockHash: [UInt8]
  var txIndex: Int32
  var txHash: [UInt8]
}
```

Here is the structure of the callback function and the function used to
subscribe to the events:

```swift
var ret = aergo.contract_events_subscribe(
  contractAddress: "AmgLnRaGFLyvCPCEMHYJHooufT1c1pENTRGeV78WNPTxwQ2RYUW7",
  eventName: "",
  callback:
{ context, event in

    ...

})
```

Don't forget to call the `process_requests()` function on a timer or a loop
to process the incoming result.

You can check and compile the [full example](https://github.com/aergoio/libaergo/blob/master/examples/contract_events/main.swift)


------

# Transfer

Accounts can hold tokens and they can be transferred to other accounts.

libaergo supports 4 different formats for the amount when transferring tokens.

And there are synchronous and asynchronous versions for these functions.


## Amount as Double

```swift
func transfer(
    from_account: AergoAccount,
    to_account: String,
    amount: Double) -> TransactionReceipt

func transfer_async(
    from_account: AergoAccount,
    to_account: String,
    amount: Double,
    callback: @escaping (Any?,TransactionReceipt)->(),
    context: Any? = nil) -> Bool
```


## Amount as integer and decimal parts

Note: decimal part with 18 digits!

Example: in `3.5` the integer part is `3` and the decimal part is `500000000000000000`

```swift
func transfer(
    from_account: AergoAccount,
    to_account: String,
    integer_part: UInt64,
    decimal_part: UInt64) -> TransactionReceipt

func transfer_async(
    from_account: AergoAccount,
    to_account: String,
    integer_part: UInt64,
    decimal_part: UInt64,
    callback: @escaping (Any?,TransactionReceipt)->(),
    context: Any? = nil) -> Bool
```


## Amount as String

It must be null terminated. The unit is `aergo`

Example: `"130.25"`

```swift
func transfer(
    from_account: AergoAccount,
    to_account: String,
    amount: String) -> TransactionReceipt

func transfer_async(
    from_account: AergoAccount,
    to_account: String,
    amount: String,
    callback: @escaping (Any?,TransactionReceipt)->(),
    context: Any? = nil) -> Bool
```


You can check and compile the [transfer example](https://github.com/aergoio/libaergo/blob/master/examples/transfer/main.swift)
as well as the [asynchronous transfer example](https://github.com/aergoio/libaergo/blob/master/examples/transfer_async/main.swift)
