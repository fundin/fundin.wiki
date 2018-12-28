## How this script works ?

The script installs and configures everything related to the masternode on your Linux VPS saving you time. The following steps are done by the script:

Create MN - Asks you if you want to create a Masternode -Provide Private Key - This will update the Configuration wile with your Private Key

* Ubuntu version 18.04 - This will check you are running required version of Ubuntu

## Getting started
Choose a Ubuntu 18.04 VPS from a provider like [Digital Ocean](https://m.do.co/c/f0f2306694c9) or [Vultr VPS Server](https://www.vultr.com/?ref=7578531) with root access runing Ubuntu 18.04 x64 operation with the following minimum specs:

1GHZ CPU Core
1GB of ram

You need 10,000 FDN plus fee for each Masternode in your desktop cold wallet.

## Cold Wallet (GUI- Windows etc) Setup

Open your wallet on your desktop.
* Click Settings -> Options -> Wallet
* Check Enable coin control features Press Ok (you will need to restart the wallet)

### Create Private Key Required for Auto Script

Go to the Tools -> Debug console type: `masternode genkey`

You should see a long key that looks like: 4CquYrCMXvStgFunD1nTdYBDqj89cG5Dqh1kRgpfLtKkxyZjVoX

The above generated masternode genkey is your private key; you will need to enter the same key on your VPS’s fundin.conf file later.

### Send the Collateral

Click on **Receive** and create a **New address** for your MN (name it whatever you want i.e FDN-01 or MN01 Unlock your wallet if you have encrypted it and uncheck just for staking

Now send yourself EXACTLY 10,000 FDN in one transaction to your newly created MN address (no more or less) otherwise the masternode will not function and you will receive a “Could not find suitable coins” error.

After sending and waiting for 6 confirmations, go to HELP -> DEBUG WINDOW -> CONSOLE

Type: `masternode outputs`

`
{
  "F5ht90Wr56NGdft7k4RT5MRHvdzhsrbNJst90Wr56NGdft7k4RT" : "1"
}
`


(this is the Transaction ID or TXHASH for the 10000 FDN you sent, if you have multiple MN that are unlocked you will see multiple entries here so make sure you get the correct ID or Lock the MN's before doing this

### VPS Setup

Step 1 Log into your VPS (we recommend using Putty for Windows & terminal for Linux & Mac)
Copy and paste each of the three lines and hit `Return` after each one to load the script

`wget https://raw.githubusercontent.com/fundin/fundin/master/script/Fundin_Masternode_Autoscript.sh`
 
`chmod +x Fundin_Masternode_Autoscript.sh`

`./Fundin_Masternode_Autoscript.sh`


### Follow the prompts -
Step 2 Will take 5-10 Minutes
Step 3 Will Prompt for Y / N
Step 6-7 Will take 30-60 minutes
Step 10 will ouput What you need to enter into the Masternode.Conf

### Cold Wallet (GUI- Windows etc) Setup Part 2

Let you VPS wallet synchronize fully. Then set up your Masternode in the wallet this is the Transaction ID or TXHASH for the 10000 FDN you sent, if you have multiple MN that are unlocked you will see multiple entries here so make sure you get the correct ID

Copy the Transaction Id or Output and note the last digit which will either be 1 or 0 Go to the masternode tab – MY MASTERNODES and click on Create

* Alias- is the name you want to give i.e FDN-MN01 or MN01 etc
* Address: You must put the port number separated by Colon after the ip address. For example: 144.202.85.171:7777
* Privkey that you generated from Cold Wallet Part 1 with masternode genkey
* TxHash: Enter the key from masternode outputs command above (without “” )
* Output Index: Enter either 1 or 0 Leave Reward Address and percent empty/blank (recommended) (unless you want to send MN rewards to another address)
Now click on Update button and you should your entry like the below:

Click on Start Wait 2-5 minutes and click on Update. Your Masternode should be running.

On your VPS (Ubuntu server) you can type: ./fundin-cli masternode debug If it says: “masternode started remotely” then it was successful.

Your first rewards can take sometime based on total no. of active masternodes but as long as Masternode is running (Keep an eye) you should be good. If you restart it will be sometime for a reward