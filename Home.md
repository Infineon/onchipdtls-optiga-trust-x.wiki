# On-Chip DTLS example with OPTIGA™ Trust X Evaluation Kit

<a name="top"></a>

[tocstart]: # (toc start)

  * [Introduction](#introduction)
  * [Code footprint](#code_footprint)
  * [Project Structure](#project_structure)
  * [Setup overview](#setup_overview)
  * [Code footprint](#code_footptint)
  * [Datagramm Transport Layer Security Protocol (DTLS)](#dtls)
      * [Introduction to DTLS](#dtls_intro) 
      * [Generic DTLS 1.2 handshake](#dtls_generic_flow) 
      * [On-chip DTLS 1.2 with OPTIGA™ Trust X](#dtls_optiga_flow) 
  * [Setting up DTLS Client](#setting_up_dtls_client)
      * [Getting the code](#getting_the_code)
      * [Getting DAVE™](#getting_dave)
      * [Work with Get Started project in DAVE™](#work_with_project)
          * [Import](#import_project)
          * [Build](#build_project)
          * [Flash and Debug](#flash_debug_project)
  * [Setting up DTLS Server](#setting_up_dtls_server)
      * [Network interface configuration](#establishing_communication)
          * [Windows](#configuration_windows)
          * [Raspberry Pi](#configuration_linux)
      * [OpenSSL Configuration](#openssl_configuration)
          * [Windows](#configuration_openssl_windows)
          * [Raspberry Pi](#configuration_openssl_linux)
  * [Testing](#testing)

[tocend]: # (toc end)

<a name="introduction"></a>
## Introduction

<a name="project_structure"></a>
## Project structure
The project consist of the DAVE™ specific files and folders, and an integrated git submodule from the OPTIGA™ Trust X hostcode [repository][optiga_repo].
This is a ready to work DAVE™ project prepared to demonstrate features of the OPTIGA™ Trust X security chip.

<a name="setup_overview"></a>
## Setup overview
One possible setup is depicted below:

![On-chip DTLS Setup](https://github.com/Infineon/Assets/raw/master/Pictures/optiga_trust_x_stack_onchipdtls_setup.jpg)

_Note: Alternatively you can configure your PC/laptop to work as an DTLS Server. However your system should not have firewall rules for UDP port 50000._

<a name="code_footprint"></a>
## Code footprint

All measurements in [this](https://github.com/Infineon/optiga-trust-x/wiki/Code-Footprint) Wiki entry were performed with the setup explained above 

[Top](#top)

<a name="dtls"></a>
## Datagramm Transport Layer Security Protocol (DTLS)

<a name="dtls_intro"></a>
### Introduction to DTLS
   [TLS](https://tools.ietf.org/html/rfc2246) is the most widely deployed protocol for securing network
   traffic.  It is widely used for protecting Web traffic and for e-mail
   protocols such as IMAP and POP.  The primary advantage
   of TLS is that it provides a transparent connection-oriented channel.
   Thus, it is easy to secure an application protocol by inserting TLS
   between the application layer and the transport layer.  However, TLS
   must run over a reliable transport channel -- typically [TCP](https://tools.ietf.org/html/rfc793).
   Therefore, it cannot be used to secure unreliable datagram traffic.

   An increasing number of application layer protocols have been
   designed that use UDP transport.  In particular, protocols such as
   the Session Initiation Protocol (SIP) and electronic gaming
   protocols are increasingly popular.  (Note that SIP can run over both
   TCP and UDP, but that there are situations in which [UDP](https://tools.ietf.org/html/rfc768) is
   preferable.)  Currently, designers of these applications are faced
   with a number of unsatisfactory choices.  First, they can use [IPsec](https://tools.ietf.org/html/rfc4301).  However, for a number of reasons detailed in [RFC5406](https://tools.ietf.org/html/rfc5406),
   this is only suitable for some applications.  Second, they can design
   a custom application layer security protocol.  Unfortunately,
   although application layer security protocols generally provide
   superior security properties (e.g., end-to-end security in the case
   of S/MIME), they typically require a large amount of effort to design
   -- in contrast to the relatively small amount of effort required to
   run the protocol over TLS.

   In many cases, the most desirable way to secure client/server
   applications would be to use TLS; however, the requirement for
   datagram semantics automatically prohibits use of TLS.  This memo
   describes a protocol for this purpose: Datagram Transport Layer
   Security (DTLS).  DTLS is deliberately designed to be as similar to
   TLS as possible, both to minimize new security invention and to
   maximize the amount of code and infrastructure reuse.

   [DTLS 1.0](https://tools.ietf.org/html/rfc4347) was originally defined as a delta from [TLS 1.1](https://tools.ietf.org/html/rfc4346).
   This document introduces a new version of DTLS, DTLS 1.2, which is
   defined as a series of deltas to [TLS 1.2](https://tools.ietf.org/html/rfc5246).  There is no DTLS
   1.1; that version number was skipped in order to harmonize version
   numbers with TLS.  This version also clarifies some confusing points
   in the DTLS 1.0 specification.

   Implementations that speak both DTLS 1.2 and DTLS 1.0 can
   interoperate with those that speak only DTLS 1.0 (using DTLS 1.0 of
   course), just as TLS 1.2 implementations can interoperate with
   previous versions of TLS (see Appendix E.1 of TLS 1.2 for details),
   with the exception that there is no DTLS version of SSLv2 or SSLv3,
   so backward compatibility issues for those protocols do not apply.

For more details about the protocol please refer to the standard ([RFC6347](https://tools.ietf.org/html/rfc6347)).

[Top](#top)

<a name="dtls_generic_flow"></a>
### Generic DTLS 1.2 handshake

The figure below depicts DTLS message flights for full Handshake.

```
   Client                                          Server
   ------                                          ------

   ClientHello             -------->                           Flight 1

                           <-------    HelloVerifyRequest      Flight 2

   ClientHello             -------->                           Flight 3

                                              ServerHello    \
                                             Certificate*     \
                                       ServerKeyExchange*      Flight 4
                                      CertificateRequest*     /
                           <--------      ServerHelloDone    /

   Certificate*                                              \
   ClientKeyExchange                                          \
   CertificateVerify*                                          Flight 5
   [ChangeCipherSpec]                                         /
   Finished                -------->                         /

                                       [ChangeCipherSpec]    \ Flight 6
                           <--------             Finished    /

```
<MessageType>* - optional
  
[Top](#top)

<a name="dtls_optiga_flow"></a>
### On-chip DTLS 1.2 with OPTIGA™ Trust X

Below you may find a sequence diagram for the DTLS Flights 1-3 supported by the OPTIGA™ Trust X

![On-chip DTLS](https://github.com/Infineon/Assets/raw/master/Pictures/optiga_trust_x_stack_onchipdtls.jpg)

[Top](#top)

<a name="setting_up_dtls_client"></a>
## Setting Up DTLS Client

<a name="getting_the_code"></a>
### Getting the code
There are several ways to get the code:
1) clone the repository with the [Git GUI](https://gitforwindows.org/) by issuing the following command
```console
foo@bar:~$ git clone --recursive https://github.com/Infineon/onchipdtls-optiga-trust-x.git
```
2) Alternatively you can download a [zip package](https://github.com/Infineon/onchipdtls-optiga-trust-x/archive/master.zip) and import it into DAVE™.

[Top](#top)

<a name="getting_dave"></a>
### Getting DAVE™
You can download the latest version of DAVE™ IDE from the [official website](https://infineoncommunity.com/dave-download_ID645). You need to get used to the concept of Eclipse IDE.

[Top](#top)
<a name="work_with_project"></a>
### Work with Get Started project in DAVE™

<a name="import_project"></a>
#### Import
Open the follwing dialog window _File->Import...->Infineon->DAVE Project_
Depending on how did you get you have two options:
1. If you have cloned the repository then set "Select Root Directory" and browse till the cloned onchipdtls-optiga-trust-x folder. In this case you should see the _onchipdtls\_application_ project appear. Figure below depicts the final result.
2. If you have downloaded the .zip archive then set "Select Archive File" and browse to the downloaded archive file. You should see the _onchipdtls\_application_ project appear. Figure below depicts the final result.

<p align="center">
  <img width="500"
src="https://github.com/Infineon/Assets/raw/master/Pictures/optiga_trust_x_getstarted_import.jpg">
</p>

At the end you need to press _Finish_

The final project should be similar to what is depicted in the picture below

![Import and Ready to Build][dave_import_1]

[Top](#top)

<a name="build_project"></a>
#### Build
To build the project you need to press the _Project->Build Active Project_ menu item. Below you can find a successful build output in a console

![Build Result][build]

[Top](#top)

<a name="flash_debug_project"></a>
#### Flash and Debug
OPTIGA™ Trust X evaluation kit has build-in debugger, which can be accessed via the Micro USB Port on the **right** side, as depicted below.

<p align="center">
  <img src="https://www.infineon.com/export/sites/default/_images/product/evaluation-boards/OPTIGA-trust-x-eval-kit.jpg_123076721.jpg">
</p>

In order to Debug/Flash the board you need to create a new debug configuration via DAVE™. For this you need to click on a green bug symbol on the DAVE™ instrument panel and press it. Afterwords you need to create a new "GDB SEGGER J-Link Debugging" by double clicking on  it. The result should look similar to the figure below

<p align="center">
  <img width="700" 
  src="https://raw.githubusercontent.com/Infineon/Assets/master/Pictures/optiga_trust_x_getstarted_debug.jpg">
</p>

You don't need to change any parameter in the configuration, just click the Debug button (the board should be connected to your PC)

You might be requested to update the firmware of the SEGGER J-Link Debugger. It is recommended to update it when requested.

The result debug session should be similar to the figure below

![DAVE™ Debug][debugsession]

[Top](#top)

<a name="setting_up_dtls_server"></a>
## Setting up DTLS Server

<a name="establishing_communication"></a>
### Network interface configuration

Depending on your particular setup you might follow different paths

<a name="configuration_windows"></a>
#### Windows

For UDP communication either one of the below must be present
1. Ethernet port (wired)
2. USB Ethernet Adapter driver in case of using USB Ethernet Adapter. Link to download the driver for USB Ethernet Adapter (EDIMAX EU-4208): [Adapter Driver](http://www.edimax.com/edimax/merchandise/merchandise_detail/data/edimax/global/network_adapters_usb_adapters/eu-4208)

Configuration of Ethernet IP settings

* Assign a static IP address to either PC LAN network interface if the LAN cable is directly connected to the PC Ethernet port or to LAN network interface of the Ethernet adapter if the LAN cable is connected to PC using USB Ethernet adapter.
* The IP address 192.168.0.2 which is shown in the figure below is used for indication purpose only. It can be changed according to user’s preference

![PC Configuration](https://github.com/Infineon/Assets/raw/master/Pictures/optiga_trust_x_pc_ether_config.jpg)

_Note: Please note, your firewall settings should should allow incoming connections on port 50000_

[Top](#top)
<a name="configuration_linux"></a>
#### Raspberry Pi
If your are new to Raspberry Pi, please read this introductory material: [Getting started with the Raspberry Pi](https://projects.raspberrypi.org/en/projects/raspberry-pi-getting-started) ([Print version](https://projects.raspberrypi.org/en/projects/raspberry-pi-getting-started/print))

If you already have running Raspberry Pi, please ensure that you have Raspbian Stretch version of the OS, for this:
```console
pi@raspberrypi:~ $ cat /etc/os-release
PRETTY_NAME="Raspbian GNU/Linux 9 (stretch)"
NAME="Raspbian GNU/Linux"
VERSION_ID="9"
VERSION="9 (stretch)"
ID=raspbian
ID_LIKE=debian
HOME_URL="http://www.raspbian.org/"
SUPPORT_URL="http://www.raspbian.org/RaspbianForums"
BUG_REPORT_URL="http://www.raspbian.org/RaspbianBugs"
```
The output should be similar to the one above

To configure the static network interface: 
1.  Type at the command prompt
    ```console
    pi@raspberrypi:~ $ sudo nano /etc/dhcpcd.conf
    ```
2.  Scroll to the bottom of the script, and add the following lines:
    ```
    interface eth0

    static ip_address=192.168.0.2/24
    static routers=192.168.0.1
    static domain_name_servers=192.168.0.1
    ```
3.  Save the file with `ctrl + o` and then exit nano with `ctrl + x`
4.  Your Raspberry Pi will now boot up with the IP address `192.168.0.2` for the cable network connection every time
5.  Reboot with
    ```console
    pi@raspberrypi:~ $ sudo reboot
    ```
6.  Log in and type
    ```console
    pi@raspberrypi:~ $ ip a
    ```
7.  You should see the IP address you set in the `eth0:`

[Top](#top)
<a name="openssl_configuration"></a>
### OpenSSL Configuration

<a name="configuration_openssl_windows"></a>
#### Windows

<a name="configuration_openssl_linux"></a>
#### Raspberry Pi

Before you proceed, please [transfer](http://www.mindsensors.com/blog/how-to/transfer-files-to-raspberry-pi) three of these files ([OPTIGA_Trust_X_InfineonTestServer_EndEntity.pem](https://github.com/Infineon/Assets/raw/master/Tools/OPTIGA_Trust_X_InfineonTestServer_EndEntity.pem), [OPTIGA_Trust_X_InfineonTestServer_EndEntity_Key.pem](https://github.com/Infineon/Assets/raw/master/Tools/OPTIGA_Trust_X_InfineonTestServer_EndEntity_Key.pem), and [OPTIGA_Trust_X_trusted_CAs.pem](https://github.com/Infineon/Assets/raw/master/Tools/OPTIGA_Trust_X_trusted_CAs.pem)) to your Raspberry Pi. You require these files to authenticate the OPTIGA™ Trust X and your Test DTLS Server

To run the DTLS Server on Raspberry Pi type at the command prompt:

```console
pi@raspberrypi:~ $ cd certs
pi@raspberrypi:~/certs $ ls
OPTIGA_Trust_X_InfineonTestServer_EndEntity_Key.pem                                              
OPTIGA_Trust_X_InfineonTestServer_EndEntity.pem                                              
OPTIGA_Trust_X_trusted_CAs.pem                                           
pi@raspberrypi:~/certs $ openssl s_server -dtls1_2 -cipher ECDHE-ECDSA-AES128-CCM8 -accept 50000 \
-cert OPTIGA_Trust_X_InfineonTestServer_EndEntity.pem \
-key OPTIGA_Trust_X_InfineonTestServer_EndEntity_Key.pem \
-CAfile OPTIGA_Trust_X_trusted_CAs.pem \
-Verify 1 -verify_return_error -debug -state
```
* `s_server` Work as a server
* `-dtls1_2` Support only DTLS 1.2 Security protocol
* `-cipher ECDHE-ECDSA-AES128-CCM8` Support only TLS_ECDHE_ECDSA_WITH_AES_128_CCM_8 TLS ciphersuite
* `-accept 50000` Accept incoming connections on port 50000
* `-cert OPTIGA_Trust_X_InfineonTestServer_EndEntity.pem` A Test Server [**Certificate**](https://github.com/Infineon/Assets/raw/master/Tools/OPTIGA_Trust_X_InfineonTestServer_EndEntity.pem)  
* `-key OPTIGA_Trust_X_InfineonTestServer_EndEntity_Key.pem` A [**private key**](https://github.com/Infineon/Assets/raw/master/Tools/OPTIGA_Trust_X_InfineonTestServer_EndEntity_Key.pem) of the Test Server Certificate, which the DTLS Server will use for its authentication
* `-CAfile OPTIGA_Trust_X_trusted_CAs.pem` A [**Collection of CAs**](https://github.com/Infineon/Assets/raw/master/Tools/OPTIGA_Trust_X_trusted_CAs.pem), which the server uses to build a chain of trust
* `-Verify 1` Request Client Authentication (Certificate and its verification)
* `-verify_return_error` Abort the command if Client's authentication failed
* `-debug -state` output debug messages

[Top](#top)

<a name="Testing"></a>
## Testing

The actual output of the OpenSSL might vary, below you can find an example output

<details> 
  <summary> Long Listing  </summary>

```console
pi@raspberrypi:~/certs $ openssl s_server -dtls1_2 -cipher ECDHE-ECDSA-AES128-CCM8 -accept 50000 -cert OPTIGA_Trust_X_InfineonTestServer_EndEntity.pem -key OPTIGA_Trust_X_InfineonTestServer_EndEntity_KeyPair.pem -CAfile OPTIGA_Trust_X_trusted_CAs.pem -Verify 1 -verify_return_error -debug -state
verify depth is 1, must return a certificate
Using default temp DH parameters
ACCEPT
SSL_accept:before SSL initialization
read from 0x10692e8 [0x10734eb] (16717 bytes => 91 (0x5B))
0000 - 16 fe fd 00 00 00 00 00-00 00 00 00 4e 01 00 00   ............N...
0010 - 42 00 00 00 00 00 00 00-42 fe fd 58 17 8d a8 50   B.......B..X...P
0020 - ac 1b bf 36 c2 d3 35 90-5e 79 d1 98 52 c0 4f 1a   ...6..5.^y..R.O.
0030 - f0 2a 14 45 72 27 f5 05-56 dc 30 00 00 00 02 c0   .*.Er'..V.0.....
0040 - ae 01 00 00 16 00 0a 00-04 00 02 00 17 00 0d 00   ................
0050 - 04 00 02 04 03 00 0b 00-02 01                     ..........
005b - <SPACES/NULS>
SSL_accept:before SSL initialization
SSL_accept:SSLv3/TLS read client hello
write to 0x10692e8 [0x107c710] (48 bytes => 48 (0x30))
0000 - 16 fe ff 00 00 00 00 00-00 00 00 00 23 03 00 00   ............#...
0010 - 17 00 00 00 00 00 00 00-17 fe ff 14 79 69 c1 3f   ............yi.?
0020 - f3 cc 21 68 cb db d1 48-84 ed b2 71 bd bc 71 13   ..!h...H...q..q.
SSL_accept:DTLS1 write hello verify request
read from 0x10692e8 [0x10734eb] (16717 bytes => 111 (0x6F))
0000 - 16 fe fd 00 00 00 00 00-00 00 01 00 62 01 00 00   ............b...
0010 - 56 00 01 00 00 00 00 00-56 fe fd 58 17 8d a8 50   V.......V..X...P
0020 - ac 1b bf 36 c2 d3 35 90-5e 79 d1 98 52 c0 4f 1a   ...6..5.^y..R.O.
0030 - f0 2a 14 45 72 27 f5 05-56 dc 30 00 14 79 69 c1   .*.Er'..V.0..yi.
0040 - 3f f3 cc 21 68 cb db d1-48 84 ed b2 71 bd bc 71   ?..!h...H...q..q
0050 - 13 00 02 c0 ae 01 00 00-16 00 0a 00 04 00 02 00   ................
0060 - 17 00 0d 00 04 00 02 04-03 00 0b 00 02 01         ..............
006f - <SPACES/NULS>
SSL_accept:DTLS1 write hello verify request
SSL_accept:SSLv3/TLS read client hello
SSL_accept:SSLv3/TLS write server hello
write to 0x10692e8 [0x107c710] (228 bytes => 228 (0xE4))
0000 - 16 fe fd 00 00 00 00 00-00 00 01 00 5c 02 00 00   ............\...
0010 - 50 00 01 00 00 00 00 00-50 fe fd aa 0e dc 07 3f   P.......P......?
0020 - 85 64 0f 47 5a b4 ac 55-73 5f af e0 70 86 c7 48   .d.GZ..Us_..p..H
0030 - be ca 79 49 76 b0 b5 3d-cf 0e 78 20 34 99 0b df   ..yIv..=..x 4...
0040 - f7 02 f7 57 00 38 3d 82-5b d7 d0 b0 f1 b7 07 2d   ...W.8=.[......-
0050 - 3b 7a ed e3 82 1c 49 56-0d 8b 84 94 c0 ae 00 00   ;z....IV........
0060 - 08 00 0b 00 04 03 00 01-02 16 fe fd 00 00 00 00   ................
0070 - 00 00 00 02 00 6e 0b 00-04 65 00 02 00 00 00 00   .....n...e......
0080 - 00 62 00 04 62 00 02 3e-30 82 02 3a 30 82 01 e0   .b..b..>0..:0...
0090 - a0 03 02 01 02 02 04 17-5f ee 8f 30 0a 06 08 2a   ........_..0...*
00a0 - 86 48 ce 3d 04 03 02 30-2f 31 2d 30 2b 06 03 55   .H.=...0/1-0+..U
00b0 - 04 03 0c 24 49 6e 66 69-6e 65 6f 6e 20 54 65 73   ...$Infineon Tes
00c0 - 74 20 53 65 72 76 65 72-20 49 6e 74 65 72 6d 65   t Server Interme
00d0 - 64 69 61 74 65 20 43 41-30 1e 17 0d 31 36 31 30   diate CA0...1610
00e0 - 31 34 30 38                                       1408
write to 0x10692e8 [0x107c710] (228 bytes => 228 (0xE4))
0000 - 16 fe fd 00 00 00 00 00-00 00 03 00 d7 0b 00 04   ................
0010 - 65 00 02 00 00 62 00 00-cb 31 33 31 37 5a 17 0d   e....b...1317Z..
0020 - 32 34 31 30 31 32 30 38-31 33 31 37 5a 30 36 31   241012081317Z061
0030 - 34 30 32 06 03 55 04 03-0c 2b 49 6e 66 69 6e 65   402..U...+Infine
0040 - 6f 6e 20 54 65 73 74 20-53 65 72 76 65 72 20 45   on Test Server E
0050 - 6e 64 20 45 6e 74 69 74-79 20 43 65 72 74 69 66   nd Entity Certif
0060 - 69 63 61 74 65 30 59 30-13 06 07 2a 86 48 ce 3d   icate0Y0...*.H.=
0070 - 02 01 06 08 2a 86 48 ce-3d 03 01 07 03 42 00 04   ....*.H.=....B..
0080 - ba 0d fe 24 cc ac f8 cd-35 25 f3 67 83 18 7b 5a   ...$....5%.g..{Z
0090 - c2 1a c6 36 49 01 68 38-4e a1 7c 3c 0c cf c8 a8   ...6I.h8N.|<....
00a0 - d1 92 96 b8 55 bb 74 26-cb c0 66 a8 5c c4 63 13   ....U.t&..f.\.c.
00b0 - 0a eb b2 d3 f1 44 dd 41-af 55 16 08 2a 59 ca e4   .....D.A.U..*Y..
00c0 - a3 81 e2 30 81 df 30 09-06 03 55 1d 13 04 02 30   ...0..0...U....0
00d0 - 00 30 1d 06 03 55 1d 0e-04 16 04 14 ff a3 62 68   .0...U........bh
00e0 - a0 6f 99 81                                       .o..
write to 0x10692e8 [0x107c710] (228 bytes => 228 (0xE4))
0000 - 16 fe fd 00 00 00 00 00-00 00 04 00 d7 0b 00 04   ................
0010 - 65 00 02 00 01 2d 00 00-cb 7b de 43 ec 66 15 33   e....-...{.C.f.3
0020 - 16 48 cb 23 30 30 81 a2-06 03 55 1d 23 04 81 9a   .H.#00....U.#...
0030 - 30 81 97 80 14 d4 3f aa-dd 49 bf a4 2b cf 7c d5   0.....?..I..+.|.
0040 - 21 d3 9e 91 37 8f bb e3-09 a1 78 a4 76 30 74 31   !...7.....x.v0t1
0050 - 0b 30 09 06 03 55 04 06-13 02 44 45 31 21 30 1f   .0...U....DE1!0.
0060 - 06 03 55 04 0a 0c 18 49-6e 66 69 6e 65 6f 6e 20   ..U....Infineon
0070 - 54 65 63 68 6e 6f 6c 6f-67 69 65 73 20 41 47 31   Technologies AG1
0080 - 1b 30 19 06 03 55 04 0b-0c 12 4f 50 54 49 47 41   .0...U....OPTIGA
0090 - 28 54 4d 29 20 54 72 75-73 74 20 58 31 25 30 23   (TM) Trust X1%0#
00a0 - 06 03 55 04 03 0c 1c 49-6e 66 69 6e 65 6f 6e 20   ..U....Infineon
00b0 - 54 65 73 74 20 53 65 72-76 65 72 20 52 6f 6f 74   Test Server Root
00c0 - 20 43 41 82 05 00 d6 d3-16 52 30 0e 06 03 55 1d    CA......R0...U.
00d0 - 0f 01 01 ff 04 04 03 02-07 80 30 0a 06 08 2a 86   ..........0...*.
00e0 - 48 ce 3d 04                                       H.=.
write to 0x10692e8 [0x107c710] (228 bytes => 228 (0xE4))
0000 - 16 fe fd 00 00 00 00 00-00 00 05 00 d7 0b 00 04   ................
0010 - 65 00 02 00 01 f8 00 00-cb 03 02 03 48 00 30 45   e...........H.0E
0020 - 02 20 0b 9a 86 02 21 44-cd 7d e5 19 cb 40 85 4e   . ....!D.}...@.N
0030 - 90 91 4c 22 d9 ce 0a 94-d8 95 a8 24 55 43 0e bb   ..L".......$UC..
0040 - 24 9c 02 21 00 f5 91 1a-3d b1 64 06 4e 22 0c f3   $..!....=.d.N"..
0050 - 32 84 c9 92 3f 6f 58 fd-fd ee e9 58 0b fe fc 54   2...?oX....X...T
0060 - 58 8f 2e 0b bc 00 02 1e-30 82 02 1a 30 82 01 9f   X.......0...0...
0070 - a0 03 02 01 02 02 05 00-d6 d3 16 52 30 0a 06 08   ...........R0...
0080 - 2a 86 48 ce 3d 04 03 02-30 74 31 0b 30 09 06 03   *.H.=...0t1.0...
0090 - 55 04 06 13 02 44 45 31-21 30 1f 06 03 55 04 0a   U....DE1!0...U..
00a0 - 0c 18 49 6e 66 69 6e 65-6f 6e 20 54 65 63 68 6e   ..Infineon Techn
00b0 - 6f 6c 6f 67 69 65 73 20-41 47 31 1b 30 19 06 03   ologies AG1.0...
00c0 - 55 04 0b 0c 12 4f 50 54-49 47 41 28 54 4d 29 20   U....OPTIGA(TM)
00d0 - 54 72 75 73 74 20 58 31-25 30 23 06 03 55 04 03   Trust X1%0#..U..
00e0 - 0c 1c 49 6e                                       ..In
write to 0x10692e8 [0x107c710] (228 bytes => 228 (0xE4))
0000 - 16 fe fd 00 00 00 00 00-00 00 06 00 d7 0b 00 04   ................
0010 - 65 00 02 00 02 c3 00 00-cb 66 69 6e 65 6f 6e 20   e........fineon
0020 - 54 65 73 74 20 53 65 72-76 65 72 20 52 6f 6f 74   Test Server Root
0030 - 20 43 41 30 1e 17 0d 31-36 31 30 31 34 30 38 31    CA0...161014081
0040 - 30 32 30 5a 17 0d 33 31-31 30 31 31 30 38 31 30   020Z..3110110810
0050 - 32 30 5a 30 2f 31 2d 30-2b 06 03 55 04 03 0c 24   20Z0/1-0+..U...$
0060 - 49 6e 66 69 6e 65 6f 6e-20 54 65 73 74 20 53 65   Infineon Test Se
0070 - 72 76 65 72 20 49 6e 74-65 72 6d 65 64 69 61 74   rver Intermediat
0080 - 65 20 43 41 30 59 30 13-06 07 2a 86 48 ce 3d 02   e CA0Y0...*.H.=.
0090 - 01 06 08 2a 86 48 ce 3d-03 01 07 03 42 00 04 ee   ...*.H.=....B...
00a0 - f4 63 2e 96 1c 43 fa ab-f8 61 61 9e be 86 0e f8   .c...C...aa.....
00b0 - 12 08 47 30 5b 81 83 bf-6d 2d 71 92 f4 c9 b6 eb   ..G0[...m-q.....
00c0 - f9 95 18 e1 01 37 d6 60-ce c5 40 cb c8 68 93 81   .....7.`..@..h..
00d0 - 5a b8 b5 27 21 47 dd db-13 56 a9 2a 44 82 48 a3   Z..'!G...V.*D.H.
00e0 - 63 30 61 30                                       c0a0
write to 0x10692e8 [0x107c710] (228 bytes => 228 (0xE4))
0000 - 16 fe fd 00 00 00 00 00-00 00 07 00 d7 0b 00 04   ................
0010 - 65 00 02 00 03 8e 00 00-cb 1d 06 03 55 1d 0e 04   e...........U...
0020 - 16 04 14 d4 3f aa dd 49-bf a4 2b cf 7c d5 21 d3   ....?..I..+.|.!.
0030 - 9e 91 37 8f bb e3 09 30-1f 06 03 55 1d 23 04 18   ..7....0...U.#..
0040 - 30 16 80 14 91 4a 4b 07-58 b2 c6 4b 37 fd 91 62   0....JK.X..K7..b
0050 - d8 8a 17 28 aa 94 18 62-30 0f 06 03 55 1d 13 01   ...(...b0...U...
0060 - 01 ff 04 05 30 03 01 01-ff 30 0e 06 03 55 1d 0f   ....0....0...U..
0070 - 01 01 ff 04 04 03 02 02-04 30 0a 06 08 2a 86 48   .........0...*.H
0080 - ce 3d 04 03 02 03 69 00-30 66 02 31 00 ee 82 01   .=....i.0f.1....
0090 - 8f 95 12 d3 a2 8b b5 eb-7a bc c7 12 23 dd 86 56   ........z...#..V
00a0 - da 22 23 ad 6e 4b 70 8d-44 a9 21 4e 3f 45 24 f6   ."#.nKp.D.!N?E$.
00b0 - 36 3c 75 d0 2d 44 29 64-c6 54 70 2c 57 02 31 00   6<u.-D)d.Tp,W.1.
00c0 - fc 57 40 db 83 33 19 42-3f 63 39 10 f1 22 6c d7   .W@..3.B?c9.."l.
00d0 - 6e a2 79 fd 09 f9 9d 6c-46 4f 78 9e 82 08 1f 0b   n.y....lFOx.....
00e0 - 10 ce 38 73                                       ..8s
SSL_accept:SSLv3/TLS write certificate
SSL_accept:SSLv3/TLS write key exchange
write to 0x10692e8 [0x107c710] (207 bytes => 207 (0xCF))
0000 - 16 fe fd 00 00 00 00 00-00 00 08 00 18 0b 00 04   ................
0010 - 65 00 02 00 04 59 00 00-0c 52 20 71 82 50 91 78   e....Y...R q.P.x
0020 - e0 21 ed 5d 70 16 fe fd-00 00 00 00 00 00 00 09   .!.]p...........
0030 - 00 9d 0c 00 00 91 00 03-00 00 00 00 00 91 03 00   ................
0040 - 17 41 04 31 1f b5 35 ad-d0 3d 3c 62 0d 01 7b 1b   .A.1..5..=<b..{.
0050 - 4a d7 6b 9c 42 e9 44 7b-2f dc fc f1 f0 55 cd a3   J.k.B.D{/....U..
0060 - 45 37 c9 50 89 cf dc b0-af 0a bc 16 9a 9c dc ac   E7.P............
0070 - 65 0f 3c bd 84 27 d5 c6-6d 05 45 7f f2 8b 7f 2f   e.<..'..m.E..../
0080 - fe 9b ea 04 03 00 48 30-46 02 21 00 ea 8f f3 0e   ......H0F.!.....
0090 - 7d 05 ac 36 ea d0 26 3c-35 09 2b 7a 71 34 40 b6   }..6..&<5.+zq4@.
00a0 - 90 04 54 54 32 1a d4 38-6a 2f 6c 74 02 21 00 f8   ..TT2..8j/lt.!..
00b0 - b5 d3 86 69 81 24 73 a9-47 67 37 22 7b 62 b2 7b   ...i.$s.Gg7"{b.{
00c0 - 3c 4a b0 ba 77 4d 5b 08-7c 4a f3 b7 f1 4d 63      <J..wM[.|J...Mc
write to 0x10692e8 [0x107c710] (228 bytes => 228 (0xE4))
0000 - 16 fe fd 00 00 00 00 00-00 00 0a 00 d7 0d 00 01   ................
0010 - 4a 00 04 00 00 00 00 00-cb 03 01 02 40 00 1e 06   J...........@...
0020 - 01 06 02 06 03 05 01 05-02 05 03 04 01 04 02 04   ................
0030 - 03 03 01 03 02 03 03 02-01 02 02 02 03 01 24 00   ..............$.
0040 - 74 30 72 31 0b 30 09 06-03 55 04 06 13 02 44 45   t0r1.0...U....DE
0050 - 31 21 30 1f 06 03 55 04-0a 0c 18 49 6e 66 69 6e   1!0...U....Infin
0060 - 65 6f 6e 20 54 65 63 68-6e 6f 6c 6f 67 69 65 73   eon Technologies
0070 - 20 41 47 31 13 30 11 06-03 55 04 0b 0c 0a 4f 50    AG1.0...U....OP
0080 - 54 49 47 41 28 54 4d 29-31 2b 30 29 06 03 55 04   TIGA(TM)1+0)..U.
0090 - 03 0c 22 49 6e 66 69 6e-65 6f 6e 20 4f 50 54 49   .."Infineon OPTI
00a0 - 47 41 28 54 4d 29 20 54-72 75 73 74 20 58 20 43   GA(TM) Trust X C
00b0 - 41 20 31 30 31 00 31 30-2f 31 2d 30 2b 06 03 55   A 101.10/1-0+..U
00c0 - 04 03 0c 24 49 6e 66 69-6e 65 6f 6e 20 54 65 73   ...$Infineon Tes
00d0 - 74 20 53 65 72 76 65 72-20 49 6e 74 65 72 6d 65   t Server Interme
00e0 - 64 69 61 74                                       diat
SSL_accept:SSLv3/TLS write certificate request
write to 0x10692e8 [0x107c710] (177 bytes => 177 (0xB1))
0000 - 16 fe fd 00 00 00 00 00-00 00 0b 00 8b 0d 00 01   ................
0010 - 4a 00 04 00 00 cb 00 00-7f 65 20 43 41 00 79 30   J........e CA.y0
0020 - 77 31 0b 30 09 06 03 55-04 06 13 02 44 45 31 21   w1.0...U....DE1!
0030 - 30 1f 06 03 55 04 0a 0c-18 49 6e 66 69 6e 65 6f   0...U....Infineo
0040 - 6e 20 54 65 63 68 6e 6f-6c 6f 67 69 65 73 20 41   n Technologies A
0050 - 47 31 1b 30 19 06 03 55-04 0b 0c 12 4f 50 54 49   G1.0...U....OPTI
0060 - 47 41 28 54 4d 29 20 44-65 76 69 63 65 73 31 28   GA(TM) Devices1(
0070 - 30 26 06 03 55 04 03 0c-1f 49 6e 66 69 6e 65 6f   0&..U....Infineo
0080 - 6e 20 4f 50 54 49 47 41-28 54 4d 29 20 45 43 43   n OPTIGA(TM) ECC
0090 - 20 52 6f 6f 74 20 43 41-16 fe fd 00 00 00 00 00    Root CA........
00a0 - 00 00 0c 00 0c 0e 00 00-00 00 05                  ...........
00b1 - <SPACES/NULS>
SSL_accept:SSLv3/TLS write server done
read from 0x10692e8 [0x10734eb] (16717 bytes => 480 (0x1E0))
0000 - 16 fe fd 00 00 00 00 00-00 00 02 01 d3 0b 00 01   ................
0010 - c7 00 02 00 00 00 00 01-c7 00 01 c4 00 01 c1 30   ...............0
0020 - 82 01 bd 30 82 01 62 a0-03 02 01 02 02 04 36 dd   ...0..b.......6.
0030 - 44 9f 30 0a 06 08 2a 86-48 ce 3d 04 03 02 30 72   D.0...*.H.=...0r
0040 - 31 0b 30 09 06 03 55 04-06 13 02 44 45 31 21 30   1.0...U....DE1!0
0050 - 1f 06 03 55 04 0a 0c 18-49 6e 66 69 6e 65 6f 6e   ...U....Infineon
0060 - 20 54 65 63 68 6e 6f 6c-6f 67 69 65 73 20 41 47    Technologies AG
0070 - 31 13 30 11 06 03 55 04-0b 0c 0a 4f 50 54 49 47   1.0...U....OPTIG
0080 - 41 28 54 4d 29 31 2b 30-29 06 03 55 04 03 0c 22   A(TM)1+0)..U..."
0090 - 49 6e 66 69 6e 65 6f 6e-20 4f 50 54 49 47 41 28   Infineon OPTIGA(
00a0 - 54 4d 29 20 54 72 75 73-74 20 58 20 43 41 20 31   TM) Trust X CA 1
00b0 - 30 31 30 1e 17 0d 31 37-30 38 33 31 31 32 30 39   010...1708311209
00c0 - 30 39 5a 17 0d 33 37 30-38 33 31 31 32 30 39 30   09Z..37083112090
00d0 - 39 5a 30 00 30 59 30 13-06 07 2a 86 48 ce 3d 02   9Z0.0Y0...*.H.=.
00e0 - 01 06 08 2a 86 48 ce 3d-03 01 07 03 42 00 04 75   ...*.H.=....B..u
00f0 - f0 12 8a f3 53 71 1a e7-81 35 79 25 7c 43 27 58   ....Sq...5y%|C'X
0100 - 9a c4 17 9a 81 c7 1a f0-72 1b b0 c6 87 12 19 78   ........r......x
0110 - 30 a3 32 03 13 c7 d2 17-02 46 b5 cb 46 e9 ac c4   0.2......F..F...
0120 - 6b 52 76 38 78 c8 02 96-c8 94 eb 1d 4d 3a 02 a3   kRv8x.......M:..
0130 - 58 30 56 30 0e 06 03 55-1d 0f 01 01 ff 04 04 03   X0V0...U........
0140 - 02 00 80 30 0c 06 03 55-1d 13 01 01 ff 04 02 30   ...0...U.......0
0150 - 00 30 15 06 03 55 1d 20-04 0e 30 0c 30 0a 06 08   .0...U. ..0.0...
0160 - 2a 82 14 00 44 01 14 01-30 1f 06 03 55 1d 23 04   *...D...0...U.#.
0170 - 18 30 16 80 14 ca 05 33-d7 4f c4 7f 09 49 fb db   .0.....3.O...I..
0180 - 12 25 df d7 97 9d 41 1e-15 30 0a 06 08 2a 86 48   .%....A..0...*.H
0190 - ce 3d 04 03 02 03 49 00-30 46 02 21 00 9c 22 71   .=....I.0F.!.."q
01a0 - 56 a8 0b 34 1d 0c f8 1a-fd c8 d6 6c c7 c4 eb b7   V..4.......l....
01b0 - e9 3e 04 60 35 32 c1 de-6c a9 ab 27 9c 02 21 00   .>.`52..l..'..!.
01c0 - df 90 36 e7 c5 58 ef ad-a5 41 81 c6 3c 5e c3 39   ..6..X...A..<^.9
01d0 - c9 7b 51 95 c0 5c 9e 70-0c 67 d2 57 da b2 9c d1   .{Q..\.p.g.W....
SSL_accept:SSLv3/TLS write server done
depth=2 C = DE, O = Infineon Technologies AG, OU = OPTIGA(TM) Devices, CN = Infineon OPTIGA(TM) ECC Root CA
verify return:1
depth=1 C = DE, O = Infineon Technologies AG, OU = OPTIGA(TM), CN = Infineon OPTIGA(TM) Trust X CA 101
verify return:1
depth=0
verify return:1
read from 0x10692e8 [0x10734eb] (16717 bytes => 91 (0x5B))
0000 - 16 fe fd 00 00 00 00 00-00 00 03 00 4e 10 00 00   ............N...
0010 - 42 00 03 00 00 00 00 00-42 41 04 87 9b 48 c8 88   B.......BA...H..
0020 - 52 27 c1 e2 c4 62 13 2a-46 5b e8 cc 28 79 1f c7   R'...b.*F[..(y..
0030 - f6 d6 17 75 36 bf 5f ca-9b 22 06 52 15 ad 9e 83   ...u6._..".R....
0040 - 17 f9 7c ab c3 ee 3c 89-28 7c d9 46 15 2e 07 59   ..|...<.(|.F...Y
0050 - fc a9 eb 3f 0c 66 bc c4-71 a6 b9                  ...?.f..q..
SSL_accept:SSLv3/TLS read client certificate
read from 0x10692e8 [0x10734eb] (16717 bytes => 100 (0x64))
0000 - 16 fe fd 00 00 00 00 00-00 00 04 00 57 0f 00 00   ............W...
0010 - 4b 00 04 00 00 00 00 00-4b 04 03 00 47 30 45 02   K.......K...G0E.
0020 - 21 00 9d ea af 39 02 7c-d7 1d 1c 31 0c df cb ec   !....9.|...1....
0030 - 25 e8 9a 43 74 6c 96 c2-66 ce b8 8d 8b 09 82 f6   %..Ctl..f.......
0040 - ff 67 02 20 15 49 95 07-ce 93 4d 9c 6c 50 32 fe   .g. .I....M.lP2.
0050 - 6b c4 46 92 14 21 00 fe-d4 6e 10 d3 07 1c 2a 7f   k.F..!...n....*.
0060 - 82 52 cd 83                                       .R..
SSL_accept:SSLv3/TLS read client key exchange
read from 0x10692e8 [0x10734eb] (16717 bytes => 14 (0xE))
0000 - 14 fe fd 00 00 00 00 00-00 00 05 00 01 01         ..............
SSL_accept:SSLv3/TLS read certificate verify
read from 0x10692e8 [0x10734eb] (16717 bytes => 53 (0x35))
0000 - 16 fe fd 00 01 00 00 00-00 00 00 00 28 00 01 00   ............(...
0010 - 00 00 00 00 00 7e 28 a8-cd 00 eb bd c6 1d 59 e4   .....~(.......Y.
0020 - a2 fe 6f 78 2d fa 10 20-1e 2d 4c 0b 2e 68 8d 5e   ..ox-.. .-L..h.^
0030 - a8 17 3f 0a e6                                    ..?..
SSL_accept:SSLv3/TLS read change cipher spec
SSL_accept:SSLv3/TLS read finished
SSL_accept:SSLv3/TLS write change cipher spec
write to 0x10692e8 [0x107c710] (67 bytes => 67 (0x43))
0000 - 14 fe fd 00 00 00 00 00-00 00 0d 00 01 01 16 fe   ................
0010 - fd 00 01 00 00 00 00 00-00 00 28 00 01 00 00 00   ..........(.....
0020 - 00 00 00 75 93 b6 ad eb-c8 1a 6d 4f 93 c3 ce c9   ...u......mO....
0030 - 54 f7 49 49 27 bd fe a6-2c d8 df 27 3c f7 82 b9   T.II'...,..'<...
0040 - 05 2d 64                                          .-d
SSL_accept:SSLv3/TLS write finished
-----BEGIN SSL SESSION PARAMETERS-----
MIICOwIBAQIDAP79BALArgQgNJkL3/cC91cAOD2CW9fQsPG3By07eu3jghxJVg2L
hJQEMIl0eCIjhWyGWefODfQkrwHf+P7OabnYmseoNoBcuj+x5h5Ni/gH7smeJu9u
swDENqEGAgRbkjybogQCAhwgo4IBwTCCAb0wggFioAMCAQICBDbdRJ8wCgYIKoZI
zj0EAwIwcjELMAkGA1UEBhMCREUxITAfBgNVBAoMGEluZmluZW9uIFRlY2hub2xv
Z2llcyBBRzETMBEGA1UECwwKT1BUSUdBKFRNKTErMCkGA1UEAwwiSW5maW5lb24g
T1BUSUdBKFRNKSBUcnVzdCBYIENBIDEwMTAeFw0xNzA4MzExMjA5MDlaFw0zNzA4
MzExMjA5MDlaMAAwWTATBgcqhkjOPQIBBggqhkjOPQMBBwNCAAR18BKK81NxGueB
NXklfEMnWJrEF5qBxxrwchuwxocSGXgwozIDE8fSFwJGtctG6azEa1J2OHjIApbI
lOsdTToCo1gwVjAOBgNVHQ8BAf8EBAMCAIAwDAYDVR0TAQH/BAIwADAVBgNVHSAE
DjAMMAoGCCqCFABEARQBMB8GA1UdIwQYMBaAFMoFM9dPxH8JSfvbEiXf15edQR4V
MAoGCCqGSM49BAMCA0kAMEYCIQCcInFWqAs0HQz4Gv3I1mzHxOu36T4EYDUywd5s
qasnnAIhAN+QNufFWO+tpUGBxjxewznJe1GVwFyecAxn0lfaspzRpAYEBAEAAAA=
-----END SSL SESSION PARAMETERS-----
Client certificate
-----BEGIN CERTIFICATE-----
MIIBvTCCAWKgAwIBAgIENt1EnzAKBggqhkjOPQQDAjByMQswCQYDVQQGEwJERTEh
MB8GA1UECgwYSW5maW5lb24gVGVjaG5vbG9naWVzIEFHMRMwEQYDVQQLDApPUFRJ
R0EoVE0pMSswKQYDVQQDDCJJbmZpbmVvbiBPUFRJR0EoVE0pIFRydXN0IFggQ0Eg
MTAxMB4XDTE3MDgzMTEyMDkwOVoXDTM3MDgzMTEyMDkwOVowADBZMBMGByqGSM49
AgEGCCqGSM49AwEHA0IABHXwEorzU3Ea54E1eSV8QydYmsQXmoHHGvByG7DGhxIZ
eDCjMgMTx9IXAka1y0bprMRrUnY4eMgClsiU6x1NOgKjWDBWMA4GA1UdDwEB/wQE
AwIAgDAMBgNVHRMBAf8EAjAAMBUGA1UdIAQOMAwwCgYIKoIUAEQBFAEwHwYDVR0j
BBgwFoAUygUz10/EfwlJ+9sSJd/Xl51BHhUwCgYIKoZIzj0EAwIDSQAwRgIhAJwi
cVaoCzQdDPga/cjWbMfE67fpPgRgNTLB3mypqyecAiEA35A258VY762lQYHGPF7D
Ocl7UZXAXJ5wDGfSV9qynNE=
-----END CERTIFICATE-----
subject=
issuer=/C=DE/O=Infineon Technologies AG/OU=OPTIGA(TM)/CN=Infineon OPTIGA(TM) Trust X CA 101
Shared ciphers:ECDHE-ECDSA-AES128-CCM8
Signature Algorithms: ECDSA+SHA256
Shared Signature Algorithms: ECDSA+SHA256
Peer signing digest: SHA256
Supported Elliptic Curve Point Formats: uncompressed
Supported Elliptic Curves: P-256
Shared Elliptic curves: P-256
CIPHER is ECDHE-ECDSA-AES128-CCM8
Secure Renegotiation IS NOT supported
read from 0x10692e8 [0x10734eb] (16717 bytes => 104 (0x68))
0000 - 17 fe fd 00 01 00 00 00-00 00 01 00 5b 00 01 00   ............[...
0010 - 00 00 00 00 01 5d 80 4a-42 76 c0 c9 40 22 71 7f   .....].JBv..@"q.
0020 - 49 1d 0c 1b 8c 14 4c ad-05 c3 c5 18 69 9e 9c b6   I.....L.....i...
0030 - 2d ad 8f ff 71 4d f1 35-d7 64 6f 8a 68 8d 3d 85   -...qM.5.do.h.=.
0040 - 64 4c 16 b5 e5 12 a7 46-13 f7 ea 52 cb 54 b0 75   dL.....F...R.T.u
0050 - da 2a f2 e0 ae 43 b7 6f-b9 a5 5d da 15 04 e5 65   .*...C.o..]....e
0060 - f6 fc fc 3a c6 fe 84 f3-                          ...:....
******Mutual Authentication Succesful.This data is from DTLS Client.******
```
</details>

[dave_import]: https://github.com/Infineon/Assets/raw/master/Pictures/optiga_trust_x_getstarted_import.jpg
[dave_import_1]: https://raw.githubusercontent.com/Infineon/Assets/master/Pictures/optiga_trust_x_getstarted_import_1.jpg
[build]: https://raw.githubusercontent.com/Infineon/Assets/master/Pictures/optiga_trust_x_getstarted_build.jpg
[debugsession]: https://raw.githubusercontent.com/Infineon/Assets/master/Pictures/optiga_trust_x_getstarted_debugsession.jpg
[optiga_repo]: https://github.com/Infineon/optiga-trust-x