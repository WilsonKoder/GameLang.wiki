## Tutorial

In this tutorial you will learn how to print to the console in GameLang, how to declare and define variables, and how to create a window. Make sure you have Pygame installed for Python 3.4, or else the compiler won't work for any of these examples.

### Hello, World!

This is one of the most basic applications you can make in any language, a program that prints "Hello, World!" to the console. So lets start off with this one.

`print "Hello, World!`

This is the equivalent of `std::cout << "Hello, World!" << std::endl;`, or `print("Hello, World!")`. All this will do is print `Hello, World!` to the console. To run this program, save it to a file (the preferred extension is .game or .gm) and run this command when you're in the directory of `gamelang.py`:

`python3 gamelang.py fileName.game`

This should run your program. If you get any errors please make sure that your program is exactly the same as what is shown above. GameLang does not support spaces in print statements at the current time.

### Variables

In GL (GameLang), we often need to use a variable, a common thing in programming. To create a declare or define a variable, we use the `is` keyword. Because GL is built on Python, it is dynamically and loosely typed, therefore you can define something that is an integer, and then implicitly convert it to a string. Here's an example of creating a string variable, then printing it out.

    x is "Ello!"
    print x

The is keyword is a replacement for the = character. 

### Creating a Window

Here is the code that we will use to create our window

`start "WindowName!" 800 600`

This line simply creates a window with a resolution of 800 by 600, and sets the caption to "WindowName!", currently spaces aren't supported in strings. Once we have a window we can do some basic drawing using the draw_image command. 