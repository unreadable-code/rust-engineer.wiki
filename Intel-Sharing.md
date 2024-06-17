# Sharing is caring

Originally this program was created to stop a 10+ sized village from accidentally raiding each other's alternate bases. To this end the friends system allows you to add up to 16 friends and share points of interest with them. All you need is their steam ID (see [valve wiki](https://help.steampowered.com/en/faqs/view/2816-BE67-5B69-0FEC) for how to get it) paste it into the "Add friend" box and press enter

Both the sender and receiver of information must friend each other for any intel to be shared. This prevents a hostile actor from friending and spamming

Once both parties has friended each other, points of interest will be drawn on the map by enabling the "see friends' PoIs" toggle

![image](https://github.com/unreadable-code/rust-engineer/assets/18103838/3a43bd46-dc25-4c5e-ac47-72fef18e09c1)

# Trust but verify

Some friends you trust more, some less, as such is life. The trust system allows you to specify
1. a trust "level" on each of your friends. This is the number beside their name in your friends list

![image](https://github.com/unreadable-code/rust-engineer/assets/18103838/8362e643-11fb-4b28-aa44-289068595708)

2. a trust "requirement" on each of your shareable intel. These are the numbers in the "intel sharing" menu

![image](https://github.com/unreadable-code/rust-engineer/assets/18103838/28b62dc7-c509-4bfc-b652-bc6a1541c28d)

Note that for points of interest, you may set a minimum trust requirement for all points of interest in the "intel sharing" menu and then set a higher trust requirement for individual points of interest. This could be used for example to share your base locations with all friends but stash locations with only a few extra trusted folks

