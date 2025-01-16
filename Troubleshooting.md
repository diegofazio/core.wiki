**Troubleshooting Notes**\
(just started! no much content yet...)

#### NETWORKING
* **Problem**: Windows 7 computers asking for network password to access shared files and printers on Windows XP PRO computer.
   * **Solution**: Please open gpedit.msc in Start menu on the Windows 7 machine, locate to the branch Computer 
Configuration\Windows Settings\Security Settings\Local Policies\Security Options\. Then make the change on 
the policy  Network security: LAN Manager authentication level. (Ασφάλεια δικτύου: Επίπεδο ελέγχου ταυτότητας του LAN Manager)\
Change to “Send LM & NTLM - use NTLMv2 session security if negotiated”. 
      * _origin_: [**here**](https://social.technet.microsoft.com/Forums/windows/en-US/056ad9d2-b459-4820-b06f-77472e277ac6/windows-7-computers-asking-for-network-password-to-access-shared-files-and-printers-on-windows-xp?forum=w7itpronetworking)  (_see also_: [**this**](https://support.microsoft.com/en-us/help/823659/client-service-and-program-issues-can-occur-if-you-change-security-set))

* consider studying : "\Windows\System32\drivers\etc\hosts"
   * see [this](https://www.technipages.com/windows-access-denied-when-modifying-hosts-or-lmhosts-file) firstly 