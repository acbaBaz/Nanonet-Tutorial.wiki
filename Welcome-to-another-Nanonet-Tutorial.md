Setup and try Nanonet.

Steps:
1. Download the image
2. Building a network test
3. Test srv6

Download the image:
#+ Download virtualbox image from [sr6-vbox](http://files.segment-routing.org/sr6-vbox.vdi.xz), its based on [segment-routing.org](http://segment-routing.org/index.php/Implementation/UsingTheVirtualMachine) with GUI interface

Building a network test:
#+ Run command line, type: cd nanonet
#+ Create a new topology: leafpad example.ntfl
#+ Setup the topology by save this network into example.ntfl
#  A B 1 02 100000
#  A C 1 02 100000
#  B C 1 02 100000
#+ Generate the topology: tools/ntfl2topo.sh example.ntfl Test > topos/example.py
#+ Build the network: ./build topos/example.py Test
#+ Run the network as root:
## sudo su
## sh Test.topo.sh
#+ Enter the network:
## ip netns exec A bash
## ip netns exec A ifconfig
#+ Record the loopback interface (lo) ipv6 address of Node A and Node C: 
#+ Ping the network
## ip netns exec A ping6 -I fc00:2:0:1::1 fc00:2:0:2::1
## see the result: