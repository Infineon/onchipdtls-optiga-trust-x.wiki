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
      * [Establishing communication between server and client](#establishing_communication)
          * [Configuration for Windows](#configuration_windows)
          * [Configuration for Raspberry Pi/Linux](#configuration_linux)
      * [OpenSSL Configuration](#openssl_configuration)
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
1. If you have cloned the repository then set "Select Root Directory" and browse till the cloned getstarted-optiga-trust-x folder. In this case you should see the _xmc\_application_ project appear. Figure below depicts the final result.
2. If you have downloaded the .zip archive then set "Select Archive File" and browse to the downloaded archive file. You should see the _xmc\_application_ project appear. Figure below depicts the final result.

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
### Establishing communication between the Server and the Client

Depending on your particular setup you might follow different paths

<a name="configuration_windows"></a>
#### Configuration for Windows

[Top](#top)
<a name="configuration_linux"></a>
#### Configuration for Raspberry Pi/Linux

[Top](#top)
<a name="openssl_configuration"></a>
### OpenSSL Configuration

As a counterpart for the on-chip DTLS Client we use OpenSSL configured as DTLS Server. 
The command should be following

```console
foo@bar:~$ openssl s_server -dtls1_2 -cipher ECDHE-ECDSA-AES128-CCM8 -accept 50000 \
-cert OPTIGA_Trust_X_InfineonTestServer_EndEntity.pem \
-key OPTIGA_Trust_X_InfineonTestServer_EndEntity_KeyPair.pem \
-CAfile OPTIGA_Trust_X_trusted_CAs.pem \
-Verify 1 -verify_return_error -debug -state
```
* `s_server` Work as a server
* `-dtls1_2` Support only DTLS 1.2 Security protocol
* `-cipher ECDHE-ECDSA-AES128-CCM8` Support only TLS_ECDHE_ECDSA_WITH_AES_128_CCM_8 TLS ciphersuite
* `-accept 50000` Accept incoming connections on port 50000
* `-cert OPTIGA_Trust_X_InfineonTestServer_EndEntity.pem` A Test Server [**Certificate**](https://github.com/Infineon/Assets/raw/master/Tools/OPTIGA_Trust_X_InfineonTestServer_EndEntity.pem)  
* `-key OPTIGA_Trust_X_InfineonTestServer_EndEntity_Key.pem` A [**private key**](https://github.com/Infineon/Assets/raw/master/Tools/OPTIGA_Trust_X_InfineonTestServer_EndEntity_KeyPair.pem) of the Test Server Certificate, which the DTLS Server will use for its authentication
* `-CAfile OPTIGA_Trust_X_trusted_CAs.pem` A [**Collection of CAs**](https://github.com/Infineon/Assets/raw/master/Tools/OPTIGA_Trust_X_trusted_CAs.pem), which the server uses to build a chain of trust
* `-Verify 1` Request Client Authentication (Certificate and its verification)
* `-verify_return_error` Abort the command if Client's authentication failed
* `-debug -state` output debug messages

[Top](#top)

<a name="Testing"></a>
## Testing

[dave_import]: https://github.com/Infineon/Assets/raw/master/Pictures/optiga_trust_x_getstarted_import.jpg
[dave_import_1]: https://raw.githubusercontent.com/Infineon/Assets/master/Pictures/optiga_trust_x_getstarted_import_1.jpg
[build]: https://raw.githubusercontent.com/Infineon/Assets/master/Pictures/optiga_trust_x_getstarted_build.jpg
[debugsession]: https://raw.githubusercontent.com/Infineon/Assets/master/Pictures/optiga_trust_x_getstarted_debugsession.jpg
[optiga_repo]: https://github.com/Infineon/optiga-trust-x