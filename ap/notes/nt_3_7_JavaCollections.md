# Java Standard Collections

## Create collections with different types of contents using generics

```java
Interface<ContentType> collectionName = new CollectionType<ContentType>();
``` 

### Example
```java
List<Integer> numbers = new ArrayList<Integer>();
```

All the different available collections can be found in [java.util](https://docs.oracle.com/javase/8/docs/api/java/util/Collection.html) (see the set of "implementing classes")

You can use the `CollectionType` on both sides but using the generic `Interface` allows you to easily swap in a different `CollectionType` that implements that same `Interface`.

Note: `ContentType` **CANNOT** be a primitive data type (boolean, int, double) but there are class equivalents for each of them (Boolean, Integer, Double) precisely for this purpose.

