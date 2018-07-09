---
title: Skydive with oVirt
category: Integration with oVirt
authors: mburman

# Skydive

## Summary
Skydive is an open source real-time network topology and protocols analyzer providing a comprehensive way of understanding what is happening in your network infrastructure.
The common use cases will be, troubleshooting, monitoring, SDN integration and much more.
It has features such as:
* Topology capturing - Captures network topology, interface, bridge and more
* Flow capture - Distributed probe, L2-L4 classifier, GRE, VXLAN, GENEVE, MPLS/GRE, MPLS/UDP tunnelling support
* Extendable - Support for external SDN Controllers or container based infrastructure, OpenStack, OpenContrail, Docker. Supports extensions through API
* Distributed

[Skydive network](http://skydive.network/)

## Installation steps
1. git clone https://github.com/skydive-project/skydive.git
2. Create inventory file
~~~~  
  [skydive:children]
    analyzers
    agents

[skydive:vars]
skydive_listen_ip=0.0.0.0

[analyzers]
<FQDN> ansible_ssh_user=root

[agents]
<FQDN> ansible_ssh_user=root
<FQDN> ansible_ssh_user=root
<FQDN> ansible_ssh_user=root
~~~~

3. Edit git/skydive/contrib/ansible/roles/skydive_analyzer/defaults/main.yml
~~~~
