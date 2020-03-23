## Configuring a Catalyst POA node

### Currently on the POA network the catalyst peer ID and DFS peer ID are seperate. This will be changed soon however currently the node must be configured as follows: 

1. Start the node and enter your node password, ipfs password, and cert password. Stop the node.

2. Find and copy your public key for later use, it should show in the console output or in the  Catalyst logs like the following: 

`using PublicKey: 3edzejbuvme3ed4wqr5pp23if7rguoy7yddlcy3whijywzvo7lfq`

3. Find your external ip address and copy it for later use: [Whats My IP Address](https://whatismyipaddress.com/)

4. Go to your home profile directory:

`WINDOWS(cd %userprofile%/.catalyst)`
or 
`LINUX / MacOS(cd ~/.catalyst)`

5. Edit `devnet.json` and replace the `127.0.0.1` ip addresses with your external ip address and replace the public key
 with your public key.

6. Port forward if you are behind NAT: 42076(udp) 42066(tcp) 4001(tcp) / API: 5005(tcp)

7. If not currently in 'Catalyst.Node.POA.CE' move to this directory. Re-run your node, enter your credentials again and the node should now be running.
