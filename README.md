#  Shinobi Linux: Fix `ERR_CONNECTION_REFUSED`

> A simple step-by-step troubleshooting guide to resolve the `ERR_CONNECTION_REFUSED` issue on Shinobi Linux CCTV Dashboard.

---

##  Root Cause

#### This error usually occurs when the Shinobi web dashboard becomes unresponsive due to one of the following reasons:

 • Sudden Power Outage / Server Shutdown: The server turned off unexpectedly, causing PM2 service processes to stop.
 
 • Network Disconnection: Your client device and the server are not connected to the same local network (LAN/Wi-Fi).
 
 • Incorrect Port or IP Address:** You might be trying to access the dashboard using the wrong port number or an outdated server IP address.


##  How to Fix

Follow these quick steps to restore access to your Shinobi dashboard:

### 1.Access Server via SSH
Open your terminal or command prompt, then log in to your Shinobi server:
```bash
ssh username@your-server-ip
```

### 2.Restart All PM2 Services
Once connected, restart all background node processes by running:
```bash
sudo pm2 restart all
```

### 3.Verify Status
Wait for the process list to display. Ensure that all Shinobi services show the status online.

### 4.Re-access Dashboard
Open your preferred web browser and re-check your IP address and port before accessing the server URL:
