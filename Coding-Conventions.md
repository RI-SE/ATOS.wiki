# C/C++ Coding Conventions

The goal of this document is to establish some standards and conventions for writing C and C++ code. 

In general the aim is write code that is easy to understand for a reader, which might be a colleague or yourself in the future. Above all else try to write so that the code is understandable in the future for someone not directly involved?"

## Naming

Try to be as clear as possible, functions should make clear what it does and variables, classes and structs should be clear what they are. When using long names CamelCase is preferred. 
```cpp
int totalSum = 0;
int lapCounterRuralRoad;
```
When part of a class or struct the variable name can be kept short (see Rectangle class and product struct). 

Classes should start with uppercase and stucts generally with lowercase. Variables always with lowercase. 

```cpp
class Rectangle 
{
    int width, height;
    public:
    void set_values (int,int);
    int area (void);
} rect;
```

```cpp
struct product 
{
    int weight;
    double price;
} ;
```

#### Prefixes and Suffixes

Try to include unit names when applicable to make it easy to read and spot conversion misstakes. 

```cpp
int deltaTimeMs;
int totalCarWeightKg;
```

#### Hungarian notation
Use this when necessary to make the code clear and readable, but don't overdo it. We want to avoid variables like pmzqrVariableName

 * Pointer variable: p 
 * Class member: m
 * Function parameter: t

We might want to add more prefixes in the future as they become relevant. Suggestions are welcome. 
* [Wikipedia examples on hungarian notation](https://en.wikipedia.org/wiki/Hungarian_notation)


## Indentation and brackets
Use tabs when entering a new block of code and put brackets on new lines. Always use brackets even if there is only a single statement. This provides a more consistent look and makes it more explicit for the reader.   

#### Used in a sentence with C++:

```cpp
class ExampleClass
{
    public:
    ExampleClass(int t_data)
      : m_data(t_data)
    {
    }
  
    int getData() const
    {
      return m_data;
    }
  
private:
    int m_data;
};
```

#### Used in a sentence with C:

```C
#include <stdio.h>

int main(void)
{
    int revenue = 80;               
    int cost = 50;

    int returnOnInvestment;                       

    returnOnInvestment = (100 * (revenue - cost)) / cost;

    if (roi >= 0) 
    {                
        printf ("%d\n", returnOnInvestment );
    }

    return 0;
}
```

## No magic numbers

A magic number is a number used in source code which is called magic because no-one has a clue what it means including the author after lets say three months. Instead use syntax like this:

```C
#define HEARTBEAT_TIME_MS 10
```
or enums or variable with a clear name.


## More examples and info: 
* [Microsoft examples](https://docs.microsoft.com/en-us/windows/desktop/stg/coding-style-conventions)

