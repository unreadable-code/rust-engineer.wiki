Triangulation is a bit of practical geometry, using the known position of two points to infer that of a third

1. When boom is heard, point your noggin in the direction from which it came and read its cardinal angle from the top of your in game HUD</li>
2. Type in team chat "boom ANGLE" (eg: "boom 129")</li>
3. The program will check the team's exact coordinates at the time the messages are received, run its algorithm, and to produce an estimation of where it came from

![image](https://github.com/unreadable-code/rust-engineer/assets/18103838/ece84d58-26da-45d4-87d7-e3b813427cdd)

IMPORTANT: triangulation is not magic. The algorithm's accuracy is contingent on where the samples are in relation to the source. The most accurate results are produced from samples collected from opposite sides of the explosion. Thus it follows, the closer the reports are to each other the less accurate the result