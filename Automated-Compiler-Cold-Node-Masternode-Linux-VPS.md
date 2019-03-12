### Cold Node Masternode
A Masternode runs on another computer (VPS) which acts as the cold node, while the coins are stored locally in your wallet (Hot Node). This is a more secure approach than just running a hot wallet, as the public IP address associated with the MasterNode is not the same as the wallet IP address. In addition, the shut down of the hot node wallet does not affect the MasterNode.

This installer will run a full compile of the Absolute wallet from source. The estimated time of compiling is based on hardware setup but can take up to 60 minutes.

### Prerequisites
2500 ABS Collateral: The required collateral for the Absolute Master Node setup is 2500 coins as of V0.12.2.3a. 

No more no less.

A local wallet: Place where you will store the collateral of 2500 ABS.

Windows or linux wallets are accepted.

SSH client for your VPS: We recommend Putty client if you are on windows or directly ssh from OSX/Linux.
https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html

### 1.Connect to your VPS Terminal with SSH
* Launch Putty and enter your VPS IP address into the “Host Name” field.
* Other settings should stay default.
* We recommend you to save this IP address in Putty. To do so, name it in the ’Saved Sessions’ Box and ’Save’.
* Click ’Open’.
* You will see a pop-up message with a security alert about the keys.
* Click ’Yes’.
* Log in to your VPS. The VPS provider should give you both the username and the password.

### 2.Swap Memory Setup
**This step is not applicable for VPS with 2 GB or more of RAM.**

Otherwise, enter the command into the terminal (in Putty press RIGHT CLICK to Paste):  
`dd if=/dev/zero of=/mnt/myswap.swap bs=1M count=4000`  
Press ENTER  
Paste the command:  
`mkswap /mnt/myswap.swap`  
Press ENTER  
Paste the command:  
`chmod 0600 /mnt/myswap.swap`  
Press ENTER  
Paste the command:  
`swapon /mnt/myswap.swap`  
Press ENTER

You can add the swap file information to the end of your /etc/fstab file by typing:

`echo '/mnt/myswap.swap swap swap defaults 0 0' | sudo tee -a /etc/fstab`

Now we can do some tweaking. Swapiness param determines how often the system swaps datta out of memory to the swap. This value is between 0 & 100% (The percentage of memory that will trigger the use of swap). Lets change this to 10.

`sudo sysctl vm.swappiness=10`     

and to make it permanent

`echo “vm.swappiness = 10” >> /etc/sysctl.conf`    

The aforementioned steps increased Swap memory to 4 GB, which is enough to compile the Absolute Daemon.



### 3.Absolute Daemon Compilation
Paste the command:  
`wget https://bit.ly/abs-compiler -O install.sh && chmod +x install.sh && ./install.sh`    
Press ENTER  

**This operation is mandatory. Depending on your VPS and internet bandwidth it may may take up to 60 minutes.**

### 4.Send the collateral of 2500 ABS & generate private key and transaction hash
Generate a new address in your local wallet **(NOT the VPS)**. Label it with ’MN1’. 
_This label can be given any name you want, but for the purpose of this guide we will call it ’MN1’._

Transfer `EXACTLY` 2500 ABS to the newly generated address. Ensure that the ’Subtract fee from amount’ box is **NOT checked.**  
The transfer requires 15 confirmations before the MasterNode launch. The status of the transaction can be checked in the
’Overview’ wallet tab or by double clicking the transaction in the ’Transactions’ section.

Open the debug console in your local wallet. (Tools>Debug Console).  
Paste the command:  
`masternode genkey`  
Press ENTER to generate your private key  
Save the output. It will be needed in upcoming steps.  

**Wait for 15 confirmations of your collateral (2500 ABS) before running the next command!**

Paste the command:  
`masternode outputs`
Press ENTER to get a transaction hash and output index.  
Save the output. It will be needed in upcoming steps  

Open your masternode config: (Tools>Open Masternode Configuration File)  
Following the example presented in the file, fill in the necessary information in the first blank line while following the correct syntax as shown in the example on the next page. **Leave only one space between information**, no spaces or blank lines at the end.  
* **MN1 207.246.76.60:18888** (the external IP address of your VPS and the port it will be running on, must be 18888).
* **9buh2hncRskwI1yrKvfyegdSas26GhgvVgGGaqWi8Ecdgt63xQp** (the masternode private key you generated using the command masternode genkey)
* **iuer12jwe6ereq5r5bx5cm4k4oh4o758399uj98213f565652csrwne0oflxo5iol12gf** (the transaction hash and output index you generated using the command masternode outputs)

Save this file and close it. In your Absolute wallet, go to Options (Settings>Options).  
In the ’Wallet’ tab check the ’Show Masternodes Tab’ box. Click OK.

Restart your local Absolute wallet

### 5.VPS setup
Login to your VPS with Putty.  

Paste the command:  
`cd .absolutecore`  
Press ENTER  
Paste the command:  
`nano absolute.conf`
Press ENTER  
Change the IP address in rpcallowip=127.0.0.1 to your VPS external IP address (the IP address that you use to connect to your VPS)  
Add this line at the end of the file:  
`masternodeprivkey=9buh2hncRskwI1yrKvfyegdSas26GhgvVgGGaq`  
The private key should be the private key that YOU generated using the command masternode genkey.  
Add this line at the end of the file:  
`masternode=1`  
Press Ctrl+O, then ENTER.  
Press Ctrl+X.  
Paste the command:  
`absoluted -daemon`  
Press ENTER  

Wait for the wallet to synchronise fully. This can be checked by pasting the following command and then pressing ENTER
`absolute-cli getinfo`  
The number of “blocks” should match that of the latest block shown in the Absolute Explorer (http://explorer.absolutecoin.net/).  

### 6.Starting the Masternode
Open the ’Masternodes’ tab in your local Absolute wallet.  
You should see ’MN1’ in ’Your Masternodes’ tab.  
Select ’MN1’ and click ’Start Alias’.  
Click ’Yes’.  
’Sucessfully started MN1’ message should show up.  
Congratulations, your Absolute MasterNode is running!

Check your Masternode receiving address at https://mninfo.absolutecoin.net for your estimated reward times.

### 7.Install the sentinel
According to the instructions at [installing sentinel on linux](https://github.com/absolute-community/absolute/wiki/Installing-Sentinel-(V1.2)-on-Linux)