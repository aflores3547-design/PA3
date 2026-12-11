1. The []trap. indexOf uses count and at. Say someone changed it to return index [name];. What would your program do when a user types a name that is not in the network? Be specific about what happens to index.

Using index[name] would add a missing name to the map with a default value of 0. This creates a fake entry instead of reporting that the name does not exist.


2. Two shortest paths. Kai and Nia have two different shortest paths in the sample network. Which one does your program print? Explain why, using what you know about addEdge and BFS.

BFS prints the first shortest path it finds. The order of the neighbors affects which path is printed.


3. BFS or DFS. Why does degrees of separation use BFS and not DFS? Describe a network where DFS would print a longer path.

BFS finds the shortest path because it checks closer people first. DFS could follow a long chain before finding a shorter connection.


4. Big O. With V people and E friendships, what is the Big O of one call to degreesOfSeparation? Your load looks up two names in index for every FRIENDS line. With P people and F friend ships, what is the Big O of load on average? What would it be if every name landed in the same bucket?

One call to degrees of separation takes O(V + E). Loading takes O(P + F). If every name lands in the same hash bucket, it can take O(P^2 + PF).


5. Double pointers. adj is a Node<int>**. In PA2, choices the same about them, and what is different? Why is adj was a Scene<T>**. What is sized to capacity number of friendships?

Both adj and choices are arrays of pointers. choices points to scenes, while adj points to linked lists of neighbors. adj is sized by the number of vertices because each vertex needs its own list.


6. Your network. Describe your network in two or three sentences. Run all three questions on it. What did the program tell you that you did not expect?

My network has 16 people split into two friend groups. The program showed 8 degrees between Bob and Alex, suggested Sam as a friend for Bob, and found two separate groups. I didn't expect the network to be disconnected.


7. Hash Report

Sample Network:
Names: 17
Buckets: 29
Load factor: 0.586207
Bucket 2: ## Dani Ivan
Bucket 5: ## Ben Eli
Bucket 6: # Gus
Bucket 7: # Omar
Bucket 11: # Kai
Bucket 15: ## Hana Priya
Bucket 16: ### Fatima Jade Nia
Bucket 17: ## Ava Milo
Bucket 21: # Luz
Bucket 26: # Cruz
Bucket 27: # Quinn
Longest chain: 3

My Network:
Names: 16
Buckets: 29
Load factor: 0.551724
Bucket 0: # Joe
Bucket 1: # Mike
Bucket 2: # Alex
Bucket 3: # Matt
Bucket 5: # John
Bucket 8: # Dave
Bucket 10: # Mark
Bucket 11: ## Sam Rob
Bucket 16: ## Dan Nick
Bucket 17: ## Bob Luke
Bucket 22: ## Tim Steve
Bucket 23: # Chris
Longest chain: 2

The hash table started with 29 buckets and a load factor of 1.