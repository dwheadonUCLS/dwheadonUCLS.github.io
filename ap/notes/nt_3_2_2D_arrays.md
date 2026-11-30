# 2D Arrays

## Create a 2-Dimensional array

This assumes row-dominant numbering which is the most common

```java
ContentType[][] arrayName = new ContentType[numRows][numColumns];
``` 

### Example
```java
int[][] matrix = new int[100][50];
```

## Create a 2D array literal

Line breaks and spaces aren't necessary but are useful to better visualize it. The syntax really only allows you to visualize it in row-dominant orientation.

```java
{ 
    {r0c0, r0c1, r0c2, etc}, 
    {r1c0, r1c1, r1c2, etc}, 
    {r2c0, r2c1, r2c2, etc} 
}
``` 

### Example
```java
int[][] multiples = { 
    {1, 2, 3, 4, 5, 6}, 
    {2, 4, 6, 8, 10, 12}, 
    {3, 6, 9, 12, 15, 18}, 
};
```

## Refer to values in a 2D array

This assumes row-dominant numbering which is the most common

```java
arrayName[rowIndex][columnIndex]
``` 

### Example
```java
matrix[10][5]
```

Can be used to get a value from the array or set a value in an array

## Get the dimensions of a 2D array

This assumes row-dominant numbering which is the most common

```java
arrayName.length // num rows 
arrayName[0].length // num columns
``` 

### Example
```java
matrix.length // num rows 
matrix[0].length // num columns
```

Using the first row to determine how wide the array is assumes that the array is not jagged, but this is normally the case.

