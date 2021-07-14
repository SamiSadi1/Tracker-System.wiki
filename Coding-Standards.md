# Coding Standards: (Java)
### Naming Conventions:

### Variable Name:
Variable name should be in **“lowecase or camelcase”**. We will use lowercase for single word variables and camelcase for multiple word variables. "camelCase" is a naming convention in which the first letter of each word in a compound word is capitalized, except for the first word. 
##### Example: 
```Java
numberOfUsers
firstName
```
For boolean type variable, we will start the variable name with “is/has/have”. (If it is not necessary, we may use general naming convention).<br/>
Examples:
```Java
boolean isPrime = true;
```
### Final Variables and Constant Name:
Constants will be written in all capital letters. For multiple words we will use underscores between them.<br/>
#### Example:
```Java
final double PI = 3.141592653589793;
```

### Method Name:
Method name should be in **“camelcase”**.  <br/>
#### Example: 
```Java
public static void printName(String username){ 
    System.out.println("The name of the use is " + username); 
}
```
### Package Names:
Package names are all lower-case, multiple words concatenated together, without hypens or underscores: com.raywenderlich.funkywidget <br/>

### Indentation:
We will use 4 spaces per indentation level.
#### Example:
```Java
if (number % 2==0){ 
    System.out.println("It is an even number."); 
} 
```
### Class And Interface Name:
 Class names should normally use the **Pascal Casing** convention.(First letter of every word will be capitalized.)<br/>
#### Example:
```Java
public class MyClass{
    private double radius=0.0;

    public void setRadius(double r){
        radius = r;
    }

    public double getRadius(){
        return radius;
    }
} 
```


