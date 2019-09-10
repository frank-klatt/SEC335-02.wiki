The most notable things to take from this lab are the NMAP options.<br>
T1-T5 all relate to the frequency that NMAP sends probing requests to hosts. At T1, they are very slow, so they are also very unlikely to be detected. T5 is the opposite, very loud and obvious to anyone. Best used for internal testing where you aren't trying to be quiet.<br>
-Vs is an option that detects service details on relevant ports. Helpful for learning the environment the target host is operating.<br>
-O detects operating system. Not always accurate, but it will offer up guesses under suboptimal testing conditions.<br>
-iL allows the user to feed NMAP a large (or small) list of IP addresses to scan in the form of a text file. One address per line works, as well as comma separation and CIDR blocks.<br>

The lab itself was just a matter of probing the local networks to find the planted addresses and relevant ports. 