# Connections

To be able to communicate with the Aergo blockchain we need to specify the host address and the TCP port.

We create an instance object using the `Aergo` class.

Example:

```rb
  aergo = Aergo.new("testnet-api.aergo.io", 7845)
```


## Asynchronous Calls

Blockchains have many advantages but they are slower than traditional databases.

One request using a transaction can take up to 1 second. If you want to make your
application responsive while a transaction is being processed on the blockchain
you can use asynchronous calls and receive a transaction receipt on a callback
function.

As there is no global cross-platform message loop, libaergo has a function to be
called to check for incoming results and notifications:

```rb
def process_requests(timeout)
```

If your application uses a message loop, put a call to this function on a timer
and use the `timeout` argument `0`

```rb
def on_timer()
    aergo.process_requests(0)
end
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

```rb
  class Account < FFI::Struct
    layout :use_ledger, :bool,
           :index, :int32,
           :privkey, [:uint8, 32],
           :pubkey,  [:uint8, 33],
           :address, [:uint8, 64],
           :nonce,   :uint64,
           :balance, :double,
           :state_root, [:uint8, 32],
           :is_updated, :bool
  end
```


## Using Ledger Nano

If the account is stored on a Ledger Nano device you can access it by setting this element:

```rb
  account[:use_ledger] = true
```

It is also possible to select the Aergo account index on the device:

```rb
  account[:index] = <number>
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

```rb
  do
      RandomFill account.privkey, 32
  while aergo.check_private_key(account) == false
```


## Account state

After loading the private key into the account structure we can fill the remaining fields by requesting
information about the state of the account to the blockchain.

```rb
  ret = aergo.get_account_state(account)
```

Now you can check the account address, the balance, the nonce and the account's state root.

You can check and run the [blockchain account info example](https://github.com/aergoio/libaergo/blob/master/examples/account_info/account_info.rb)

For details about the history of transactions for a specific account please access the [aergoscan](http://aergoscan.io)

To add balance to a specific account on the testnet please access the [faucet](http://faucet.aergoscan.io)


------

# Transaction Receipts

Transactions are used for value transfers and smart contract execution (call).

A receipt is generated when a transaction is processed by the the blockchain network.

Your application will receive the receipt with this format:

```rb
  class Receipt < FFI::Struct
    layout :contractAddress, [:uint8, 56],
           :status, [:uint8, 16],
           :ret, [:uint8, 2048],
           :blockNo, :uint64,
           :blockHash, [:uint8, 32],
           :txIndex, :int32,
           :txHash, [:uint8, 32],
           :gasUsed, :uint64,
           :feeUsed, :double,
           :feeDelegation, :bool
  end
```

The received `status` can be:

* `SUCCESS`

    For smart contract calls the result is available in the `ret` field

* `ERROR`

    Failed transfer or smart contract execution. The error message can be found in the `ret` field

On synchronous calls the receipt is returned as the function return value.

On asynchronous calls the receipt is available on the callback function.

The callback functions used to receive the transaction receipt have this format:

```rb
ReceiptCallback = Proc.new do |context, receipt|

end
```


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

```rb
receipt = aergo.call_smart_contract(
    account,
    "...",                 # contract_address
    "my_function",         # function
    123, "testing", 2.5)   # arguments
```

You can check and compile the [smart contract call example](https://github.com/aergoio/libaergo/blob/master/examples/contract_call/contract_call.rb)

And here is the asynchronous version of this call:

```rb
OnReceipt = Proc.new do |context, receipt|

end

ret = aergo.call_smart_contract_async(
        OnReceipt,
        context,
        account,
        "...",                 # contract_address
        "my_function",         # function
        123, "testing", 2.5)   # arguments
```

Don't forget to call the `process_requests()` function on a timer or a loop
to process the incoming result.

You can check and compile the [smart contract asynchronous call example](https://github.com/aergoio/libaergo/blob/master/examples/contract_call_async/contract_call_async.rb)



## Smart Contract Query

They are used when your application will just read data from the blockchain.

The API are similar to the functions used to smart contract calls.

Here is an example of a synchronous query:

```rb
ret = aergo.query_smart_contract(
    "...",                 # contract_address
    "my_function",         # function
    123, "testing", 2.5)   # arguments

if ret["success"]
  puts "Result: " + ret["result"]
else
  puts "Error: " + ret["result"]
end
```

You can check and compile the [smart contract query example](https://github.com/aergoio/libaergo/blob/master/examples/contract_query/contract_query.rb)

And here is the asynchronous version of this call:

```rb
QueryCallback = Proc.new do |context, success, result|
    if success
        puts "Result: " + result
    else
        puts "Error: " + result
    end
end

ret = aergo.query_smart_contract_async(
    QueryCallback,
    context,
    "...",                 # contract_address
    "my_function",         # function
    123, "testing", 2.5)   # arguments
```

Don't forget to call the `process_requests()` function on a timer or a loop
to process the incoming result.

You can check and compile the [smart contract asynchronous query example](https://github.com/aergoio/libaergo/blob/master/examples/contract_query_async/contract_query_async.rb)



## Smart contract events

Smart contracts can generate events and your application can subscribe
to receive event notifications.

The notification data is presented to the application as a `ContractEvent` object:

```rb
  class ContractEvent < FFI::Struct
    layout :contractAddress, [:uint8, 64],
           :eventName, [:uint8, 64],
           :jsonArgs, [:uint8, 2048],
           :eventIdx, :int32,
           :txHash, [:uint8, 32],
           :blockHash, [:uint8, 32],
           :blockNo, :uint64,
           :txIndex, :int32
  end
```

Here is the structure of the callback function and the function used to
subscribe to the events:

```rb
OnContractEvent = Proc.new do |context, event|

end

ret = aergo.contract_events_subscribe(
        "...",   # contract_address
        "",      # event_name - let empty to receive all events
        OnContractEvent,
        context) # additional data passed to the callback function
```

Don't forget to call the `process_requests()` function on a timer or a loop
to process the incoming result.

You can check and compile the [full example](https://github.com/aergoio/libaergo/blob/master/examples/contract_events/contract_events.rb)


------

# Transfer

Accounts can hold tokens and they can be transferred to other accounts.

```rb
  def transfer(from_account, to_account, *amount)

  def transfer_async(callback, context, from_account, to_account, *amount)
```

The amount can be in these formats:

* Double
* String
* 2 integers: Integer and Decimal parts

Note: decimal part with 18 digits!

Example: in `3.5` the integer part is `3` and the decimal part is `500000000000000000`

You can check and compile the [transfer example](https://github.com/aergoio/libaergo/blob/master/examples/transfer/transfer.rb)
as well as the [asynchronous transfer example](https://github.com/aergoio/libaergo/blob/master/examples/transfer_async/transfer_async.rb)
