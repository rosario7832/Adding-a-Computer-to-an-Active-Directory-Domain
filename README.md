# Adding-a-Computer-to-an-Active-Directory-Domain


To add a client computer to an **Active Directory** domain, we will use a virtual machine running **Windows 7** in **VirtualBox** (you may also use Windows 10 or 11).

## Steps

1. Open the **System Settings** and select **Rename this computer or change its domain or workgroup**.  
2. In the window that appears, click **Change**.  
3. In the **Computer Name** field, enter the desired name. In this example, we will use **CLIENTE1**.  
4. In the **Domain** field, type the domain name, for example: `mydomain.com`.  
5. After confirming the changes, the system will prompt for credentials. Enter the **domain administrator’s username and password** that were created previously.  

<img src="https://i.imgur.com/Vpsnek8.png" height="70%" width="70%"/>
Finally, **restart the computer** to apply the changes and complete the process of joining the domain.

Once the process is complete, you can **verify in Active Directory Users and Computers** that the computer has been successfully added to the domain.

<img src="https://i.imgur.com/jDxPTmH.png" height="70%" width="70%"/>     


---

## Network Requirement

For the client computer to **find and join the domain**, it must communicate directly with the **Domain Controller (DC)**.  
This means that both the client and the server must:

- Be on the **same local network (LAN)** or **virtual subnet** (for example, in VirtualBox).  
- Be able to **resolve the domain name** (e.g., `mydomain.com`) through the **Active Directory DNS server**.  

---

## Configuring the Network in VirtualBox

To ensure proper communication between the **Domain Controller** and the **client**, configure their network adapters as follows:

1. Open **VirtualBox** and select your virtual machine (both the server and the client).  
2. Go to **Settings → Network**.  
3. Under **Adapter 1**, choose one of the following options depending on your needs:

   ### Option 1: Host-Only Adapter  
   Both machines are connected to a private network that allows them to communicate with each other, but not access the Internet.  
   > **Recommended for isolated lab environments.**

   ### Option 2: Internal Network  
   Similar to Host-Only, but creates a completely private network between virtual machines only.  

   ### Option 3: NAT + Host-Only Adapter (Two Adapters)  
   - **Adapter 1:** NAT (for Internet access)  
   - **Adapter 2:** Host-Only Adapter (for communication between the client and the domain controller)  
   > **Recommended** if you need both Internet access and domain connectivity.

4. Make sure that the **client machine uses the Domain Controller’s IP address as its primary DNS server.**  
   Example: If your Domain Controller’s IP is `192.168.56.10`, set that as the client’s DNS.

After applying these settings, start both virtual machines and verify that you can **ping** the Domain Controller from the client.  
If the ping is successful, you can proceed to join the domain as described above.
