$${\color{red}Work\ in\ progress:\ This\ feature\ is\ in\ under\ development\ and\ not\ freely\ available}$$

The square cube law is the bane of every builder. The TL;DR of the square cube law is that, the larger the base, the less rockets spent to raid per unit resource spent to build. While the building size tax makes linear scaling impossible, what if we can take the function down from a cubed function to just a squared one?

Legion answers this by adding rings upon rings of turrets around the base in question, creating an exclusion zone what prevents approach lest the raiders consign to raid turret/power pods. But what of the 12 turret limit? That's where the legion software comes in
1. Through a series of smart switches and alarms, Legion can strategically enable only the turrets that maximizes pain for the raiders
2. Legion defense perimeters are intended to be at least 500% wider than a standard compound, this extra space allows the software to enable more than 12 turrets to deter a multi-front raid

![image](https://github.com/unreadable-code/rust-engineer/assets/18103838/8bde182a-0dab-46a0-860f-592890a62ed7)

Legion is base agnostic, meaning it is an appliance that can be used in any base design, where it replaces or encloses a compound. Though we recommend floor stacked bases as they deter top down raids that bypass the defense perimeter.

# DoS Invulnerability
The tech minded folks might be wondering what happens when a script kiddie throws a tantrum and initiates a DoS attack against the legion software. Note that the turret control program and the web UI are ran on separate machines, where the later acts as a proxy to the former. Any DoS attack against the UI that some how overwhelms CloudFlare's DoS protection can not affect the turret controller's ability to fulfill its function

# Availability
This software is still under development and available only to specifically permitted alpha testers. We are looking for trios or more who are looking to deploy the solution in live scenarios. Though our technicians are limited and neither support nor performance will be guaranteed