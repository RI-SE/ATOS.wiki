# Files
To document a complete file use the keyword `\file` within the specified file. This can be placed anywhere within the file, but it is recommended that the user puts the file at the very top of the file, such that the one reading the code can find it quickly.

Bellow follows an example of how to document the file `test.h`.

~~~c
/*! \file This is a testfile to demonstrate the documentation of the entire test.h file.
 * Here you can but a short description of what the file does and how it could be used. Try to put this 
 * documentation in the header file.
 */
~~~

# ENUM
~~~c
enum TEST_ENUM
{
    TEST_OK = 0, /*!< Test ok */
    TEST_NOK     /*!< Test not ok */
};
~~~
# Global Variables and Defines
~~~c
#define TEST_DEFINE 1024 /*!< Information about what the define does. */
int testGloabalVariable /*!< Information about the global variable */
~~~
# Functions
~~~c
/*!
 * \brief foo short explanation of the function and what it does.
 * \param x the explanation of the input variable.
 * \return the returnable information
 */
int foo(int x);
~~~
[Documentation Source](http://www.doxygen.nl/manual/docblocks.html)