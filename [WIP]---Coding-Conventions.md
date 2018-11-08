The goal of this document is to establish some standards and conventions for . The aim is write code for the reader, which might be a colleague or yourself in the future.  

## Naming

CamelCase is preferred and try to be as clear as possible. 


## Hungarian notation
Use this when necessary to make the code readable, but don't overdo it. 
 * Pointer variable: p 
 * Class member: m
 * Function parameter: t


Examples:
 * 'exampleVariable'
 * 'pExamplePointer'
 * 'mClassVariable'

#### Everything at once:

```cpp
class MyClass
{
public:
  MyClass(int t_data)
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


other examples: 
[Microsoft examples](https://docs.microsoft.com/en-us/windows/desktop/stg/coding-style-conventions)
[Wikipedia examples](https://en.wikipedia.org/wiki/Hungarian_notation)


Other prefixes might become useful, but we also want to avoid having variables like pmzqrVariableName