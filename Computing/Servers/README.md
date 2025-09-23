# Server

## Navigation

- [🏠️ Home](../../README.md)
- [⤴️ Up](../README.md)

## What is a Server?

A server is a computer that is intended purpose is to be connected to a network and provide a service like an appliance.

If you needed an app to run 24/7 and be available remotely, you would use a server to *host* your application, this could be a website, an API, a game server or any custom tool you may want to use. 

A server can achieve this by having the app installed / running and being switched on 24/7, typically a server is connected to a network and this allows the application to be accessed.

### Server Example


John has a business cleaning windows, he would like to *generate a web presence* to allow customers to find him online, he wants to keep costs to a minimum and ideally he'd like full control.

John could setup a server in his garage with Ubuntu installed and he could host a Wordpress CMS on his server via a Docker Container.

#### Johns Server


Onions, Ogres, Servers and Cake all have layers, below is a diagram to represent the layers of John's server, The physical machine is on the outside, He installed `Ubuntu` on the *bare metal* as the OS, followed by `Docker` on the OS, he then run a `Docker Stack` containing 2 containers, a database for his blog posts to be stored and an instance of the [official Wordpress container](https://hub.docker.com/_/wordpress).

````mermaid
architecture-beta
    group server(mdi:server)[Server]
    group os(logos:ubuntu)[Ubuntu] in server
    group docker(logos:docker-icon)[Docker] in os
    group wpstack[Wordpress Docker Stack] in docker
    
    service wordpress(internet)[Wordpress Web] in wpstack
    service wpdb(database)[Wordpress DB] in wpstack
````

## How do I make a server?

First you'll need a computer, maybe an old one to practice with, if your server is going to be publicly available, you'll want a decent router to be able to use features like *port forwarding*, *Custom DNS settings*, *NAT Translation* etc. 

These features are not always available on routers provided by ISPs but sometimes you can be pleasantly surprised so check before you buy.  

Secondly you'll need an OS, I recommend something like [Ubuntu Server](https://ubuntu.com/download/server), it's stable and has a huge community with lost of tutorials and documentation.

## Why use a Server?

When we say server, we could be talking about the service stack, the OS or the physical box itself, for this section we'll concentrate on the physical machine.

Servers are purpose built machines, typically with multiple power supplies for redundancy and way more storage and RAM than the typical Desktop computer, but you can also use a [Virtual Machine](../../Infrastructure/Virtual_Machines/README.md) but the software would mostly stay the same.

### Examples of Servers

Servers come in a few flavours including Tower format, where the server is in a free-standing desktop tower-style case but usually they will be in a server rack mount formate like below.

[![Server Rack in a data centre](assets/serverRack.png)](assets/serverRack.png)

This is the most common format, and if you look at the picture below you'll notice something about this design... all of the airflow goes one way!

[![Rack mount server with lid open revealing internal components](assets/openServer.png)](assets/openServer.png)

Air is sucking in through the front and ejected out the back, there is also drive bays in the front for all the storage, in a server there is usually at least 2 of every component.

In the picture above, from front to back you can see:

- 24 drive bays
- 4 High Speed Fans
- 24 RAM Slots
- 2 CPU sockets
- 2 Power Supplies (back right)

This makes a hell of a machine that can run 10's even hundreds of applications all at once 24/7 (providing nothing crashes)

## Resources

- [Bargain Hardware](https://www.bargainhardware.co.uk/)
  
  Sellers of refurbished hardware such as Servers, Business Laptops, Old RAM and networking hardware

- [Ubuntu Server](https://ubuntu.com/download/server)

  Great server OS with a huge community, supported by most projects due to an LTS service model.
