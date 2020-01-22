# C/C++ Coding Conventions

The goal of this document is to establish some standards and conventions for writing C and C++ code. 

In general the aim is write code that is easy to understand for a reader, which might be a colleague or yourself in the future. Above all else try to write so that the code is understandable in the future for someone not directly involved.

## Encapsulation
TODO: split code into functions/methods/classes

## Indentation
By default a tab stop is 4 spaces, it is up to you if you want to press space 4 times or tab once.

Two examples:

```cpp
class ExampleClass {

    public:
        ExampleClass(int t_data)
        : m_data(t_data) {
        }
  
        int getData() const {
            return m_data;
        }
  
    private:
        int m_data;
};
```

```C
#include <stdio.h>

int main(void) {

        int revenue = 80;               
        int cost = 50;

        int returnOnInvestment;                       

        returnOnInvestment = (100 * (revenue - cost)) / cost;

        if (roi >= 0) {                
            printf ("%d\n", returnOnInvestment );
        }

        return 0;
}
```

## Brackets
Put brackets on the same line as the statement.
```cpp
if ( goingToCrash() ) {
        doNot();
}
```

The closing bracket is  alone on the closing line. The same rules apply for the else and else if statements.

```cpp
if ( goingToCrash() ) {
	..
}
else if ( maybeGoingToCrash() ) {
	...
}
else {
	....
}
```
Loops should follow the same indentation rules e.g.
```cpp
for (int i = 0; i < LOOP_MAX; ++i) {
    doSomethingRepeatedly();
}

while ( hasNotCrashed() ) {
    dontCrash();
}

do {
    something();
}
while ( hasNotCrashed() );
```
Switch statements should not indent the case labels and otherwise follow the same rules as above e.g.
```cpp
switch ( anEnumeratedValue ) {
case VALUE_1:
    ...
case VALUE_2:
    ...
default:
    ...
}
```


## Naming
In general, try to be as clear as possible - when it comes to style, your code should be readable above all else. If it is visually difficult to read your code the reader will subconsciously skip sections of code which are hard to take in, making the task of understanding what goes on inefficient.

### Functions
A function should make clear what it does. A general rule of thumb is to use one verb and one noun:

```cpp
pen.getNumberOfCats();
pen.feedCat(string catName);
```

An exception is if the class you are using is a noun already and the method makes it clear what is done:
```cpp
cat.feed();
```

### Variables
Variables, classes and structs should be named so it is clear what they represent and are intended for.
```cpp
char buffer[]; // Bad
char tcpReceiveBuffer[]; // Good
```
Chances are if you have divided your code into appropriate functions/methods that the variable names can be kept short. If you find yourself having to use longer names to pin down the variable's intended use consider bringing sections of the code into a function where the context will make a shorter variable name usable.
```cpp
// Bad
int main() {
   char userControlTCPReceiveBuffer[];
}
```
```cpp
// Good
int receiveFromUserControl(...) {
   char tcpReceiveBuffer[];
}
```

Pluralise variable names which represent several things:
```cpp
List<Cat> cats;
```

Using camelCase is mandatory for variable names. 
If you use a loop counter, it is acceptable to call it "i" or something similar. There is often little chance of it being misunderstood. 

Classes should start with upper case, while instances of that class should start with a lower case letter. Variables always with lower case while const or constexpr variables should start with an upper case letter. 

When a variable is part of a class or struct the variable name can be kept short (see Rectangle class and product struct). The same goes for variables local to a function.

```cpp
class Rectangle {
    int width, height;
    public:
    void set_values (int,int);
    int area (void);
} rect;
```

```cpp
struct product {
    int weight;
    double price;
} ;
```

#### Prefixes and Suffixes

Include units when applicable to make it easy to read and spot conversion mistakes. Separate them with an underscore and use proper prefix capitalization (even though deltaTimeMs would adhere to the camelCase standard it also means the unit is in Mega-seconds). 

```cpp
int deltaTime_ms;
int totalCarWeight_kg;
```

## h files
In general every .c files should have an associated .h file. Headers should have header guards and include everything necessary for it to work and nothing more.

```C
#ifndef __file_H
#define __file_H
...
#endif // __file_H
```

## Miscellaneous

A magic number is a number used in source code which is called magic because no-one has a clue what it means including, after three months, the author. Instead use defines or enums in a syntax like this:

```C
#define HEARTBEAT_TIME_MS 10
```
Or variable with a clear name.



## More examples and info: 
* [Microsoft examples](https://docs.microsoft.com/en-us/windows/desktop/stg/coding-style-conventions)

