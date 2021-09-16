1. SRS Host VM instances in a **DHCP **network receive the** same IP Address**<br/>
**Reason:** The SRS Host VM OVA has machine Id that is not changed with new deployment <br/>
**Solution:** Run `echo -n > /etc/machine-id` in the SRS Host VM guest to cleanup the machine Id and reboot. <br/>