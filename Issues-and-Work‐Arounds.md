# Known Issues

## iptables-persistent

If you use `iptables-persistent` and save your iptables rules using the `iptables-save > /etc/iptables/rules.v4` command while pgld is running, on reboot, pgld will fail to start.

I've run into this issue countless times now, and after finally tracking down what's been going on, it appears that `iptables-persistent` causes issues with how pgl is run.  When pgld starts, it expects to not find any existing pgl chains in iptables.  Unfortunately, rules restored by iptables-persistent upon boot that mention anything regarding pgl or its chains will cause pgl to fail to start.  pgld expects that a cleanup happened and that no pgl chains exist when it tries to start, but that's not the case because iptables will start with what it was saved with if iptables-persistent is used.  

For anyone else that runs into this problem, the solution for now is to remove any mentions of pgl in your saved iptables rules file:  `/etc/iptables/rules.v4`.  That way, your custom iptables rules that don't involve pgl will still be reloaded on reboot, and pgl will start normally without issues.

Maybe pgl should add a pre-start script that runs from /etc/pgl similar to how any *_insert.sh* or *_remove.sh* scripts are run from this directory post start and stop? 

That, or maybe pgl needs to clean itself up again (before attempting to insert / create the iptables pgl chains) on start even if that may be redundant, as that will prevent similar issues from other packages from occurring.  

I'm not sure what the correct way to fix this problem is, but I thought this might be helpful for someone. 

## Compiling on Newer Linux Operating Systems

This repository has been updated so that pgl will compile properly on newer versions of Linux running newer versions of gcc. 