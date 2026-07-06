# Troubleshooting log

---

## Session 2 - Linux Server and SSH

### VM boots into installer upon Ubuntu installation

**When it happen**
After Ubuntu Server installation completed and the VM restarted, the VM installer started again instead of booting into the installed system. 

**Cause**
The Ubuntu Server ISO was still attached to the VM virtual optical drive

**How I fixed it**

1. Shut doown the VM (Machine > Close > Power off)
2. Go to VM Settings > Storage
3. Click the optical drive
4. Click the small icon and select Remove Disk from Virtual Drive
5. Start the VM again

The VM booted correctly in the installed Ubuntun Server.

**How to prevent it** Dring Ubuntu Server Installation final steps, remove the ISO from virtual optical drive

**Lesson** Always check the optical drive in Settings after a fresh installation

