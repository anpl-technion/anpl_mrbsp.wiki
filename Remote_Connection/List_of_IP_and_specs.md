# **Temporary IP list due Israel shut-down**  #

| IP and port for ssh access                         | hostname   | GPU                  |        CPU         | RAM  |       OS       | Add.Descrip. |    Main User    |
| -------------------------- | ---------- | -------------------- |:------------------:|:----:|:--------------:|:------------:|:---------------|
| 188.120.138.112 port 11462 | aevadim-20 | 2xRTX 2080ti (11 GB) | i9-9820X @ 3.30GHz (20 cores) | 64GB | Ubuntu 18.04.2 |               | Yuri, Andrej Z. |
| 185.108.81.28                                   | aevadim-12 | Titan Xp (12 GB)      |   Xeon(R) E5-1620 v4 @ 3.50GHz   |  64GB  |   Ubuntu-20.04    |              |          Andrey Z.           |

.
..
...

# **Original **

## Remotely Accessing Lab PCs 

Computers in the lab can be accessed from outside of the Technion either through remote desktop software such as Team Viewer, or by their IP / through ssh after connecting to the technion VPN ([see instructions below](#markdown-header-accessing-the-technion-vpn)). Accessing a computer via remote desktop / TeamViewer requires it to be connected to a display (or alternatively, a display-emulating dummy plug, available e.g. for HDMI sockets), but does not require connecting to Technion VPN. Working through SSH does not require a display to be connected, but requires to connect to Technion VPN when connecting from outside. 

### Tip: vscode remote-ssh plugin
vscode is a [foss](https://duckduckgo.com/?q=FOSS+wikipedia) code editor from Microsoft with plugins for a variety of languages. In particular, its remote-ssh plugin (from Microsoft) allows editing and executing/debugging code remotely seamlessly (exactly as if it were local) and virtually with no overhead (in contrast to GUI remote desktop which is slow). It works through ssh, so can be used when/wherever there is ssh access. First-time connection automatically installs a vscode remote server for the remote user (does not require admin. privileges). 

**Table of IP's**

| IP                                                | hostname   | GPU                   |               CPU                |  RAM   |       OS       | Add.Descrip. |          Main User           |
| ------------------------------------------------- | ---------- | --------------------- |:--------------------------------:|:------:|:--------------:|:------------:|:----------------------------|
| 132.68.147.15                                     | anpl-ws    | 2x RTX 2080ti (11 GB) |        i9-7920X @ 2.90GHz (24 cores)   |  64GB  | Ubuntu 18.04.2 |              |       Andrej Z., Yuri        |
| 132.68.146.194 (inaccessible 23/01/21)                                   | aevadim-07 | Quadro K620 (2 GB)    |   Xeon(R) E3-1241 v3 @ 3.50GHz   |  16GB  |   Ubuntu-16    |              |             Omri             |
| 132.68.144.232                                    | aevadim-10 | GTX 1080ti (11 GB)    | Xeon(R) CPU E5-1620 v4 @ 3.50GHz (8 cores) | 78.5GB | Ubuntu 18.04.5 |              | Undergrad projects, Yuri (temporarily) |
| ~~132.68.144.234~~ (temporary change - see above)                                   | aevadim-12 | Titan Xp (12 GB)      |   Xeon(R) E5-1620 v4 @ 3.50GHz   |  64GB  |   Ubuntu-20.04    |              |          Andrey Z.           |
| 132.68.146.223                                    | aevadim-18 | Quadro K620 (2 GB)    |   Xeon(R) E5-2630 v4 @ 2.20GHz (20 cores)   |  64GB  |   Ubuntu 18.04.5    |              |             Khen             |
| ~~132.68.146.151~~ (temporary change - see above) | aevadim-20 | 2x RTX 2080ti (11 GB) |        i9-9820X @ 3.30GHz (20 cores)       |  64GB  | Ubuntu 18.04.2 |              |       Yuri, Andrej Z.        |

...
..
.

** Network-Attached Storage (NAS) **

The lab has a 20 TB Synology NAS. It can be accessed through GUI or [through ssh](https://stackoverflow.com/questions/35694525/how-can-i-work-with-command-line-on-synology). 
As of 25/01/2021 the NAS is connected both to the Technion network and to the internal network in the big lab. Either way VPN connection is required to access it externally. 

| External (Technion) IP | Internal Lab IP | 
| --- | --- | 
| 132.68.147.228 | 192.168.1.107 |


** Routers **

| Name | External (Technion) IP | Internal Lab IP | 
| --- | --- | --- | 
| Linksys | 132.68.144.233 | 192.168.1.1 |


### Getting computer info (Ubuntu)

Feel free to replace the below with commands more directly giving the desired info.

**OS**:

```
bash$ lsb_release -a
```

**RAM**:

```
bash$ htop
```

**CPU**:

```
bash$ cpuinfo
```

**GPU**:

```
bash$ nvidia-smi  # If not installed, probably no cuda-compatible GPU.
```

**IP address and hostname**:

```
bash$ ip address  # usually 2nd interface listed, after "inet",
bash$ hostname    # self-explanatory...
```

### Accessing the Technion VPN
Edited 23/01/21 by Yuri.

These are the instructions I got from (CS dept.) support. The service is department-independent, should be available to any employee and  grad student at least, possibly undergrads as well. 

> To configure a VPN connection you need to follow these instructions:
>
> Pulse Settings: https://cis.technion.ac.il/en/central-services/communication/off-campus-connection/ssl-vpn/
>
> Token Settings: https://cis.technion.ac.il/en/central-services/communication/off-campus-connection/otp/
>
> Pulse:
>
> Server -          https://vpn.technion.ac.il
>
> User name -  Students - username@campus.technion.ac.il
>
> Staff users - username@technion.ac.il
>
> Password -    PIN code (specified when receiving a token)+OTP (From Google/Microsoft Authenticator)
>
> Password = PIN+OTP, must be written in one line and without spaces.
>
> I am writing only about OTP, since RSA support will be stopped in the near future.
>
> In case you have problems, you will need to contact support:
>
> https://cis.technion.ac.il/en/support/contact-cis-support/

In the above, the "alternative" VPN client for linux - `openconnect` - works great with command line in contrary to Pulse, which seems to be gui-only. The following macro (replace `<username>`) in `.bashrc` will only require entering a sudo and then the vpn password. 

``` bash
connect_vpn() {
    sudo openconnect -b --protocol=nc --user=<username>@campus.technion.ac.il https://vpn.technion.ac.il/
}
```





**[Back to Remote Connection](https://bitbucket.org/ANPL/anpl_mrbsp/wiki/Remote Connection/Remote Connection)**