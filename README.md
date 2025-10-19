# Program-3-d
## C-Module 3
## EX_NO-03)d)-ARRAY
### Date: 19-10-2025
### Name: Anish D
### Register Number:25010086
## AIM:
Write a C program to delete first element in an array
## ALGORITHM:
1. Start the program.
2. Declare an integer array of size 11.
3. Use a for loop from 0 to 10 to read 11 elements into the array using scanf.
4. Use another for loop from index 2 to 10 to print the elements of the array starting from the 3rd element.
5. End the program.
## PROGRAM:
```
#include<stdio.h>
int main()
{
    int a[11];
    for(int i=0;i<11;i++)
    {
        scanf("%d",&a[i]);
    }
    for(int j=2;j<11;j++)
    {
        printf("%d ",a[j]);
    }
}
```
## OUTPUT:
<img width="833" height="260" alt="Screenshot 2025-10-19 222944" src="https://github.com/user-attachments/assets/7c7e46e1-d85a-4343-864e-5008d9b51f48" />

## RESULT:
Thus the program to delete first element in an array has been executed successfully
