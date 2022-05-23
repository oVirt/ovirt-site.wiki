Collecting here questions to be asked with oVirt 2022 Survey.

oVirt 2021 survey results (with questions): https://docs.google.com/forms/d/1RcSzRQ2YmB2U3MNlWk0YqTVFdGYIdguk46K2A-DZEvc/viewanalytics

The following is just a draft of what will be asked within the survey, it's not the survey itself.

## Do you plan to replace oVirt with a different virtualization solution?
* I stay with oVirt
* KubeVirt
* VMWare
* Nutanix
* Proxmox
* Other - please specify

## Once CentOS Stream 9 support will be completed, are you going to use it?
* yes
* no

## Are you using cinderlib / ceph integration?
* yes
* no

## Are you missing CentOS Linux compared to CentOS Stream?
* yes
* no

## How often do you log in as an admin to VM Portal? (choose one)
- almost never
- less often then to Web Admin
- as often as to Web Admin
- more often than to Web Admin

## When logged in as an admin to VM Portal - what kind of activities do you perform? (choose all that apply)
- verify reported user problems
- verify if it works
- typical user tasks
- admin tasks

##  Have you encountered cases when a regular user had to be given admin rights to unblock his daily work? (specify cases if any)
*text box / open answer*


##  Which user settings in VM Portal are in use in your installation? (choose all that apply)
- language
- refresh interval
- do not disturb
- preferred console type
- connect automatically (with a console to a VM)
- fullscreen (for any console)
- Ctrl+Alt+Del mapping (VNC or SPICE)
- smartcard (SPICE)
- SSH  key (Serial Console)


## What console type do you use for Windows VMs? (choose all that apply)
- RDP
- Native SPICE
- Native VNC
- Browser VNC (noVNC)
- Serial
- other (specify)

## What console type do you use for non-Windows VMs? (choose all that apply)
- Native SPICE
- Native VNC
- Browser VNC (noVNC)
- Serial
- other (specify)

## Console usage patterns in your installation (choose all that apply)
- user is free to choose console according to personal preference
- choice is dictated by the client OS (i.e. thin client, Mac, etc)
- user choice is altered by system-wide config (i.e. ClientModeConsoleDefault)
- user choice is restricted by removing consoles via VM config
- user choice is restricted (outside of oVirt)  by blocking access (i.e. on firewall)

## Which user settings (i.e. persisted settings for the logged-in user) in Administration Portal are missing and highly required to be added?
- disable confirmation messages settings
- disable notification messages setting
- session timeout settings
- refresh intervals settings
- global level console options (and not just per VM)
- anything else?

## Which improvements in the UI (for Admin Portal and VM Portal) do you think are mostly required?
*a free text answer*

## Do you use any 3rd party management utility?
- oVirt Desktop Client
- moVirt (abandoned in 2022)
- Other: Free text entry.

## If you use a third party management utility, what kind of users are allowed to use it?
- Admins only.
- End Users only.
- Admins / End Users.
- Auditors.
- Everyone.

## If you use a third party management utility, what is your primary reason for using it?
- Avoid using a web browser.
- Limit engine visibility to end-users / avoid overwhelming them.
- Backup and Restoration.
- Security.
- Other: Free text entry.

## If you use a third party management utility, what is a feature you'd like to see implemented most?
- Image upload / download.
- VM creation / deletion.
- VM config edit.
- Other: Free text entry.

## What is the most frusturating part of managing an oVirt installation?
- Storage Domain connectivity.
- CentOS Stream updates.
- Certificate Management.
- Lack of CPU type options / Unsupported configurations.
- Lack of official support for versions other than the most recent release of oVirt.
- Other: Free text entry.

## What feature would you like to see implemented in oVirt? (Select all that apply.)
- More CPU types / allow unsupported VM hosts.
- Centralized Certificate Management.
- VM PCI bus tree editing. (Change order of the VM's PCI devices / Change PCI slot numbers for VM devices / etc.)
- UEFI vars support for non-SecureBoot VMs.
- VM UEFI firmware replacement. (Upload replacement firmware for a VM to use via the WebUI.)
- Additional Engine / VDSM Host OS support. (Alma / Rocky / Debian / etc.)
- Integrated Power Utilization Monitoring.
- Other: Free text entry.

***

# Need clarification on what to ask exactly:

It would be great if we could cover questions along the following lines.
Developers
1.	Scope: Will a feature add any value to a specific customer or a number of customers? 
2.	Efforts: How long would it take to add the feature?
3.	Impact: What impact it may have on existing users/setups?
4.	Compatibility: Would this feature cause issues in terms of backward compatibility?
5.	Extensibility: Is it going to be extensible / what other sub-features may need to be added/deleted?
6.	Dependencies: Do we have any dependency on other technology that is not controlled by oVirt like qemu, libvirt 
7.	Enhancement vs Rewrite: If the specific technology is dated and/or is too old, is it worth rewriting that piece of functionality via modern frameworks/architecture.