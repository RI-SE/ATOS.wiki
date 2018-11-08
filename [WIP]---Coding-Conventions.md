The goal of this document is to establish some standards and conventions for . The aim is write code that is easy to understand for a reader, which might be a colleague or yourself in the future.  

## Naming

CamelCase is preferred and try to be as clear as possible. 

#### Hungarian notation
Use this when necessary to make the code clear and readable, but don't overdo it. We want to avoid variables like pmzqrVariableName

 * Pointer variable: p 
 * Class member: m
 * Function parameter: t

We might want to add more prefixes in the future as they become relevant. Suggestions are welcome.

#### Used in a sentence:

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
More examples and info: 
* [Microsoft examples](https://docs.microsoft.com/en-us/windows/desktop/stg/coding-style-conventions)
* [Wikipedia examples](https://en.wikipedia.org/wiki/Hungarian_notation)
