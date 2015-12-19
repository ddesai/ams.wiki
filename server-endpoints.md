# Server Endpoints

## Proposed design for new endpoints:
* [/api/ams/v1/fetch_images](http://www.websequencediagrams.com/cgi-bin/cdraw?lz=dGl0bGUgQU1TIGFtcy92MS9mZXRjaF9pbWFnZXMgaW50ZWdyYXRpb24gUHJvcG9zYWwgCgpBTUFwcC0-AAIFOiBBcmUgACkHYXZhaWxhYmxlIGluIGxvY2FsIENBQ0hFPyAKCiMjIyAtLS0tLS0tLS0gWUVTIERhdGEgaW4gTE9DQUwAIwYAGAoAJgUKQUxUIFlFUy4gSQBOE0wAVwoAgQQPMSkgRGlzcGxheSB0aACBFghcbiBmcm9tACEWUzogMikgL2FwaS8AgXYTPyBmZWF0dXJlPUZFQVRVUkUtQ09ERSBcbiYgY291bnRyeV8AgWkFPUNPVU5UUlkAFwggJiBsYXN0VXBkYXRlZFRpbWVzdGFtcD0iRERNTVlZWVlISE1NIgoAgWIFQ09ERT0yMDAgLSAAKgYAgkMLb24gc2VydmVyCkFNUwCBKAdQdXQAgVgFZGF0YSBmb3IAgWUFXG4gZGV2aWNlIEMAgRIGIG9uAIF-BXRvcAA0CACDMAUAZQkAgQsVMTgxMjIwMTUxNDM0IEpTT04gd2l0aACDYAYgcG9pbnRlcnMAg3gPc3RvcmVzAIJrBQCBYBRcbgCEBQ8AJRoAgyYJAIQ3DiAAhGkPAIIfB3RoZSBVSQCBGwZuZXdlcgCFBgcKCgplbHNlAIJQCDQgLSBOTyBuZXcAgjwjAIIXDDQAaBBObyB1AIMbBmkAglYGVUkAYAwgPj0zAINBBVNFUlZFUiBFUlJPUiAtIGNvdWxkbnQgcmVzcG9uZCAAgn4RID49IDMwMACBVxBETyBOT1QgZACFSQdFcnJvciBcbiBObwCEIAgAfgkgCkVORApFTkQAhl4QTk8AhkUoTk8AhmIKcmUAdQUAhj4sTE9BRElORyBESUFMT0cAhiY5XwCGOSYAhkYYAIQqgigAhiEwAIV6VgCLIwcAiDUGZQCFWgV0bwCLMwV1c2VyAIc7CwCGCVAAWh4AhkIFRU5ECg&s=roundgreen)

## Current endpoints
   **(being used in ALPHA release of AMAPP)**  
* **AMS API Postman** -- https://github.com/ddesai/amapp-android/tree/master/AMApp/docs/postman-collections 

****

## Deprecated Endpoints 
### GCM Registration
* http://anoopam.org/eCommunity/gcm.php?action=registration&m=[IMEI_NUMBER]&gcm=[GCM_REG_ID]

### Get Image Last updated Date 
* **Mogri** -- http://anoopam.org/eCommunity/thakorji.php?action=status&image=god01L&location=india
* **kharghar** -- http://anoopam.org/eCommunity/thakorji.php?action=status&image=god01L&location=kharghar
* **surat** -- http://anoopam.org/eCommunity/thakorji.php?action=status&image=god01L&location=surat
* **uk** -- http://anoopam.org/eCommunity/thakorji.php?action=status&image=god01L&location=uk
* **usa** -- http://anoopam.org/eCommunity/thakorji.php?action=status&image=god01L&location=usa

### Todays Quote for Date:
* **1st** -- http://anoopam.org/eCommunity/todays_quote.php?action=1
* **2nd** -- http://anoopam.org/eCommunity/todays_quote.php?action=2
* **3rd** -- http://anoopam.org/eCommunity/todays_quote.php?action=3
* ..............
* **31st** -- http://anoopam.org/eCommunity/todays_quote.php?action=31