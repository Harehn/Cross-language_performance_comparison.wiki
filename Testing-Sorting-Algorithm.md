# Idea
Instead of providing a fixed input and fixed output to test a function, it is much better and easier(lazier) to test for the properties. Idea taken from [Lazy programmer's guide to testing](https://www.youtube.com/watch?v=IYzDFHx6QPY).

<a name="properties"/> 

# Properties
#### [Same length](#samelength)
#### [Sorting twice](#twice)
#### [Sorting an empty list](#empty)
#### [Order of operation, Map and sorting](#map)
#### [Unit lists](#unit)
#### [Sorted input list](#order)
#### [Inplace sorting](#nochanges)

<a name="samelength"/>

## Length remains the same [&#9166;](#properties)
Steps
- Measure length of array
- Sort
- Measure length of sorted array

<a name="twice"/>

## Sorting twice gives the same result [&#9166;](#properties)
Steps
- Sort array and store result
- Sort the previous result and compare

<a name="empty"/>

## Sorting an empty list gives an empty list [&#9166;](#properties)
Steps
- Sort an empty list. You should obtain an empty list

<a name="map"/>

## Scaling the list by a factor or an increment and sorting gives same if the operations are reversed [&#9166;](#properties)

<a name="unit"/>

## The input and output list are the same [&#9166;](#properties)
- Choose unit arrays like empty lists or lists that have all the same number and it gives the same output

<a name="same"/>

## The output list is in order [&#9166;](#properties)

<a name="nochanges"/>

## If the array is not sorted in place, the initial array needs to be left as it was [&#9166;](#properties)