# Part 01:Welcome - Module 01:Orientation
## Lesson 01:Welcome to the C++ Developer Nanodegree Program    
### Concept 01:Intro     
### Concept 02:Prerequisites      
### Concept 03:Courses
### Concept 04:Projects
### Concept 05:David Silver
### Concept 06:Stephen Welch
### Concept 07:Andreas Haja    
### Concept 08:Bjarne Stroustrup
### Concept 09:Reviews  
### Concept 10:Knowledge   
### Concept 11:Student Hub    

## Lesson 02:Introduction to C++  
### Concept 01:C++
### Concept 02:C++ History
### Concept 03:C++ Today
### Concept 04:Modern C++
### Concept 05:C++ Core Guidelines
### Concept 06:Standard Library
Guideline SL.1: Use libraries wherever possible.       
Guideline SL.2: Prefer the standard library to other libraries.     
### Concept 07:Compilation
### Concept 08:Build Tools
### Concept 09:Installation
1. MinGW: g++, gdb, make         
2. Visual Studio Code          
3. VSCode C/C++ Extension           
4. clang-format       
### Concept 10:Editors
```c++
***

#include <iostream>

int main() {
  std::cout << "Hello World!\n";
}
```
### Concept 11:Style
### Concept 12:Debugging
```c++
#include <iostream>
#include <string>
#include <vector>

int main() { 
  std::vector<std::string> brothers{"David", "Ethan", "Adam"};
  for (std::string const& brother : brothers) {
    std::cout << "Hello " << brother << "!\n"; 
  }
}
```
 
## Lesson 03:Workspaces
### Concept 01: Introduction to Workspaces
### Concept 02: Notebook Workspaces
### Concept 03: Terminal Workspaces
### Concept 04: Desktop Workspaces
### Concept 05: Submitting Projects
### Concept 06: Resetting and Refreshing Workspaces

# Part 01:Welcome - Module 02:Career Support
## Lession 01: Get Help with Your Account       
### Concept 01: FAQ
### Concept 02: Support

## Lession 02: Knowledge, Community, and Careers
### Concept 01: Getting Help
### Concept 02: Knowledge
### Concept 03: Student Hub
### Concept 04: Community Initiatives
### Concept 05: Career Services

# Part 02:Foundations - Module 01:Foundations
## Lesson 01: Welcome
### Concept 01: Welcome!
### Bjarne Talks About the C++ Language
### Bjarne on How to Learn C++
### The Core Guidelines

## Lesson 02: Introduction to the C++ Language
### Concept 01: Intro
### Concept 02: CODE: Write and Run Your First C++ Program
```c++
int main() {
    
}
```
```c++
g++ main.cpp
./a.exe
```
### Concept 03: Compiled Languages vs Scripted Languages
### Concept 04: C++ Output and Language Basics
```c++
#include <iostream>
using std::cout;

int main() {
    cout << "Hello!" << "\n";
}
```
### Concept 05: CODE: Send Output to the Console
### Concept 06: How to Store Data
### Concept 07: Bjarne Introduces C++ Types
### Concept 08: Primitive Variable Types
```c++
#include <iostream>
#include <string>
using std::cout;

int main() {
    int a = 9;
    std::string b;
    b = "Here is a string";
    cout << a << "\n";
    cout << b << "\n";
}
```
### Concept 09: What is a Vector?
### Concept 10: C++ Vectors
```c++
#include <iostream>
#include <vector>
using std::cout;
using std::vector;

int main() {
    vector<int> v1{0,1,2};
    vector<int> v2 = {3,4,5};
    vector<int> v3;
    v3 = {6,7,8};
    cout << "1d initial ok"<<"\n";
    cout << v1[2] << "\n";
    cout << v2[0] << "\n";
    cout << v3[1] << "\n";

    vector<vector<int>> v2d {{1,2},{7,8}};
    cout << "2d initial ok"<<"\n";
    cout << v2d[1][1] << "\n";
}
```
### Concept 11: C++ Comments
```c++
// You can use two forward slashes for single line comments.
/*
For longer comments,
you can enclose the text with an opening slash-star and closing star-slash.
*/
```
### Concept 12: Using Auto
```c++
#include <iostream>
#include <vector>
using std::vector;
using std::cout;

int main() {
    auto i = 5;
    auto v_6 = {1, 2, 3, 7, 8, 9};
    cout << "Variables declared and initialized without explicitly stating type!" << "\n";

    for (auto i:v_6) {
        cout << i << " ";
    }
    cout << "\n";
}
```
### Concept 13: CODE: Store a Grid in Your Program        
```c++
#include <iostream>
#include <vector>
using std::cout;
using std::vector;

int main() {
    vector<vector<int>> board {
        {0, 1, 0, 0, 0, 0},
        {0, 1, 0, 0, 0, 0},
        {0, 1, 0, 0, 0, 0},
        {0, 1, 0, 0, 0, 0},
        {0, 0, 0, 0, 1, 0}
    };
}
```
### Concept 14: Getting Ready for Printing                  
### Concept 15: Working with Vectors            
```c++
#include <iostream>
#include <vector>
using std::vector;
using std::cout;

int main() {
    vector<int> a = {0, 1, 2, 3, 4};
    cout << a[0];
    cout << a[1];
    cout << a[2];
    cout << "\n";
    cout << a.size() << "\n";

    vector<vector<int>> b = {
        {1, 1, 2, 3},
        {2, 1, 2, 3},
        {3, 1, 2, 3}
    };
    cout << b[2][1];
    cout << "\n";
    cout << b.size() << "x" << b[0].size() << "\n";
}
```
### Concept 16: For Loops
```c++
#include <iostream>
#include <vector>
using std::cout;
using std::vector;

int main() {
    for (int i=0; i < 5; i++) {
        cout << i << "\n";
    }

    auto i = 1;
    auto c = i++;
    cout << "Post-increment example:" << "\n";
    cout << "The value of c is: " << c << "\n";
    cout << "The value of i is: " << i << "\n";
    cout << "\n";

    i = 1;
    c = ++i;
    cout << "Pre-increment example:" << "\n";
    cout << "The value of c is: " << c << "\n";
    cout << "The value of i is: " << i << "\n";
    cout << "\n";

    i--;
    cout << "Decrement example:" << "\n";
    cout << "The value of i is: " << i << "\n";

    vector<int> a {1, 2, 3, 4, 5};
    for (int i: a) {
        cout << i << "\n";
    }
}
```
### Concept 17: Functions      
```c++
#include <iostream>
#include <string>
using std::cout;
using std::string;

void PrintStrings(string a, string b) {
    cout << a << " " << b << "\n";
}

int main() {
    string s1 = "C++ is";
    string s2 = "super awesome.";
    PrintStrings(s1, s2);
}
```
```c++
#include <iostream>
using std::cout;

int AdditionFunction(int i, int j) {
    return i + j;
}

int main() {
    auto d = 3;
    auto f = 7;
    cout << AdditionFunction(d, f) << "\n";
}
```
```c++
#include <iostream>
#include <vector>
using std::cout;
using std::vector;

int AdditionFunction(vector<int> v) {
    int sum = 0;
    for (int num: v) {
        sum += num;
    }
    return sum;
}

int main() {
    vector<int> v {1, 2, 3};
    cout << AdditionFunction(v) << "\n";
}
```
### Concept 18: CODE: Print the Board          
```c++
#include <iostream>
#include <vector>
using std::cout;
using std::vector;

void PrintBoard(vector<vector<int>> board) {
    int row = board.size();
    int col = board[0].size();
    
    for(int i=0; i < row; i++) {
        for(int j=0; j < col; j++) {
            cout << board[i][j];
        }
        cout << "\n";
    }
}

int main() {
    vector<vector<int>> board{
        {0, 1, 0, 0, 0, 0},
        {0, 1, 0, 0, 0, 0},
        {0, 1, 0, 0, 0, 0},
        {0, 1, 0, 0, 0, 0},
        {0, 0, 0, 0, 1, 0}
    };
    PrintBoard(board);
}
```
### Concept 19: If Statements and While Loops
```c++
#include <iostream>
using std::cout;

int main() {
    bool a = true;
    if (a) {
        cout << "Hooray! You made it into the if statement!" << "\n";
    }
}
```
```c++
#include <iostream>
using std::cout;

int main() {
    auto i = 0;
    while (i < 5) {
        cout << i << "\n";
        i++;
    }
}
```
```c++
#include <iostream>
using std::cout;

int main() {
    int i = 1;
    while (i <= 10) {
        if (i % 2 == 0) {
            cout << i << "\n";
        }
        i++;
    }
}
```
### Concept 20: Reading from a File
```c++
#include <iostream>
#include <string>
#include <fstream>

void file_open_testing() {
    std::fstream my_file;
    my_file.open("files/1.board");
    if (my_file) {
        std::cout << "we have this file" << "\n";
    }
    else {
        std::cout << "we DON'T have this file" << "\n";
    }
}

void reading_data_from_stream() {
    std::fstream my_file("files/1.board");
    if(my_file) {
        std::cout << "The file stream has been created!" << "\n";
        std::string line;
        while (getline(my_file, line)) {
            std::cout << line << "\n";
        }
    }
}

int main() {
    file_open_testing();
    reading_data_from_stream();
}
```
### Concept 21: CODE: Read the Board from a File     
```c++
#include <iostream>
#include <string>
#include <vector>
using std::cout;
using std::string;
using std::vector;

#include <fstream>
using std::fstream;

void ReadBoardFile(string file_path) {
    fstream board_file(file_path);
    if(board_file) {
        string line;
        while(getline(board_file,line)) {
            cout << line << "\n";
        }
    }
    else {
        cout << "no such file " << file_path << "\n";
    }
}

int main() {
    string file_path = "files/1.board";
    ReadBoardFile(file_path);
}
```
### Concept 22: Processing Strings  

### Concept 23:
### Concept 24:
### Concept 25:
### Concept 26:
### Concept 27:
### Concept 28:
### Concept 29:

## Lesson 03: A* Search   

## Lesson 04: Writing Multifile Programs

## Lesson 05: Build an OpenStreetMap Route Planner

## Lesson 06: Course Outro

# Part 03:Object-Oriented Programming - Module 01:Object-Oriented Programming

# Part 04:Memory Management - Module 01:Memory Management

# Part 05:Concurrency - Module 01:Concurrency

# Part 06:Career Services - Module 01:Career Services

# Part 07:Capstone - Module 01:Capstone

***

***

***

***

***

***

***

***

***

***

***

***

***

***

***

***

***

***

***

***

***

***

***

***

***

***

***

***

***

***

***

***

***

***

***

***

***

***

***

***

***

***

***

***

***

***

***

***

***

***

***

***

***

***

***

***

***

***

***

***

***

***

***

***

***

***

***

***

***

***

***

***

***

***

***

***

***

***

***

***

***

***

***

***

***

***

***

***

***

***

***

***

***

***

***

***

***

***

***

***

***

***

***
