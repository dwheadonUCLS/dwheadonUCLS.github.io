# LinkedList Optimizations

1. The simplest optimization is just tracking the size (increase on add / decrease on remove) so that you don't have to go through the whole list to determine the number of items.
1. In addition to tracking the head, we also track the tail (end) of the list: that way adding to / removing from the end of the list (very common operations) can also be very fast. 
1. In addition to the head and tail, we also track the "current" item (the last item accesssed by the user). This way if someone is going through the list using indecies (e.g. regular for loop) getting the i+1 value is as simple as getting the item after the current. 

## Advantages

* trivial to get the size
* very fast adding to both ends
* very fast to go through the list sequentially
    * going through backwards is still problematic but that is solved with DoublyLinkedLists

## Disadvantages

* Getting values is still significanly slower when compared to ArrayList
* Removing from the end is still slow (this is solved by DoublyLinkedLists)
* Requires extra logic to handle complicated edge cases
    * when the head / tail are the same thing (1-item list)
    * when adding / removing the last item (tail has to change)