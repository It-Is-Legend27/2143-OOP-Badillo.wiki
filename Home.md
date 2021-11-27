## A05

- Name: Angel Badillo
- Date: 26 Nov 2021
- Class: 2143 OOP

## Definitions

#### Abstraction
> Abstraction is the concept of only providing the most prominent, defining data or attributes to users, but not revealing the implementation or the information not necessary to the users. A good way to think of it is that the average person knows that a light switch, when flipped to the ON position, will provide power to a lamp, light bulb, etc. but would not know exactly how the whole circuit is wired. To use properly wired lamp, all a user needs is to have access to the light switch, and how to flip it.
>
><img src="https://image.slidesharecdn.com/tiny-house-design-and-construction-guide-sample-150404185316-conversion-gate01/95/tiny-housedesignandconstructionguidesample-12-638.jpg?cb=1428173639" width=250>
>
> Text source: https://www.geeksforgeeks.org/abstraction-in-c/#:~:text=Abstraction%20in%20C%2B%2B.%20Data%20abstraction%20is%20one%20of,displaying%20only%20essential%20information%20and%20hiding%20the%20details.
> 
> Image source: https://image.slidesharecdn.com/tiny-house-design-and-construction-guide-sample-150404185316-conversion-gate01/95/tiny-housedesignandconstructionguidesample-12-638.jpg?cb=1428173639

```c++
class Lamp
{
private:
/* code */
public:
/* other methods */
    void on() {/* code */}
    void off() {/* code */}
};

/* When a user calls Lamp::on or Lamp::off on an object of type Lamp, the user does not need to know how it is coded,
   the user simply needs to know what it does overall. */
```

#### Attributes / Properties
> Attributes, in C++ 11 and onward, are meant to "annotate C++ constructs" (E.g. classes, structs, functions, variables, etc.) with more constraints or information. The compiler uses the additional information or contstraints to send out helpful messages, such as warning messages to ensure the constructs are being used correctly. In Object-Oriented Programming, the terms "attributes" and "properties" refer to the data pertaining to a class or structure (I.e data members, class variables, instance variables) that are operated on by methods (functions) in said class or structure.
>
><img src="https://study.com/cimages/multimages/16/9679ceaf-0c2a-4209-8ed5-4b107ab1c634_class.png" width=250>

> Sources:
>  
> https://docs.microsoft.com/en-us/cpp/cpp/attributes?view=msvc-170
> 
> https://www.tutorialspoint.com/What-is-object-oriented-programming-OOP
> 
> https://study.com/cimages/multimages/16/9679ceaf-0c2a-4209-8ed5-4b107ab1c634_class.png
```c++
class Car
{
protected:
    /* Attributes / Properties of Car class */
    string vin;
    string make;
    string model;
    int year;
public:
    /* Methods of Car Class */
    Car();
    ~Car();
    void setVIN(string vin);
    void setMake(string make);
    void setModel(string model);
    void setYear(int year);
    string getVIN();
    string getMake();
    string getModel();
    int getYear();
    
};
```

#### Class
> A class is a data type that encapsulates data and the functions *(methods)* that manipulate them, together. Classes have access levels *(e.g: private, protected, public)* that can limit what can be accessed and manipulated outside of the class.
>
><img src="https://ds055uzetaobb.cloudfront.net/image_optimizer/722c82aff075a14313be7fa7463f7fedad151a0a.png" width=250>
>
> Text source: https://docs.microsoft.com/en-us/cpp/cpp/classes-and-structs-cpp?view=msvc-170
> 
> Image source: https://ds055uzetaobb.cloudfront.net/image_optimizer/722c82aff075a14313be7fa7463f7fedad151a0a.png
```c++
#include <iostream>
#include <string>
using namespace std;

class Car
{
private:
    string vin;
    string make;
    string model;
public:
    Car(string vin, string model, string make);
    string getVIN();
    string getMake();
    string getModel();
    void setVIN(string vin);
    void setMake(string make);
    void setModel(string model);
};

int main()
{
    Car sportsCar("4DoorsMoreChores", "Challenger", "Dodge");
    sportsCar.setVIN("4DoorsMoreScores");  // Modifies sportsCar.vin
    cout << sportsCar.getVIN();            // Output: 4DoorsMoreScores
    Car momCar("37DSAGD237", "Mustang", "Ford");
    string momCarBrand = momCar.getMake(); // Sets momCarBrand to momCar.make, "Ford"
}
```

#### Class Variable
> Define
>
><img src="https://ds055uzetaobb.cloudfront.net/image_optimizer/722c82aff075a14313be7fa7463f7fedad151a0a.png" width=250>

#### Composition
> Composition is the idea of
> 
><img src="" width=250>

#### Constructor
> Define
> 
><img src="" width=250>

#### Encapsulation
> Encapsulation is the wrapping of the functions that operate on a set of data with the aforementioned data in a single component (such as a class or structure). Encapsulation is meant to conceal implementation and hide an objects data by limiting access to it to member's of it's class or structure. In other words, often an objects data will not be directly mutable or accessable, but it can be modified or returned via methods in it's class or structure.
> 
><img src="https://media.geeksforgeeks.org/wp-content/uploads/Encapsulation-in-C-1.jpg" width=250>
>
> Text source: https://www.geeksforgeeks.org/encapsulation-in-c/
>
> Image source: https://media.geeksforgeeks.org/wp-content/uploads/Encapsulation-in-C-1.jpg

#### Friends
> The C++ keyword, <code>friend</code>, is used in a class/structure definition to give "member-level access" to a class, structure, or function that is not a member of the aforementioned class or structure.
>
> <img src="https://blog.kakaocdn.net/dn/c0aUps/btqFpLcrseg/FQ5a4qgvYC7daRedgkqEO0/img.png" width=250>
> 
> Text Source: https://docs.microsoft.com/en-us/cpp/cpp/friend-cpp?view=msvc-170
> 
> Image Source: https://blog.kakaocdn.net/dn/c0aUps/btqFpLcrseg/FQ5a4qgvYC7daRedgkqEO0/img.png
```c++
class Person
{
private:
    int ssn;
protected:
    string address;
public:
    string name; 
    Person(string name, int ssn, string address);
    ~Person();
    friend class FaceBook; // Introduces Facebook Class but doesn't define it.
                           // FaceBook class has access to Person class's private/protected members.
};

class FaceBook
{
public:
    vector<Person> users;
    FaceBook();
    ~FaceBook();
    int getSSN(Person &user);
    string getAddress(Person &user);
};
```

#### Inheritance
> Define
>
> <img src="">

#### Instance Variable
> Define
> 
><img src="https://ds055uzetaobb.cloudfront.net/image_optimizer/722c82aff075a14313be7fa7463f7fedad151a0a.png" width=250>

#### Member Variable
> Define
> 
><img src="https://ds055uzetaobb.cloudfront.net/image_optimizer/722c82aff075a14313be7fa7463f7fedad151a0a.png" width=250>

#### Method
> Define
> 
><img src="https://ds055uzetaobb.cloudfront.net/image_optimizer/722c82aff075a14313be7fa7463f7fedad151a0a.png" width=250>

#### Multiple Inheritance
> Define
> 
><img src="https://ds055uzetaobb.cloudfront.net/image_optimizer/722c82aff075a14313be7fa7463f7fedad151a0a.png" width=250>

#### Object
> Define
> 
><img src="https://ds055uzetaobb.cloudfront.net/image_optimizer/722c82aff075a14313be7fa7463f7fedad151a0a.png" width=250>

#### Overloading
> Define
> 
><img src="https://ds055uzetaobb.cloudfront.net/image_optimizer/722c82aff075a14313be7fa7463f7fedad151a0a.png" width=250>

#### Polymorphism
> Define
> 
><img src="https://ds055uzetaobb.cloudfront.net/image_optimizer/722c82aff075a14313be7fa7463f7fedad151a0a.png" width=250>

#### Public / Private / Protected
> Define
> 
><img src="https://ds055uzetaobb.cloudfront.net/image_optimizer/722c82aff075a14313be7fa7463f7fedad151a0a.png" width=250>

#### Static
> Define
> 
><img src="https://ds055uzetaobb.cloudfront.net/image_optimizer/722c82aff075a14313be7fa7463f7fedad151a0a.png" width=250>

#### Virtual
> Define
> 
><img src="https://ds055uzetaobb.cloudfront.net/image_optimizer/722c82aff075a14313be7fa7463f7fedad151a0a.png" width=250>
