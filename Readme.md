# Task 1: Sorting out the Avionics Depth Data
**Student:** Ronit Reddy (ID: 2026AAPS0352H)

For this task, I needed to take the readings from `Depth Data.csv` and turn them into a graph. It sounded easy at first, but when I actually looked at the file, I realized a lot of the numbers were messed up and also instead of numbers some had strings .


I realized I couldn't just plot the file directly because the bad data was ruining the graph. There were two main bugs I had to deal with:
1. Sometimes the file had weird text errors instead of actual numbers.
2. Sometimes the depth would randomly shoot up or drop down by a crazy amount. 

To fix this, I set a rule: the depth isn't allowed to jump by more than 55.0 at one time. 

I wrote a loop that reads the data piece by piece. I also made a tracker to always remember the "last good value." Whenever the code finds a text error or a jump bigger than 55, it realizes it's a glitch. Instead of letting the graph spike or crash, it just replaces that glitch with the last good value it saved. 

GRAPH
To make the final graph look cool, I actually separated the data before drawing it. I put all the normal, clean data in one group, and others in other group.

Because they are split up, `matplotlib` let me draw them with totally different colors and shapes. Now, when we look at the graph, the normal path is super clear, but you can also see exactly where the sensor failed and where my code covered it up.
