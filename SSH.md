
# SSH 

* [Introduction](#introduction)
   * [What is SSH?](#what-is-ssh)
* [How does it work?](#how-does-it-work)
* [SSH Communication](#ssh-communication)



## Introduction 
### What is SSH?
   * SSH stands for **Secured SHell".  
   * SSH is a protocol 
   * Allow two machines to communicate securely over a network

## How does it work?
   SSH uses cryptographic encryption to achieve secure communication.  Secure communication is established in the below steps:

* ### Cryptographic Setup
1. Before starting communication with a remote machine using SSH client machine has to generate a cryptographic key pair
1. Once the key pair is generated client shares his public key with the remote machine.  This public key is public by nature and can be distributed to anyone.  But a private key must be kept secret

* ### Cryptographic Communication
1. To establish communication client sends his public key identity with the connection request to the remote machine
1. Once the SSH server receives a connection request it matches the public key identity with all public keys available with it.
1. If the key is found in its list, the server generates a random secret key for the client and encrypts it with the client's public key, and sends it to the client.
1. As the only client has its private key it can decrypt the message to get the secret key sent by the remote.
1. Once the client has the secret key from the remote, it sends the remote a message encrypting it with the secret key to identify itself.
1. Once the remote receives the message encrypted with a secret key and remote can only decrypt it and marks the client as verified.
1. With this a secure communication tunnel is established.

![SSH Communication](https://github.com/swapnanimmala/knowledge/blob/main/ssh_connection.png)

## Generating cryptographic keypair for SSH
### MacOs and Linux based machines
> We use the _**ssh-keygen**_ tool to generate key pairs.  Below is the command
#### Syntax:
```
   ssh-keygen -t <algorithm> -b <key-size>

```

#### Example:

```shell script

   ssh-keygen -t rsa -b 4096

```
   * When you run the command it asks for the file to save.  Press enter if you want to go by the default name.  By default the tool stores public and private keys in _id_\<algorithm_name\>.pub_ and _id_\<algorithm_name\>_ respectively.
   * Next it asks passphrase and confirmation of the passphrase.  You can choose to press enter to generate key pair without passphrase

#### Sample Output
![output](https://github.com/swapnanimmala/knowledge/blob/main/ssh-keygen-output.png)
### Windows
   > As windows do not come with a UNIX shell neither ssh nor ssh-keygen tools are available by default.  To get these we can choose to go by the two below methods
#### Windows Powershell
   > If you are on Windows 10 or above widows app store provides a _**PowerShell App**_ that provides you with the required shell.

#### Third-party tools
   ##### Shell with SSH
   > * Git software distribution comes with a UNIX shell called GitBash.  You can install it and use git bash for shell commands and ssh.
   > * Alternatively you can choose to download _**Putty**_ software for ssh
   ##### Key Generator
   > * Putty also offers software _**puttykeygen**_ which can be used for key pair generation

   

