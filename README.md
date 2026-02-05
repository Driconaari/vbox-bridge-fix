# 🛠️ VirtualBox Bridged Networking Fix

**The Problem:** VirtualBox shows "Invalid Settings Detected" when selecting **Bridged Adapter**, or the **Name** dropdown is completely empty. This prevents the Guest VM from being recognized as a "Secure Context," which breaks modern Web APIs like `crypto.subtle` and `navigator.locks` in browsers (common in Supabase/Firebase labs).

## 🚀 The Fix (Manual Driver Hook)

If running VirtualBox as Administrator doesn't help, follow these steps on the **Host (Windows) machine**:

1. **Network Connections**: Go to `Control Panel > Network and Internet > Network Connections`.
2. **Properties**: Right-click your active internet adapter (Wi-Fi or Ethernet) and select **Properties**.
3. **The Hook**: Look for `VirtualBox Bridged Networking Driver`.
   - **If it's there but unchecked**: Check the box and click **OK**.
   - **If it's missing**: 
     - Click **Install** > **Service** > **Add**.
     - Click **Have Disk** and navigate to:  
       `C:\Program Files\Oracle\VirtualBox\drivers\network\netlwf\VBoxNetLwf.inf`
     - Select it and click **Open/OK**.
4. **Result**: Restart VirtualBox. The "Name" dropdown will now be populated, and you can bridge your connection.



## 🎯 Why this is essential for Labs
Browsers (Chrome/Firefox) disable advanced features on insecure connections. By Bridging the connection:
- You get a "real" local IP.
- You can use `.local` hostnames.
- `window.isSecureContext` becomes `true`.
- **Supabase/Auth** functions will no longer crash with `DOMException`.

---
*Created for the "FakeBank" Recon Lab community.*
