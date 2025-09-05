# Splunk Basics Lab


## Objective 
Install Splunk Enterprise, configure ingest of logging data from Windows, and run basic SPL queries of Windows Event Log data. 

## Skills Learned
- Installing Splunk on Linux with the use of Splunk documentation
- Configuring ingestion of data into Splunk using the Universal Forwarder (UF)
- Running basic Search Processing Language (SPL) queries to examine events of interest (EOIs)

## Tools Used
- Splunk

## Steps
### About Splunk
Splunk is a data analysis platform that is widely used as a Security Information and Event Management (SIEM) by Security Operations Centers (SOCs). Splunk’s powerful functionality includes integrating logging information from various sources, searching through data with customized queries using the Search Processing Language (SPL), configuring alerts to sound when certain conditions are met, and creating custom reports and dashboards. 

### Installation of Splunk Enterprise
As per the Splunk Enterprise 10.0.0 downloads page, Splunk Enterprise does not support Windows 11, only recent versions of Windows Server.  Instead, I add an Ubuntu Desktop VM (24.04.3 LTS) to my home lab and install Splunk there. 
<img width="487" height="310" alt="image" src="https://github.com/user-attachments/assets/ec1e058c-dc84-4f11-ba17-92409c704d54" />

With the Ubuntu VM installed, I download the .deb file from Splunk and begin installation! (Following the steps from the official documentation - <a href="https://docs.splunk.com/Documentation/Splunk/9.4.2/Installation/InstallonLinux">Splunk Installation on Linux</a>).
<img width="975" height="394" alt="image" src="https://github.com/user-attachments/assets/de6701e3-69a8-4895-b844-6d3ec063dc78" />

I head to the terminal and run dpkg –i  and wait for Splunk to install. Splunk has been installed in the /opt/splunk directory. Next, I start the Splunk service and set up an admin username/password to access the service. I confirmed it was running on port 8000 using the ss command to view listening ports.

<img width="488" height="59" alt="image" src="https://github.com/user-attachments/assets/5f95028a-4040-4163-82d7-5d113d310097" />
<img width="750" height="250" alt="image" src="https://github.com/user-attachments/assets/0ba52efb-8c6d-41da-bd13-bb9b195f11d5" />

Success! I’m now able to sign into the web interface (search head) and start adding data.
<img width="975" height="486" alt="image" src="https://github.com/user-attachments/assets/b22e9865-5012-40b9-b519-7ee31eb9dce4" />

I also configure Splunk to start when the system boots, as recommended by the documentation.
<img width="488" height="59" alt="image" src="https://github.com/user-attachments/assets/a6285087-9005-4f10-ba57-4409ff6ff505" />

### Configuring Data Ingest (Universal Forwarder)
I want to configure my Windows 11 VM to send Windows logs to Splunk in real time, rather than having to constantly export the file and add it into Splunk that way. I’ll be using the Universal Forwarder option (without a Deployment Server, as this is a small lab environment.)

First, I configure Splunk to receive the incoming logs. I click on “Settings” in the top toolbar and select “Forwarding and receiving” under “Data.” 
<img width="975" height="422" alt="image" src="https://github.com/user-attachments/assets/898e55c6-e068-47bc-9602-2d4da6fb7f6c" />

Under “Receive Data” and “Configure receiving,” I select “Add new.” This will allow me to configure the  Ubuntu machine to listen on a specific port for data that is sent by forwarders. I choose to listen on port 2233.
<img width="975" height="256" alt="image" src="https://github.com/user-attachments/assets/47fed087-69d1-4ec3-b618-f31c39a48ea1" />

After selecting “Save,” I can see that port 2233 is enabled for listening:
<img width="975" height="241" alt="image" src="https://github.com/user-attachments/assets/a86c5cc8-7143-457d-b957-63ec0ffbb3c4" />

Over on the Windows 11 VM, I sign into my Splunk account and download the Universal Forwarder .msi for Windows 11. A least privileged user named “splunkforwarder” will be created, as per the documentation. (Prior to downloading, I ensured I met the hardware requirements for UF.)
<img width="925" height="281" alt="image" src="https://github.com/user-attachments/assets/af7ed58a-92e1-4541-931d-b27366429ff3" />

I run the installer, agree to the License agreement, and select Custom options to ensure that a virtual account is created. I also select the specific logs to send to Splunk and specify the IP address and port that is listening for data. (192.168.216.136 and port 2233)
<img width="517" height="404" alt="image" src="https://github.com/user-attachments/assets/ec432d49-a2dc-4975-8c42-107f0f070e31" />

After installing the forwarder, I confirm that the service is running via PowerShell.
<img width="542" height="129" alt="image" src="https://github.com/user-attachments/assets/5fd48755-19f0-4a20-b28f-c972aa634b71" />

After a bit of troubleshooting with stopping and restarting services, I confirmed that I am receiving data from the forwarder, which is sent to the default index “main.”
<img width="975" height="439" alt="image" src="https://github.com/user-attachments/assets/96abf3a0-c67a-45ac-8358-0b4eda851541" />


### Basic SPL Querying

Now that Windows Perfmon and Event Log events are being sent to Splunk, I want to run a few basic SPL queries.

I filter my queries strategically to achieve the best performance when searching with Splunk. The most effective way to optimize performance is by limiting the time range in which to search. Other helpful options include filtering based on index, source and sourcetype, and host. 

I am searching within the time range from August 27 to September 5th (today), the main index, and for the host “DESKTOP-NU1LFI0,” which is the Windows system I chose to monitor. This will still allow me to search across the various source and sourcetypes that are indexed from the Windows Event Log and PerfMon.
<img width="975" height="348" alt="image" src="https://github.com/user-attachments/assets/c38b5ce2-b3c6-4112-a00a-e0007c6c757e" />


#### System Start and Shutdown Times

First, I focus on when the system has booted or shutdown during this time frame. The Windows Security Log records startup events as event ID 4608, when LSASS starts. However, event ID 4609 (associated with system shutdown) was not found in the logs. (See Reference Materials section, "Ultimate Windows Security") Other sources recommend checking event IDs that related to when the Windows Event Viewer service starts/stops.

Instead, I did a little more digging into the Microsoft documentation and decided to query the System Event Log for event IDs 12 and 13. (See Reference Materials, Microsoft Documentation for Troubleshooting Unexpected Reboots.) I prefer this approach as the event’s message includes an exact timestamp of when the system was started and shutdown.
<img width="975" height="363" alt="image" src="https://github.com/user-attachments/assets/3ceee68d-1220-422f-8ee0-3d030eeaf6dc" />

This yields 10 total results. On the left side of the screen, if I scroll down to “EventCode” under “Interesting Fields,”  I can see exactly how many records correspond to startup/shutdown:
<img width="792" height="423" alt="image" src="https://github.com/user-attachments/assets/e97bcdad-1e91-4497-9cf8-6ddeaf0488db" />

Restarts (event IDs 1074, etc.) and unclean/unexpected shutdowns (event IDs 41 and 6008) are not included in the results, which could account for the some of the discrepancy between the number of startups and shutdowns.

#### Failed Logins

To view the number of failed login attempts on the system, I query the Security Event Log for event ID 4625, as per "Events to Monitor." (Alternatively, one can search for “failed to log on.”) Regardless of the approach, I obtain 4 results.
<img width="975" height="403" alt="image" src="https://github.com/user-attachments/assets/f4aaf54f-7fcf-4ffb-b11a-fdaf5ff897a5" />

Three of those records state that the “homelab” user account was disabled when I tried to log on in 8/27. This is when I first installed the machine, so the messages are most likely related to that.
The event on 9/5 states that the failure reason was “unknown user name or bad password.” Correct - I intentionally entered the wrong password for this demo.


#### Critical and High Severity Level Events

Finally, I view any Critical or High severity level events by filtering on the “Type” field. I remove the “source” filter as I want to examine all the logs from that host within that time frame. An analyst may wish to create an alert based off this query to monitor the health of systems in the network.
<img width="975" height="406" alt="image" src="https://github.com/user-attachments/assets/236a959c-66c2-49a6-9500-4978bae822df" />

One record is returned. Further investigation reveals that it is a critical event indicating that “The system has rebooted without cleanly shutting down first.”

## Summary

In this lab, I installed Splunk Enterprise, installed and configured the Universal Forwarder (UF) on a Windows host, and practiced running some SPL queries to examine potential events of interest (EOI) from the Windows event logs.

I found I really enjoy working with Splunk! In a later lab, I aim to monitor more systems, configure alerts, and create reports and dashboards.


## Reference Materials

<a href="https://www.splunk.com/en_us/blog/learn/splunk-tutorials.html#in-linux">"Getting Data In to Splunk Enterprise on Linux" (Video from Splunk)</a>

<a href="https://docs.splunk.com/Documentation/Splunk/9.4.2/Installation/InstallonLinux">Splunk Documentation - Installation on Linux</a>

<a href="https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/plan/appendix-l--events-to-monitor">Microsoft Documentation - Events to Monitor</a>

<a href="https://learn.microsoft.com/en-us/troubleshoot/windows-server/performance/troubleshoot-unexpected-reboots-system-event-logs">Microsoft Documentation - Events For System Start Up and Shutdown (Troubleshooting Unexpected Reboots)</a>

<a href="https://www.ultimatewindowssecurity.com/securitylog/book/page.aspx?spid=chapter12">Ultimate Windows Security - Security Log (Events for System Startup and Shutdown)</a>
