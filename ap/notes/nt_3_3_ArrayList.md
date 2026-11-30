# ArrayList (unoptimized)

Uses an array internally (instance variable) to keep track of the items in the list. Since an array can't change in size, if something needs to be added an entirely new list needs to be created (with one extra space) and everything copied over to the new array. Similarly when removing something from the list. 

## Advantages
* fast access to any item (anywhere) in the list regardless of how large the list is

## Disadvantages
* very slow when adding / removing something (anywhere) to the list

### Example: expanding the array
```java
// Assumes the array instance variable is called "data"
Type[] new_data = new Type[data.length + 1]; // make the new_data 1 larger
for (int i = 0; i < data.length; i++) {
    new_data[i] = data[i];
}
// new_data has all the original info but with 1 extra space at the end
data = new_data; // make new_data be the data for this list
```