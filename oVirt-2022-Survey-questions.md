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