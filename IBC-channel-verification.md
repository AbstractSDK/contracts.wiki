# IBC basics 
There are three key components to IBC. 

1. Clients: Light-client of a different blockchain. Can expire and be re-enabled after a governance vote. 
2. Connections: Connects two chains by establishing identities and preventing malicious interactions. 
3. Channels: Application-level connections. Handle packet processing. Channels can be closed through the application layer if implemented.

In CosmWasm item 3. need to be handled. Clients and Connections are maintained by the chain's relayers. 

## Account Identification

An Account ID is assigned to each Account and specifies the 

## Connection creation

Abstract allows for channels between it's client and host and stores these to be used for account resolution.

On the host side the following state is stored:  

```rust
/// (client_addr -> chain-id) 
pub const CLIENTS: Map<String, String> = Map::new("clients");
/// (channel-id,account_id) -> local_proxy_addr
pub const ACCOUNTS: Map<(&str, AccountId), Addr> = Map::new("accounts");
/// (channel-id,account_id) -> client_proxy_addr
pub const CLIENT_PROXY: Map<(&str, AccountId), String> = Map::new("client_proxy");
```

Importantly we map a remote client address to a chain-id which is used to verify the client on channel creation. Multiple channels can be created between a client and the host. 


