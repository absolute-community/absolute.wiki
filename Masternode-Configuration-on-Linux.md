### 1. Download and install Absolute

Download install script `wget https://bit.ly/abs-compiler -O install.sh`

Give execution rights `chmod +x install.sh`

Execute `sudo ./install.sh`

### 2.Run Absolute and get address to which you need to send ABS
If you are logged as root, path should be `/root/`. 

If you are logged as a user, path should be `/home/user/`

Go to installation path `cd Absolute`

Execute Absolute daemon `absoluted`

Get receiving address for the MN collateral `absolute-cli getaccountaddress 0`

### 3.Send 2500 ABS to the obtained address
No more no less, becareful with the fees.

### 4.Generate MasternodeKey and outputs. 
Generate MN key `absolute-cli masternode genkey`

Get output `absolute-cli masternode outputs`

Stop the daemon `absolute-cli stop`

Save those, we will need them.

### 5.Open Absolute configuration file
Edit the file `nano absolute.conf`

Add below commands (each has to be in separate line like here)

masternode=1

masternodeprivkey=MasternodeKey Generated with absolute-cli masternode genkey

rpcallowip=127.0.0.1

rpcport=80

server=1

listen=1

deamon=1

maxconnections=246

rpcuser=someuser

rpcpassword=somepass

Save and quit : press CTRL+X, Y and then ENTER

### 6.Open the masternode configuration file
Edit the file `nano masternode.conf`

Do the following:

A. Copy what’s after # Example: and paste it in the next line

B. The copied line consist of (each element is separated by space):
* mn1 – ALIAS (you may put anything here) 
* your IP:18888 – your IP followed by Absolute’s port
* Masternodeprivkey
* transaction ID of transferred 2500 coins
* output index
**Last two elements are acquired from masternode outputs command.**

Save and quit : press CTRL+X, Y and then ENTER

### 7.Start your Masternode
After 15 confirmations on masternode’s collateral you can start the node.

`absolute-cli masternode start-alias ALIAS`

### 8.Install the sentinel
According to the instructions at [installing sentinel on Linux](https://github.com/absolute-community/absolute/wiki/Installing-Sentinel-(V1.2)-on-Linux)