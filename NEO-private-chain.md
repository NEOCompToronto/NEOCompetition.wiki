# Procedures to setup NEO private chain

If one is interested in trying out his own private chain, please read on. Or to use our currently running private chain as is, please go to [Use our current NEO private chain](#use-our-current-neo-private-chain). 

### 1. Setup 4 Windows 10 VMs in Azure
Azure portal: https://portal.azure.com/  
By starting a free trial I got $250 credit to begin with, I'll see if it affords my 4 VMs running for the next 40 days.  
Record the user name and password so that you can access the VMs in step 3.  

### 2. Allow port 10331-10334 from "Network Security Group"
in Azure portal, each VM has its own virtual network. Do do the following for all 4 VMs:  
Azure portal -> Network interfaces -> [private network of the VM] -> Network security group -> add inbound security rule.

### 3. connect to VM
in Azure portal select VM and click "connect" to download a rdp file to local computer.  
use Microsoft remote desktop tool to open the rdp file and connect to the corresponding VM. In my case I'm using Mac and the tool is called "Microsoft Remote Desktop". You'll find download links from Azure portal.

### 4. install dotnet core and neo-cli on all 4 VMs
for more details please refer to http://docs.neo.org/zh-cn/node/setup.html

### 5. Allow port 10331-10334 from Windows firewall
on all 4 VMs, Control Panel -> Windows Defender Firewall -> Advanced Settings -> Inbound Rules -> Add  
allow TCP 10331-10334 and UDP 10331-10334 respectively

### 6. Create the wallets and config the nodes on VMs
locally using neo-cli to create 4 wallets, modify neo-cli/protocol.json accordingly  
copy protocol.json and corresponding walletX.json to each VM under neo-cli folder (wallet1.json goes to VM1 and so on)  
for more details please refer to http://docs.neo.org/zh-cn/node/private-chain.html

### 7. open wallet and start consensus from all the VMs
for more details please refer to http://docs.neo.org/zh-cn/node/private-chain.html

### 8. verify the private using local neo gui
replace the protocol.json of your local neo-gui installation.  
start neo gui, check height and connected info at its bottom left corner. Within seconds you should see nonzero connection, within 10 minutes heights should start to increase.  
for more details please refer to http://docs.neo.org/zh-cn/node/private-chain.html

### 9. add multi-signature address and retrieve 100m NEO
for more details please refer to http://docs.neo.org/zh-cn/node/private-chain.html

# Use our current NEO private chain
1. replace the protocol.json of your local neo-gui installation with the following content:
```
{
  "ProtocolConfiguration": {
    "Magic": 1231781004,
    "AddressVersion": 23,
    "StandbyValidators": [
      "0332283be8f44067c9fd52f62ce542af885f37bb025ea8d75bb9e49920998ba188",
      "02eeff3a810c0fb3c3d16305666f8294db1d4258b36d767ad78498ae5f7149dbd0",
      "03354db4ff06d98ebef4b597d5fe235392d3c4e4143e67972c3646860ec3b2c4c1",
      "039486b0ffd6f704bd435bbcf7eaa62ab66a1740cf92c6cfe1b4502b117bcbdfd0"
    ],
    "SeedList": [
      "40.71.188.29:10333",
      "52.191.197.121:10333",
      "40.70.14.223:10333",
      "40.79.38.178:10333"
    ],
    "SystemFee": {
      "EnrollmentTransaction": 0,
      "IssueTransaction": 0,
      "PublishTransaction": 0,
      "RegisterTransaction": 0
    }
  }
}
```

2. start neo gui, check height and connected info at its bottom left corner. Within seconds you should see nonzero connection, within 10 minutes heights should start to increase.  
3. create your wallet and send me the public key I'll send over some NEO.  
  
  
Any problem please contact Matthew.

