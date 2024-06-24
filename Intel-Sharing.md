Originally this program was created to stop a 10+ sized village from accidentally raiding each other's FOB/stash bases. The in game team UI can not fulfill this purpose because teams are short lived (usually forming and dissolving daily), while intel sharing must happen across the entire wipe. So to address the persistence problem, we've created a separate "friends" system that allows up to 16 individuals to share intel independent of in game systems

# Add a friend

Before information may be shared, both sender and receiver must friend the other (this prevents hostile friending and spamming)
1. both parties must find their steam IDs (see <a href="https://help.steampowered.com/en/faqs/view/2816-BE67-5B69-0FEC" target="_blank">valve wiki</a> for how to do this)
2. paste the steam ID of your friend into the "Add friend" box and press enter
3. if you've pasted a valid steam ID, their name will be added to your friends list

# Points of interest

Points of interests are similar to the in game markers. They can be named and pinned to your current location. Points of interest created by you will always be visible on your map. To see PoIs created by your friends, enable the "see friends' PoIs" toggle

![image](https://github.com/unreadable-code/rust-engineer/assets/18103838/3a43bd46-dc25-4c5e-ac47-72fef18e09c1)

# Trust but verify

Some friends you trust more, some less, as such is life. The trust system allows you to specify
1. a trust "level" on each of your friends. This is the number beside their name in your friends list

![image](https://github.com/unreadable-code/rust-engineer/assets/18103838/8362e643-11fb-4b28-aa44-289068595708)

2. a trust "requirement" on each of your shareable intel. These are the numbers in the "intel sharing" menu

![image](https://github.com/unreadable-code/rust-engineer/assets/18103838/28b62dc7-c509-4bfc-b652-bc6a1541c28d)

Note that for points of interest, you may set a minimum trust requirement for all points of interest in the "intel sharing" menu and then set a higher trust requirement for individual points of interest. This could be used for example to share your base locations with all friends but stash locations with only a few extra trusted folks

