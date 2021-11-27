## A05

- Name: Angel Badillo
- Date: 26 Nov 2021
- Class: 2143 OOP

## Definitions

#### Class
> A class is a data type that encapsulates data and the functions *(methods)* that manipulate them, together. Classes have access levels *(e.g: private, protected, public)* that can limit what can be accessed and manipulated outside of the class.
>
><img src="https://ds055uzetaobb.cloudfront.net/image_optimizer/722c82aff075a14313be7fa7463f7fedad151a0a.png" width=250>

#### Abstraction
> Abstraction is the concept of only providing the most prominent, defining data or attributes, but not revealing the implementation or the information not necessary to the users.
>
><img src="https://ds055uzetaobb.cloudfront.net/image_optimizer/722c82aff075a14313be7fa7463f7fedad151a0a.png" width=250>

#### Attributes / Properties
> Define
>
><img src="https://ds055uzetaobb.cloudfront.net/image_optimizer/722c82aff075a14313be7fa7463f7fedad151a0a.png" width=250>

#### Class
> Define
>
><img src="https://ds055uzetaobb.cloudfront.net/image_optimizer/722c82aff075a14313be7fa7463f7fedad151a0a.png" width=250>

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
> Define
> 
><img src="https://th.bing.com/th/id/R.ba559939a724575adb431d8b2966324a?rik=ONBkhJVuU7M90A&riu=http%3a%2f%2fcontribute.geeksforgeeks.org%2fwp-content%2fuploads%2fEncapsulation-in-C-1.jpg&ehk=TNPIAlkNrbOwVVca8PIJO2LmPxVKQwXxrDhysRQ2Gwg%3d&risl=&pid=ImgRaw&r=0" width=250>

#### Friends
> The C++ keyword, <code>friend</code>, is used in a class/structure definition to give "member-level access" to a class, structure, or function that is not a member of the aforementioned class or structure.
> <br> </br> 
> Text Source: https://docs.microsoft.com/en-us/cpp/cpp/friend-cpp?view=msvc-170
><img src="https://blog.kakaocdn.net/dn/c0aUps/btqFpLcrseg/FQ5a4qgvYC7daRedgkqEO0/img.png" width=250>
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
