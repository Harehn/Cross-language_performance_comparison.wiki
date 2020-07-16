Partition: make 3 lists, one that is less than the pivot,pivot and a list that is more

join: Combine an output of the signature above into a single list

quicksort:

less, pivot, more = partition(arr)

return join(quicksort(less),pivot, quicksort(more))