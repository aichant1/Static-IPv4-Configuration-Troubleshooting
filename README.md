<h1>Static IPv4 Configuration, Connectivity Testing, and Troubleshooting</h1>


<h2>Description</h2>
In this lab, I configured a static IPv4 address on a Windows 10 administrative workstation, verified connectivity to another host, created output files from command-line results, and troubleshot a name resolution / IP conflict issue before restoring proper communication.
<br />


<h2>Environments Used </h2>

- <b>Machine: W10-Admin
- Network: 192.168.10.0/24
- Default Gateway: 192.168.10.1
- DNS Servers: 192.168.10.10, 8.8.8.8
- Other Hosts Tested: W10-Admin2 → 192.168.10.5 WS1 / WS1.hexelo.com → 192.168.10.16</b>

<h2>Key Tasks Performed</h2>

Configured static IPv4 addressing using netsh

Verified adapter configuration with ipconfig

Tested host connectivity using ping

Documented command output using command-line redirection

Identified IP address conflict via Event Viewer (Event ID 4199)

Restored correct network configuration and validated communication
<h2>Skills Demonstrated </h2>

- <b>Static IPv4 configuration with netsh
- Verifying network settings with ipconfig and netsh
- Testing connectivity with ping
- Redirecting command output to text files
- Basic troubleshooting with Event Viewer
- Identifying an IP address conflict
- Confirming DNS/name resolution after correcting configuration</b>

<h2>Lab walk-through:</h2>

<p align="center">
Initial ipconfig showing 192.168.10.4 <br/>
<img width="1958" height="1772" alt="image" src="https://github.com/user-attachments/assets/d53f2c51-9530-4bb5-a4da-f54010af8ffa" />
<br />
<br />  
Successful ping to W10-Admin2 <br/>
<img width="1958" height="1772" alt="image" src="https://github.com/user-attachments/assets/1bcfbbde-c69a-4893-8bff-67754b4324e2" />
<br />
<br />
Configured a new static IPv4 address using netsh and documented configuration output.<br/>
<img width="1109" height="887" alt="Screenshot 2026-02-26 at 4 55 14 PM" src="https://github.com/user-attachments/assets/fe220743-78ca-4b08-80c6-9f8df48985ad" />
<br />
<br />
Attempted to reach host WS1, but connectivity failed after the IP address change. <br/>
<img width="1153" height="931" alt="Screenshot 2026-02-26 at 4 49 48 PM" src="https://github.com/user-attachments/assets/5d55fd73-32f1-4e22-9779-6e715709c50f" />
<br />
<br />
Event Viewer log showing Event ID 4199 (TCP/IP) indicating an IP address conflict.<br/>
<img width="1153" height="931" alt="Screenshot 2026-02-26 at 4 52 38 PM" src="https://github.com/user-attachments/assets/c8062506-e7f3-4489-bf1c-a05b77efff68" />
<br />
<br />
After restoring the correct IP configuration, successful communication with WS1 (192.168.10.16) was verified using ping.<br/>
<img width="1109" height="887" alt="Screenshot 2026-02-26 at 4 59 11 PM" src="https://github.com/user-attachments/assets/3ddb74ce-d50b-49c7-b445-5cea2fe92d86" />
<br />
<br />

</p>

<!--
 ```diff
- text in red
+ text in green
! text in orange
# text in gray
@@ text in purple (and bold)@@
```
--!>
