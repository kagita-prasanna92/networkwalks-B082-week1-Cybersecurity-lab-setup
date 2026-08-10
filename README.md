# networkwalks-B082-week1-Cybersecurity-lab-setup
🔹 Project: Cybersecurity Virtual Lab Environment
I successfully completed Week 1 of my Cybersecurity Lab Setup as part of my learning journey with NetworkWalks.
The objective of this project was to build a safe and isolated virtual environment using VirtualBox and Kali Linux for cybersecurity practice, networking exercises, vulnerability assessment, and security testing.
🛠️ Steps Completed
Step 1: Install 7-Zip
Installed 7-Zip to extract compressed virtual machine files and other cybersecurity lab resources.
Step 2: Install VirtualBox
Installed Oracle VirtualBox to create and manage virtual machines on my system.
Step 3: Configure VirtualBox Networking
Created and configured a NAT Network to allow controlled communication between virtual machines.
Example network: 10.0.2.0/24
Step 4: Download Kali Linux
Downloaded the Kali Linux VirtualBox image and prepared it for the lab environment.
Step 5: Import Kali Linux VM
Imported the Kali Linux virtual machine into VirtualBox and verified the VM configuration.
Step 6: Configure VM Hardware
Configured appropriate:
RAM
CPU cores
Storage
Network adapter
Display settings
Step 7: Configure Kali Linux Network
Checked the network interface and verified that Kali Linux received an IP address.
Useful commands:
ip addr
ip route
Step 8: Test Network Connectivity
Verified connectivity between Kali Linux and the configured network.
ping -c 4 8.8.8.8
Step 9: Update Kali Linux
Updated the system packages to ensure the lab environment was current.
sudo apt update
sudo apt upgrade
Step 10: Verify Security Tools
Checked the availability of common cybersecurity tools provided with Kali Linux and prepared the environment for future exercises.
Step 11: Create a Lab Snapshot
Created a VirtualBox snapshot of the clean Kali Linux environment. This allows the lab to be restored easily after practical exercises.
Step 12: Final Lab Verification
Verified:
Kali Linux boots successfully
Network adapter works
IP address is assigned
Internet/network connectivity works
VirtualBox configuration is stable
Snapshot is available
🎯 What I Learned
Through this project, I gained practical experience with:
Virtual machine deployment
VirtualBox configuration
NAT networking
Linux network configuration
IP addressing and troubleshooting
Kali Linux environment setup
Basic network connectivity testing
Creating a controlled cybersecurity lab
🚀 Outcome
The Cybersecurity Virtual Lab Environment is successfully configured and ready for upcoming hands-on exercises, including networking, security monitoring, vulnerability assessment, and other cybersecurity practical activities.
Project: Cybersecurity Lab Setup
Organization: NetworkWalks
Week: 1
Focus: Virtualization, Networking & Kali Linux
Status: ✅ Completed
