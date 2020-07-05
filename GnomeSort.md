## Algorithm
1. If at start, go forward, index from 0 to 1
1. If current and previous elements are in order(arr[i]>=arr[i-1]), go forward
    1. else: swap elements and go back
1. If end of array, stop
    1. else: go to 1

## Pseudocode
`let i = 0`

`let reachedEnd = False`

`while (not reachedEnd)`

_If at beginning, forward_

`if (i == 0) i+=1`

_If order, forward, else, swap and go back_

`if (arr[i]>=arr[i-1]) i+=1`

`else swap(arr[i], arr[i-1])`

`i-=1`

_If at the end, stop_

`if (i == len-1) reachedEnd = True`