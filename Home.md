Welcome to the PSGumshoe wiki!
## Index 

## Capabilities

Collection capabilities:
* network connections
* DNS cache
* ARP cache
* Mutexes
* Named pipes (ideally with owning process information)
* Registry (with timestamps - i.e. PowerForensics)
* Files w/ hashes (with timestamps - i.e. PowerForensics)
* PE parsing w/ signature validation, entropy calculations, imphash, etc.
* Persistence
    * Scheduled tasks
    * Scheduled jobs
    * Everything in Autoruns…
    * WMI Event Subscriptions
* Security Solution Logs
    * Symantec Endpoint Protection Logs
    * McAfee AV Logs
* Services w/ related service binary information
* Event logs - how do we not recreate the wheel here with the great event log support in PowerShell?
* AppCompatCache
* RecentFileCache.bcf
* Prefetch
* Amcache (Win8+)
* Recent files
* Shell bags
* User listing
* Sysinfo listing w/ hostname, OS, patch level, IPs for all adapters, etc. 
* NTFS Journal parser
    * UsnJrnl
    * LogFile
* Web browser URL history + file download history parsers
* Kerberos ticket info per logon session (LC)
* PLEASE ADD/REMOVE/PRIORITIZE as necessary

Active Capabilities:
* Close network connection
* Close handle
* File Operations
    * DD
    * “Forensically sound” file copies
    * Recover deleted file
* Process dump (e.g. Out-Minidump)