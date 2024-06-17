The game clock provides a visual representation of the progression of day & night based on data pulled directly from the server

![image](https://github.com/unreadable-code/rust-engineer/assets/18103838/9323e87e-840f-46bb-a46d-8e6f370a7cb5)

A day and night cycle is depicted as a progress bar along with the real world time that constitutes one cycle
* The current game time is shown along with the time when day and night begins
* Note that on vanilla servers time progresses faster during the night. Though the exact formula is unknown, the program will resync with the sever every 1 real world minute while the data displayed in between is an extrapolation