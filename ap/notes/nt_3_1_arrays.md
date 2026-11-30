# Arrays

## Declare a variable to refer to an array

```java
ContentType[] arrayName;
```

### Example
```java
int[] nums;
````

ContentType can be a primitive data type or a _type of Object_

## Create an array literal

Must be assigned to a _new_ array variable as in the example. You cannot use an array literal to reassign to an existing variable.

```java
{value0, value1, value2, etc}
``` 

### Example
```java
int[] primes = {1, 3, 5, 7, 11, 13}; 
// The following line will fail 
primes = {1, 3, 5, 7, 11, 13, 17};
```

## Get the size of an array

```java
arrayVariable.length
``` 

### Example
```java
primes.length
```

By itself, this doesn't do anything. It's just a value that you can use in another statement.

## Create an "empty" array (with default values)

Usually assigned to a variable as in the example

```java
new ContentType[size]
``` 

### Example
```java
int[] nums = new int[100];
```

## Get the value of an element in an array

By itself, this doesn't do anything. It's just a value that you can use in another statement.

```java
arrayName[index]
``` 

### Example
```java
nums[0] // First value 
nums[nums.length - 1] // Last value
```

Indecies are zero-based and negative indecies are **NOT** alllowed (unlike in Python)

If the index used is bigger than the size of the array, you will get an ArrayIndexOutOfBoundsException

## Set the value of an element in an array

```java
arrayName[index] = newValue;
``` 

### Example
```java
nums[3] = 10;
```

Note: if the index used is bigger than the size of the array, you will get an ArrayIndexOutOfBoundsException

