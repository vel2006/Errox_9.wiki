Welcome to the Errox_9 wiki!

This wiki will dive into the more technical aspects of Errox_9. But first, a quick message from the dev. While Errox_9 is not the best host discovery tool out there, I am determined to make it as good if not better than the other tools out there. Now that that's over, lets get into the technical side of things.

## How Errox_9 works
Errox_9 is my best constructed host discovery tool yet, and isn't all to technical at the time and each line is commented telling what it does. Anyway, here is the more in depth side of Errox_9. When starting the script, it will first use ifconfig and store it's output within a temporary array for analysis. During the analysis it will go through the array and save any network interface that isn't the loopback address within a new array named Interfaces. Then looping through the interfaces, the script will get information about the devices on that network interface through arp-scan. After getting the network and device information by arp-scan Errox_9 will save the network type and information within the variable type. Right after Errox_9 will go through the scanResult variable that holds the output from arp-scan, then extracting the IPs from it and save them within the array IPs. The script will then do the same for the MAC address, when its done Errox_9 will print out all the information it has gathered.

## Updates to come
Errox_9 is currently the best script I have published on GitHub and plan to keep it that way. The updates to come will consist of:
1) Faster scan time and quieter scan through home made scanning method
2) Port scanning on the discovered hosts
3) Scanning remote networks