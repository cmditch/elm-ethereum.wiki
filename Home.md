
<img src="https://cdn.rawgit.com/cmditch/elm-web3/master/elm-web3-logo.svg" width="120"> 

## Description
DApps are developed with a lot of javascript. We're trying to change that. Feed the tree some ethers.

## Roadmap
- [x] Basic blockchain interaction (getBlock, getBlocknumber, etc)
- [x] Contracts
   - [x] Contract creation
   - [x] Contract calls - constants / non-mutating
   - [x] Contract calls - sendTransaction / mutating
   - [x] Event watching
   - [x] Event stop watching
   - [x] Event get
- [ ] Elm Helpers
    - [x] Timeout task and errors (currently only for contract creation)
    - [ ] fromWei, toWei
    - [ ] Web3.init - (Check for MetaMask, Define RPC endpoint, grab coinbase address)
- [x] Web3 Core
- [ ] Demo Page
- [ ] 0.1 Beta Release Announcement
- [ ] Testing
- [ ] Documentation
- [ ] 1.0 Release


## Web3.js API Coverage
* [ ] [web3]
  * [x] version
     * [x] api : String
     * [x] node/getNode : String
     * [x] network/getNetwork : String
     * [x] ethereum/getEthereum : String or Hex?
     * [ ] ~~whisper/getWhisper~~
  * [x] isConnected() : Bool
  * [ ] **setProvider(provider)**
       - Need to scan [this](https://github.com/ethereum/interfaces/issues/16) before we mess with provider functions.
  * [ ] **currentProvider**
       - Need to scan [this](https://github.com/ethereum/interfaces/issues/16) before we mess with provider functions.
  * [x] reset() : ()
  * [x] sha3(string, options) : String ➞ Keccak256
  * [x] toHex(stringOrNumber) : String ➞ Hex
  * [x] toAscii(hexString) : String ➞ Hex
  * [x] fromAscii(textString, [padding]) Hex : ➞ String
  * [x] toDecimal(hexString) : Hex ➞ Int
  * [x] fromDecimal(number) : Int ➞ Hex
  * [ ] **fromWei : EthUnit ➞ BigInt ➞ BigInt**
  * [ ] **toWei : EthUnit ➞ BigInt ➞ BigInt**
  * [x] toBigNumber(numberOrHexString) _Using BigInt in Elm_
  * [x] isAddress(hexString) Address ➞ Bool
  * [x] isChecksumAddress(hexString) Address ➞ Bool
  * [x] toChecksumAddress(hexString) Address ➞ Address
  * [x] net
    * [x] listening/getListening
    * [x] peerCount/getPeerCount
  * [ ] eth
    * [x] defaultAccount 
       - (MetaMask overrides defaultAccount, but it is needed when not using MetaMask as `from` parameter on sendTransaction will use this default. Will be integrated into `Web3.init`
    * [ ] ~~defaultBlock~~ 
    * [x] syncing/getSyncing
    * [ ] **isSyncing**
    * [x] coinbase/getCoinbase
    * [x] hashrate/getHashrate
    * [x] gasPrice/getGasPrice
    * [x] accounts/getAccounts
    * [x] mining/getMining
    * [x] blockNumber/getBlockNumber
    * [ ] ~~register(hexString)~~
    * [ ] ~~unRegister(hexString)~~
    * [x] getBalance(address)
    * [x] getStorageAt(address, position)
    * [x] getCode(address)
    * [x] getBlock(hash/number)
    * [x] getBlockTransactionCount(hash/number)
    * [x] getUncle(hash/number)
    * [x] getBlockUncleCount(hash/number)
    * [x] getTransaction(hash)
    * [x] getTransactionFromBlock(hashOrNumber, indexNumber)
    * [x] getTransactionReceipt(hash)
    * [x] getTransactionCount(address)
    * [x] sendTransaction(object)
    * [x] sendRawTransaction(object)
    * [x] sign(object)
    * [x] call(object)
    * [x] estimateGas(object)
    * [x] filter(array (, options) )
        - [x] watch(callback)
            - Only: 'latest' & 'pending' options supported for mined blocks and incoming tx's until it becomes clear that full functionality is desired by elm-web3 users.
        - [x] stopWatching(callback)
        - [ ] ~~get()~~
            - Not supported. See note above.
    * [x] contract(abiArray)
         * [x] contract.getData(arg1..., {data})
    * [x] contract.myMethod()
    * [x] contract.myEvent()
    * [ ] ~~contract.allEvents()~~
        - Watching for all events means event.args could arrive in any number of shapes. Might be possible with tricky decoding. I.e., `Json.Decode.oneOf`?
    * [ ] ~~getCompilers()~~
    * [ ] ~~compile.lll(string)~~
    * [ ] ~~compile.solidity(string)~~
    * [ ] ~~compile.serpent(string)~~
    * [ ] namereg
    * [ ] sendIBANTransaction
    * [ ] iban
      * [ ] fromAddress
      * [ ] fromBban
      * [ ] createIndirect
      * [ ] isValid
      * [ ] isDirect
      * [ ] isIndirect
      * [ ] checksum
      * [ ] institution
      * [ ] client
      * [ ] address
      * [ ] toString
  * [ ] db
    * [ ] putString(name, key, value)
    * [ ] getString(rXArray, name, key)]
    * [ ] putHex(name, key, value)
    * [ ] getHex(name, key)
  * [ ] shh
    * [ ] post(postObject)
    * [ ] newIdentity()
    * [ ] hasIdentity(hexString)
    * [ ] newGroup(_id, _who)
    * [ ] addToGroup(_id, _who)
    * [ ] filter(object/string)
      * [ ] watch(callback)
      * [ ] stopWatching(callback)
      * [ ] get(callback)

#### If any unsupported functions are desired, please feel free to open an issue or create PR. Thanks