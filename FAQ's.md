# Resource Usage Specifically for Manager
The manager typically stays pretty lean in the world of CPU and memory usage as it's not generally doing much besides checking system information, server process information and of course disk/ssd IO when loading settings or saving them.

### Memory
I've done some testing but nothing for extended periods of time yet. It should generally be pretty good as GarbageCollector is decent.
> Windows 11 i9 14th gen with 96GB of RAM
> * Game server running and monitoring - averaging 150<->170MB of manager RAM usage
> * ![image](https://github.com/user-attachments/assets/4d0f64d9-cbcc-4bba-8aa8-282d67e58628)
> * It will balloon during certain events but then clear as you can see in the above short run example

### CPU
> * CPU usage about 0.1%-ish, debugger showing 0%
> * ![image](https://github.com/user-attachments/assets/4d0f64d9-cbcc-4bba-8aa8-282d67e58628)
> * Generally it'll use nothing, it may spike if IO operations are slow but that shouldn't be the case as the server shouldn't really be ran on slow storage - especially if it's slow enough for writing a couple KB of data at a time.