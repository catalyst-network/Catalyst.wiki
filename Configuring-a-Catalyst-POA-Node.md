## Configuring a Catalyst POA node

### Currently on the POA network the catalyst peer ID and DFS peer ID are seperate. This will be changed soon however currently the node must be configured as follows: 

#### Step 1:
	Start the node and enter your node password, ipfs password, and cert password. Stop the node.
#### Step 2:
	Find and copy your public key for later use, it should show in the console output or in the 
        Catalyst logs like the following:
		***** using PublicKey: 3edzejbuvme3ed4wqr5pp23if7rguoy7yddlcy3whijywzvo7lfq *****
#### Step 3:
	Find your external ip address and copy it for later use: https://whatismyipaddress.com/
#### Step 4:
	Go to your home profile directory: WINDOWS(cd %userprofile%/.catalyst) LINUX(cd ~/.catalyst)
	Edit devnet.json and replace the 127.0.0.1 ip addresses with your external ip address and replace the public key
 with your public key.
#### Step 5: 
	Port forward if you are behind NAT: 42076(udp) 42066(tcp) 4001(tcp) / API: 5005(tcp)
#### Step 6:
	Run your node, enter your credentials again and you are now running a node.