# IBC basics 
There are three key components to IBC. 

1. Clients: Light-client of a different blockchain. Can expire and be re-enabled after a governance vote. 
2. Connections: Connects two chains by establishing identities and preventing malicious interactions. 
3. Channels: Application-level connections. Handle packet processing. Channels can be closed through the application layer if implemented.

In CosmWasm items 2. and 3. need to be handled. Clients are maintained by the chain's relayers. 

## Connection creation

Abstract creates channels between chains and stores these to be used as partial keys.

On the host side the following state is stored:  

