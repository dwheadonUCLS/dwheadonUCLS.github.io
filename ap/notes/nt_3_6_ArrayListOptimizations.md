# ArrayList Optimizations

Creates extra empty (null) spaces at the end of the list that can be filled in later when expansion is needed. This way the expensive operation that involves creating a larger array and copying over all the items won't have to happen as often. 

## Advantages

* if expanding with 10 spaces (as opposed to 1) you will get about 10x speedup (on average) when adding to the end of the list
* if expanding exponentially (doubling the size each time) it will amoritize to near constant time when adding to the end of the list
* removing from the end is now trivial as we just set the value to null and it becomes part of the expansion spots. 

## Disadvantages

* Have to manually throw an IndexOutOfBoundsException when the user tries to access a position beyond the last item in the list (since they may actually be valid array positions)
* toString can't use Arrays.toString anymore because it will show all the empty places which aren't really part of the list so now it has to be done manually
* Have to keep track of extra empty spots at the end so that the add operations can take advantage of them
* May still have to do significant shifting when removing items (especially for items towards the beginning of the list)
