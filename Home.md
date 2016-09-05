Welcome to the Real-Time-Lab-2 wiki!

This is the second lab of the course.In this lab implementation, i've created a simple spark program in scala to count the number of characters. As stated in the problem, we have to create at least **2 transformations and 2 actions**.

For this lab, i've read the textfile and created an RDD. I then used **flatmap** (a transformation) to split the content in the RDD to characters.Then i used another transformation,**filter**, to filter out all the non characters using the Regex. After this , i used series of 2 transformations flatmap, that converts all the characters into lowercase and map, to map the value. Then i used couple of actions, count and countByKey() where count gives the total count of the letters used in the textfile and countbykey gives a collections of key/value pairs, where the key is the character and value is the count. Once it is all done, i looped into the key/value pair to show the final result which is stored in a file "output.txt".

The image below gives the rough idea of map reduce implementation of this project.
![](https://s21.postimg.org/52y36hcav/Selection_084.png)