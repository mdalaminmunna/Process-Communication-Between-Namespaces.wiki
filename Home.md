# Welcome to the Process Communication Between Namespaces Wiki!

## Communicating between process and different namespaces.

This guide outlines the steps to create two namespaces, blue-ns and lemon-ns, and establish a virtual Ethernet network using veth interfaces. The goal is to enable communication between the namespaces and processes, allowing them to ping or curl from one namespace to another.

## Prerequisites

Linux operating system

Root or sudo access

Packages

```
sudo apt update
sudo apt upgrade -y
sudo apt install iproute2 -y
sudo apt install net-tools
sudo apt install curl telnet tcpdump iputils-ping -y
```

## Steps

## 1. Enable IP forwarding in the Linux kernel:

```
sudo sysctl -w net.ipv4.ip_forward=1
```

This step enables IP forwarding in the Linux kernel, allowing the namespaces to communicate.

## 2. Create namespaces:

```
sudo ip netns add blue-ns
sudo ip netns add lemon-ns
```

This step creates two namespaces named blue-ns and lemon-ns. We can list our namespaces by running `ip netns list`.

## 3. Create the virtual Ethernet link pair:

```
sudo ip link add veth-blue type veth peer name veth-lemon
```

This command creates a virtual Ethernet link pair consisting of veth-blue and veth-lemon at **_root namespace_**.

To verify, run `sudo ip link list`.

## 4. Set the cable as NIC (Network Interface Controller)

```
sudo ip link set veth-blue netns blue-ns
sudo ip link set veth-lemon netns lemon-ns
```

This command acts as **_NIC_** link pair consisting of veth-blue and veth-lemon.

To verify, run `sudo ip netns exec blue-ns ip link` and `sudo ip netns exec lemon-ns ip link`.

As we can see, the interface has been created, but it's **DOWN** and has no IP. Now assign an IP address and turn it **UP**.

## 5. Assign IP Addresses to the Interfaces

```
sudo ip netns exec blue-ns ip addr add 192.168.0.1/24 dev veth-blue
sudo ip netns exec lemon-ns ip addr add 192.168.0.2/24 dev veth-lemon
```

This step assigns IP addresses to the veth-blue interface in the blue-ns and the veth-lemon interface in the lemon-ns.

To verify, run `sudo ip netns exec blue-ns ip addr` and `sudo ip netns exec lemon-ns ip addr`.

## 6. Set the Interface Up

```
sudo ip netns exec blue-ns ip link set veth-blue up
sudo ip netns exec lemon-ns ip link set veth-lemon up
```

These commands set the veth-blue and veth-lemon interfaces **_UP_**, enabling them to transmit and receive data.

Now run again `sudo ip netns exec blue-ns ip link` and `sudo ip netns exec lemon-ns ip link` to verify.

## 7. Set Default Routes

```
sudo ip netns exec blue-ns ip route add default via 192.168.0.1 dev veth-blue
sudo ip netns exec lemon-ns ip route add default via 192.168.0.2 dev veth-lemon
```

These commands set the **default routes** within each namespace, allowing them to route network traffic.

To verify, run `sudo ip netns exec blue-ns ip route` and `sudo ip netns exec lemon-ns ip route`.

**In addition, the `route` command in the context of the `ip netns exec` allows you to view the routing tables to a specific network namespace. The routing table contains information about how network traffic should be forwarded or delivered.**

To view the routing table of the lemon-ns, we can execute the following command:

```
sudo ip netns exec lemon-ns route
sudo ip netns exec blue-ns route
```

## 8. Test Connectivity

```
sudo ip netns exec blue-ns ping 192.168.0.2
sudo ip netns exec lemon-ns ping 192.168.0.1
```

Use these commands to test the connectivity between the namespaces by pinging each other's IP address.

## 9. Create a server and run

We are now ready to create a server inside one namespace and ping or curl from another. Let's make a simple hello-world flask application.

```
from flask import Flask

app = Flask(__name__)

@app.route('/')
def hello_world():
    return 'Hello, World!'

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=3000, debug=True)
```

Use `sudo vim server.py` and write down these lines. Press `I for Insert` to enable writing mode. After completing the writing, press `ESC for Escape` and `:wq to Save and Exit`.

We must create a virtual environment and install packages to run this server.

```
python3 -m venv venv
source venv/bin/activate
pip3 install flask
```

Run `python3 server.py`, but before that, we need to enter the inside of one namespace. Let's try with the blue-ns namespace.

```
sudo ip netns exec blue-ns /bin/bash
```

Let's check the IP info. Run `ifconfig`.

Now, let's run the application.

```
source venv/bin/activate
python3 server.py
```

![Python Server](https://i.imgur.com/znGMawt.png)

## 10. Now, let's curl from another namespace

Let's get into the lemon-ns namespace from another window. Run `sudo ip netns exec lemon-ns /bin/bash`. Run `ifconfig`.

![Lemon Namespace](https://i.imgur.com/Zyf7aEO.png)

```
curl -v http://192.168.0.1:3000
```

![Text from Another Namespace](https://i.imgur.com/jDk4yzB.png)

Bingo!!!

## 11. Let's create one more server

```
from flask import Flask

app = Flask(__name__)

@app.route('/')
def hello_world():
    return 'Hello world from process 2'

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=3001, debug=True)
```

Run it from the blue-ns namespace and curl again from the lemon-ns namespace.

![New Python Server](https://i.imgur.com/E4auHoz.png)

```
curl -v http://192.168.0.1:3001
```

![New Text from Another Namespace](https://i.imgur.com/f4BqqtP.png)

Success!!!

## 12. Clean Up (Optional)

```
sudo ip netns del blue-ns
sudo ip netns del lemon-ns
```

If you want to remove the namespaces, run these commands to clean up the setup.