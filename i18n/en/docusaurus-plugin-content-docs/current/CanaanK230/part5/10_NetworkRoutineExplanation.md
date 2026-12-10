---
sidebar_position: 10
---
# 5. Networking examples

## 1. network - wlan routine {#1-network---wlan-例程}

This sample program is used to demonstrate a network wlan function on the CanMV development board.

```
import network

def sta_test():
    sta=network.WLAN(0)
    #Check if sta is activated
    print(sta.active())
    #View sta status
    print(sta.status())
    #Scan and print results
    print(sta.scan())
    #Sta Connection AP
    print(sta.connect("wjx_pc","12345678"))
    #State
    print(sta.status())
    #View IP Configuration
    print(sta.ifconfig())
    #Check if you are connected
    print(sta.isconnected())
    #Disconnect
    print(sta.disconnect())
    #Connection ap
    print(sta.connect("wjx_pc","12345678"))
    #View the status
    print(sta.status())


def ap_test():
    ap=network.WLAN(network.AP_IF)
    #Check if the ap is activated
    print(ap.active())
    #Configure and create an ap
    ap.config(ssid='k230_ap_wjx', channel=11, key='12345678')
    #The number of the 1st
    print(ap.config('ssid'))
    #View the channel of ap
    print(ap.config('channel'))
    #View all configurations of ap
    print(ap.config())
    #View the status of ap
    print(ap.status())
    #Connect to the Internet
    print(ap.isconnected())

sta_test()
ap_test()
```



For the interface definition, see [socket](https://www.kendryte.com/k230_canmv/main/zh/api/extmod/K230_CanMV_socket模块API手册.html)、[network](https://www.kendryte.com/k230_canmv/main/zh/api/extmod/K230_CanMV_network模块API手册.html)

------

## 2. tcp - client routine {#2-tcp---client-例程}

This sample program is used to demonstrate the functionality of a tcp client on the CanMV development board.

```
#TCP/UDP Socket Debugging Tool
import socket
import time

PORT=60000

def client():
    #Get address and port number Corresponding address
    ai = socket.getaddrinfo("10.100.228.5", PORT)
    #ai = socket.getaddrinfo("10.10.1.94", PORT)
    print("Address infos:", ai)
    addr = ai[0][-1]

    print("Connect address:", addr)
    #Creating a socket
    s = socket.socket(socket.AF_INET, socket.SOCK_STREAM, 0)
    #Connection address
    s.connect(addr)

    for i in range(10):
        str="K230 tcp client send test {0} \r\n".format(i)
        print(str)
        #print(s.send(str))
        #Send string
        print(s.write(str))
        time.sleep(0.2)
        #time.sleep(1)
        #print(s.recv(4096))
        #print(s.read())
    #1 second delay
    time.sleep(1)
    #Close socket
    s.close()
    print("end")

#main()
client()
```



For the interface definition, see [socket](https://www.kendryte.com/k230_canmv/main/zh/api/extmod/K230_CanMV_socket模块API手册.html)、[network](https://www.kendryte.com/k230_canmv/main/zh/api/extmod/K230_CanMV_network模块API手册.html)

------

## 3. udp - server routine {#3-udp---server-例程}

This sample program is used to demonstrate the functionality of an udp server on the CanMV development board.

```
#TCP/UDP Socket Debugging Tool
import socket
import time
import network
PORT=60000


def udpserver():
    #Get address and port number corresponding address
    ai = socket.getaddrinfo("0.0.0.0", PORT)
    #ai = socket.getaddrinfo("10.10.1.94", 60000)
    print("Address infos:", ai)
    addr = ai[0][-1]

    print("udp server %s port:%d\n" % ((network.LAN().ifconfig()[0]),PORT))
    #Creating a socket
    s = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
    #Set Properties
    s.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
    #Binding
    s.bind(addr)
    print("a")
    #Delay
    time.sleep(1)

    for j in range(10):
        try:
            #Acceptance of content
            data, addr = s.recvfrom(800)
            print("b")
        except:
            continue
        #Print content
        print("recv %d" % j,data,addr)
        #The content of the response
        s.sendto(b"%s have recv count=%d " % (data,j), addr)
    #Close
    s.close()
    print("udp server exit!!")




#main()
udpserver()
```



For the interface definition, see [socket](https://www.kendryte.com/k230_canmv/main/zh/api/extmod/K230_CanMV_socket模块API手册.html)、[network](https://www.kendryte.com/k230_canmv/main/zh/api/extmod/K230_CanMV_network模块API手册.html)

------

## 4. http - client routine {#4-http---client-例程}

This sample program is used to demonstrate the functionality of an http client on the CanMV development board.

```
import socket


def main(use_stream=True):
    #Create a socket
    s = socket.socket()
    #Get address and port number Corresponding address
    ai = socket.getaddrinfo("www.baidu.com", 80)
    #ai = socket.getaddrinfo("10.100.228.5", 8080)

    print("Address infos:", ai)
    addr = ai[0][-1]

    print("Connect address:", addr)
    #Connection
    s.connect(addr)

    if use_stream:
        # MicroPython socket objects support stream (aka file) interface
        # directly, but the line below is needed for CPython.
        s = s.makefile("rwb", 0)
        #Sending HTTP requests
        s.write(b"GET /index.html HTTP/1.0\r\n\r\n")
        #Print request content
        print(s.read())
    else:
        #Sending HTTP requests
        s.send(b"GET /index.html HTTP/1.0\r\n\r\n")
        #Print request content
        print(s.recv(4096))
        #print(s.read())
    #Close socket
    s.close()


#main()
main(use_stream=True)
main(use_stream=False)
```



For the interface definition, see [socket](https://www.kendryte.com/k230_canmv/main/zh/api/extmod/K230_CanMV_socket模块API手册.html)、[network](https://www.kendryte.com/k230_canmv/main/zh/api/extmod/K230_CanMV_network模块API手册.html)

------

## 5. udp - client routine {#5-udp---client-例程}

This sample program is used to demonstrate the functionality of an udp client on the CanMV development board.

```
#TCP/UDP Socket Debugging Tool
import socket
import time


def udpclient():
    #Get address and port number Corresponding address
    ai = socket.getaddrinfo("10.100.228.5", 60000)
    #ai = socket.getaddrinfo("10.10.1.94", 60000)
    print("Address infos:", ai)
    addr = ai[0][-1]

    print("Connect address:", addr)
    #Creating a socket
    s = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)



    for i in range(10):
        str="K230 udp client send test {0} \r\n".format(i)
        print(str)
        #Send string
        print(s.sendto(str,addr))
        #Delay
        time.sleep(0.2)
        #time.sleep(1)
        #print(s.recv(4096))
        #print(s.read())
    #Delay
    time.sleep(1)
    #Close
    s.close()
    print("end")



#main()
udpclient()
```



For the interface definition, see [socket](https://www.kendryte.com/k230_canmv/main/zh/api/extmod/K230_CanMV_socket模块API手册.html)、[network](https://www.kendryte.com/k230_canmv/main/zh/api/extmod/K230_CanMV_network模块API手册.html)

------

## 6. http - server routine {#6-http---server-例程}

This sample program is used to demonstrate the functionality of a http server on the CanMV development board.

```
# port from micropython/examples/network/http_server.py
import socket
import network
import time
# print(network.LAN().ifconfig()[0])
# print("Listening, connect your browser to http://%s:8081/" % (network.LAN().ifconfig()[0]))

CONTENT = b"""\
HTTP/1.0 200 OK

Hello #%d from k230 canmv MicroPython!
"""


def main(micropython_optimize=True):
    #Creating a socket
    s = socket.socket()
    #Get address and port number Corresponding address
    # Binding to all interfaces - server will be accessible to other hosts!
    ai = socket.getaddrinfo("0.0.0.0", 8081)
    print("Bind address info:", ai)
    addr = ai[0][-1]
    #Set Properties
    s.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
    #Binding address
    s.bind(addr)
    #Start listening.
    s.listen(5)
    print("Listening, connect your browser to http://%s:8081/" % (network.LAN().ifconfig()[0]))

    counter = 0
    while True:
        #Accept connection
        res = s.accept()
        client_sock = res[0]
        client_addr = res[1]
        print("Client address:", client_addr)
        print("Client socket:", client_sock)
        #Non-blocking mode
        client_sock.setblocking(False)
        if not micropython_optimize:
            # To read line-oriented protocol (like HTTP) from a socket (and
            # avoid short read problem), it must be wrapped in a stream (aka
            # file-like) object. That's how you do it in CPython:
            client_stream = client_sock.makefile("rwb")
        else:
            # .. but MicroPython socket objects support stream interface
            # directly, so calling .makefile() method is not required. If
            # you develop application which will run only on MicroPython,
            # especially on a resource-constrained embedded device, you
            # may take this shortcut to save resources.
            client_stream = client_sock

        print("Request:")
        #Access to content
        req = client_stream.read()
        print(req)

        while True:
            #Access to content
            h = client_stream.read()
            if h == b"" or h == b"\r\n":
                break
            print(h)
        #The content of the response
        client_stream.write(CONTENT % counter)
        #time.sleep(0.5)
        #Close
        client_stream.close()
        # if not micropython_optimize:
        #     client_sock.close()
        counter += 1
        #print("wjx", counter)
        if counter > 20 :
            print("http server exit!")
            #Close
            s.close()
            break


main()
```



For the interface definition, see [socket](https://www.kendryte.com/k230_canmv/main/zh/api/extmod/K230_CanMV_socket模块API手册.html)、[network](https://www.kendryte.com/k230_canmv/main/zh/api/extmod/K230_CanMV_network模块API手册.html)

------

------

## 7. tcp - server routine {#7-tcp---server-例程}

This sample program is used to demonstrate the functionality of a tcp server on the CanMV development board.

```
#TCP/UDP Socket Debugging Tool
import socket
import network
import time
PORT=60000


CONTENT = b"""
Hello #%d from k230 canmv MicroPython!
"""



def server():
    counter=1
    #Get address and port number Corresponding address
    #ai = socket.getaddrinfo("10.100.228.5", 8000)
    ai = socket.getaddrinfo("0.0.0.0", PORT)
    print("Address infos:", ai,PORT)
    addr = ai[0][-1]

    print("Connect address:", addr)
    #Creating a socket
    s = socket.socket(socket.AF_INET, socket.SOCK_STREAM, 0)
    #Set Properties
    s.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
    #Binding
    s.bind(addr)
    #Tapping
    s.listen(5)
    print("tcp server %s port:%d\n" % ((network.LAN().ifconfig()[0]),PORT))


    while True:
        #Accept connection
        res = s.accept()
        client_sock = res[0]
        client_addr = res[1]
        print("Client address:", client_addr)
        print("Client socket:", client_sock)
        client_sock.setblocking(False)

        client_stream = client_sock
        #Send Character Transfer
        client_stream.write(CONTENT % counter)

        while True:
            #Reading the content
            h = client_stream.read()
            if h != b"" :
                print(h)
                #The content of the response
                client_stream.write("recv :%s" % h)

            if "end" in h :
                #Close socket
                client_stream.close()
                break

        counter += 1
        if counter > 10 :
            print("server exit!")
            #Close
            s.close()
            break

#main()
server()
```



For the interface definition, see [socket](https://www.kendryte.com/k230_canmv/main/zh/api/extmod/K230_CanMV_socket模块API手册.html)、[network](https://www.kendryte.com/k230_canmv/main/zh/api/extmod/K230_CanMV_network模块API手册.html)

------

## 8. network - lan routine {#8-network---lan-例程}

This sample program is used to demonstrate the functionality of a network lan on the CanMV development board.

```
import network


def main():
    #Access to LAN interface
    a=network.LAN()
    #Whether the access port is in use
    print(a.active())
    #Close the port
    print(a.active(0))
    #Enabling gateway
    print(a.active(1))
    #View port IP, mask, gateway, DNS configuration
    print(a.ifconfig())
    #Setting up the port IP, mask, gateway, DNS configuration
    print(a.ifconfig(('192.168.0.4', '255.255.255.0', '192.168.0.1', '8.8.8.8')))
    #View port IP, mask, gateway, DNS configuration
    print(a.ifconfig())
    #Set the port to DHCP mode
    print(a.ifconfig("dhcp"))
    #View port IP, mask, gateway, DNS configuration
    print(a.ifconfig())
    #MAC Address:
    print(a.config("mac"))
    #MAC Address:
    print(a.config(mac="42:EA:D0:C2:0D:83"))
    #MAC Address:
    print(a.config("mac"))
    #Set the port to DHCP mode
    print(a.ifconfig("dhcp"))
    #View port IP, mask, gateway, DNS configuration
    print(a.ifconfig())




main()
```



For the interface definition, see [socket](https://www.kendryte.com/k230_canmv/main/zh/api/extmod/K230_CanMV_socket模块API手册.html)、[network](https://www.kendryte.com/k230_canmv/main/zh/api/extmod/K230_CanMV_network模块API手册.html)
