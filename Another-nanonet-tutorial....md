This tutorial is based on [nanonet](http://segment-routing.org/index.php/Testing/Nanonet) and consist of following steps.
1. Download the image
2. Building a network test
3. Test srv6

## Download the image:
+ Download virtualbox image from [sr6-vbox-GUI](http://www.mediafire.com/file/bktud11p4nd07xb/sr6_vbox_gui.ova), its based on [segment-routing.org](http://segment-routing.org/index.php/Implementation/UsingTheVirtualMachine) with GUI interface

## Building a network test:
+ Run command line, type: `cd nanonet`
+ Create a new topology: `leafpad example.ntfl`
+ Setup the topology by save this network into example.ntfl
    <br />`A B 1 0.2 100000`  <br />
    `A C 1 0.2 100000`  <br />
    `B C 1 0.2 100000`  <br />

+ Generate the topology: `tools/ntfl2topo.sh example.ntfl Test > topos/example.py`
+ Build the network: `./build topos/example.py Test`

## Test segment routing ipv6
+ Run the network as root:
    <br />`sudo su`  <br />
    `sh Test.topo.sh`  <br />
+ Enter to node A:
    <br />`ip netns exec A bash`   <br />
+ Record the loopback interface (lo) ipv6 address of Node A and Node C: 
    <br />`ip netns exec A ifconfig`<br />
    ` inet6 addr: fc00:2:0:1::1/64 Scope:Global`<br />
    `ip netns exec C ifconfig`<br />
    ` inet6 addr: fc00:2:0:2::1/64 Scope:Global`<br />

+ Ping the network from A to C:
    <br />`ip netns exec A ping6 -I fc00:2:0:1::1 fc00:2:0:2::1`<br />
+ Result:
   <br />`PING fc00:2:0:2::1(fc00:2:0:2::1) from fc00:2:0:1::1 : 56 data bytes`<br />
   ` 64 bytes from fc00:2:0:2::1: icmp_seq=1 ttl=64 time=4.12 ms`<br />
   ` 64 bytes from fc00:2:0:2::1: icmp_seq=2 ttl=64 time=4.12 ms`<br />
   ` 64 bytes from fc00:2:0:2::1: icmp_seq=3 ttl=64 time=4.23 ms`<br />