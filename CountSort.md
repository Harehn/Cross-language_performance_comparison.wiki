## Introduction
1. Make a count array of the entire range of possible values
1. Count the values in the list and update the count array accordingly
1. Modify the array such that arr[i] = count[i] + arr[i-1] (Like a cummulative graph)
1. _Output_
     1. For each value in the list, find the corresponding count. 
     1. This is the position of the value in the sorted array.
     1. Decrement the corresponding count by 1.