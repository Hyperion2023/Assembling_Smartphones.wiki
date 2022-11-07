7/11/2022

Analyzing problem
- First notable thing is that there are more mounting points than arms
- The total number of arms is the number of concurrently deployable robots. These arms can extend indefinitely in the whole working area.  

First possible solution: 
We could define a metric based on task overall reward and total distance and rank the tasks in that way.
if tasks are not overlapping go with greedy approach. Else plan a strategy to get best result.


Further improvements:
deploy tasks with the least number possible of wait
find best starting config.
find a way to perform tasks concurrently in a non blocking way.
