# string_test
// Online C++ compiler to run C++ program online
#include <iostream>
#include <cstring>
using namespace std;
int main() {
    cout<<"q-1"<<endl;
    /*
    Write a program to declare a character array and print it using cout.
*/

char s1[] = {'a','b','h','a','y','\0'};
char s2[] = "priya";
for(int i = 0; i<6; i++){
    cout<<s1[i];
}
for(int i = 0; i<6; i++){
    cout<<s2[i];
}

cout<<endl<<endl;
cout<<"q-2";
cout<<endl;
/*
Input a string from the user (using cin.getline) and print its length using strlen().*/
char s3[10];
cout<<"enter your first name: "<<endl;

    cin>> s3;
int i=0;
while(s3[i] != '\0'){
    cout<< s3[i];
    i++;
}


/*

Find the first occurrence of a character in a given string using strchr().
*/
cout<<endl;
cout<<endl;
cout<<"q-3";
cout<<endl;
string ch= "Priya";
char ch_sample = 'i';
cout<< strchr(ch.c_str(), ch_sample)<<endl;
//for human readable index 
 cout<<"index: "<<(strchr(ch.c_str(), ch_sample) - ch.c_str() + 1);
 

/*
Find all positions of a character in a given string using strchr() inside a loop.*/

string s11 = "icecreamcakecrsam";
char c = 'c';
char e ='e';
char r = 'r';
char a ='a';
char m ='m';
 const char* ptr = s11.c_str();
    const char* pos = strchr(ptr, c);

    while(pos != nullptr) {
        cout << "index of c: " << (pos - ptr) << endl;
        pos = strchr(pos + 1, c); // move to next occurrence
    }

/*

Find the first occurrence of a substring inside a string using strstr().

Modify a given string so that all vowels are replaced by *.

Reverse a string in place (without using extra memory).

Compare two strings using strcmp() and display if they are equal or not.

Concatenate two strings using strcat().

Count the number of words in a given string (assume words are separated by spaces).
    */

    return 0;
}
