# For-each loops

## Use an Iterator to go through a collection

This is using Java Generics

```java
Iterator<Type> iteratorName = iterableThing.iteratorMethod(); while (iteratorName.hasNext()) { 
    Type varName = iteratorName.next(); 
    // do something with varName... 
}
``` 

### Example
```java
// Assumes we already have listOfNums
Iterator<Integer> iter = listOfNums.iterator(); 
while (iter.hasNext()) { 
    Integer i = iter.next(); System.out.println(i); 
}
```

## Use a for-each loop to go through a collection

This is much simpler than using an Iterator

```java
for (ContentType variableName : collectionReference) { 
    // do something with each of the items in the collection 
    // anywhere you use variableName here it will refer 
    // to the _current_ value in the collection 
}
``` 

### Example
```java
Integer[] numbers = {1, 2, 3, 4, 5, ...};
for (Integer num : numbers) { 
    System.out.print(num * num + ", "); 
}
```

The collection can be anything that implements the [Iterable](https://docs.oracle.com/javase/7/docs/api/java/lang/Iterable.html) interface which includes arrays and all the Java standard collections (among other things)