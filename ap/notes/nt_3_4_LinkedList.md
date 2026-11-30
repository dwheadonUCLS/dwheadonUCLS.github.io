# LinkedList (unoptimized)

Requires a separate class LinkListItem which stores an item *and* a link to the next item in the list

Only tracks the first item (head) of the list. Since every item has a link to the next item, you can traverse the list by starting at the head and going to the next and then the next...

## Advantages

* It is very fast to add / remove something at the beginning of the list (a very common operation) since no resize is needed (unlike the ArrayList)

## Disadvantages

* It is much slower than ArrayList to get a value (unless it's at the beginning) since to get the item you have to go through all the items before it (starting with the head) which could be significant for very large lists.
* In the extreme you have to go through all the items in the list as when you are determining the size of the list
* Externally going through the list (using index values) is also very slow because for every subsequent index you have to go all the way back to the beginning to get to the place where you just were. 

### Example: going through the whole list
```java
// assumes the first item is stored in an instance variable called "head"
LinkedListItem current = head; // start at the beginning
while (current != null) {
    Type currentValue = current.getData();
    // do something with the currentValue...
    current = current.getNext();
}
// At this point current will be null (because otherwise the while loop wouldn't have ended)
```