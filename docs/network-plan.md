# PokeRadar Network

## VirtualBox Network Config
Adapter 1 - NAT for outbound internet access for data retrieval later
Adapter 2 - Internal Network named PokeRadar
Lab subnet - 192.168.50.0/24
No Default Gateway configured on private adapter

## VMs
PokeRadar Oak HQ - 192.168.50.10/24 on enp0s8
PokeRadar Viridian - 192.168.50.11/24 on enp0s8

## Validating connection between the machines
Both static lab addresses stayed after reboot
Viridian to Oak ping successful: 4 packets, 0% packet loss
Oak to Viridian ping successful: 4 packets, 0% packet loss
SSH and Python communication has not been tested yet
Confirmd SSH is listening on Viridian Machine
Successfully administered Virdian from Oak and verified identity

## Established Connection to PokeAPI HTTPS
ran ping to establish external IP reachability
ran getent ahostsv4 pokeapi.co to test hostname resolution
then tested HTTPS API requestion using curl and options and it was successful

## Github and Git Progress
Connected a local Git Repo on Oak
Configured author and email for Github
Added public key to GitHub
Successfully pushed first documentation to Github

## Challenges faced and changes made
set hostnames to identify machines in terminal
Added internal network adapter so machines could communicate over PokeRadar network
Assigned Statis IP addresses because the private network has no DHCP
Generated unique machine IDs since cloning them copied the original ID.
Overwrote machine-id on accident but fixed and verified replacement ID and rebooted to confirm
Since machines were cloned they had the same SSH keys so we had generate unique host keys I did this running ssh-keygen which worked

