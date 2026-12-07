# Ex2 Count how many times a number appears in an array recursively.
## DATE:07/12/2026
## AIM:
To write a Java program to Count how many times a number appears in an array recursively.

## Algorithm
1. Read the number of elements and store them in an array.
2. Get the number to be counted from the user.
3. Define a recursive function countOccurrences() that returns how many times the number appears.
4. Use base and recursive conditions to count occurrences.
5. Display the result.  

## Program:
```
/*
Program Count how many times a number appears in an array recursively.
Developed by: Dharshini.M
RegisterNumber:  212225220025
*/
public static void main(String[] args) {
    Scanner sc = new Scanner(System.in);
    System.out.print("Enter number of elements: ");
    int n = sc.nextInt();
    int arr[] = new int[n];
    System.out.println("Enter the elements:");
    for (int i = 0; i < n; i++)
        arr[i] = sc.nextInt();
    System.out.print("Enter number to count: ");
    int key = sc.nextInt();
    System.out.println("The number " + key + " appears " + countOccurrences(arr, n, key) + " times.");
    sc.close();
}

```

## Output:
<img width="985" height="540" alt="image" src="https://github.com/user-attachments/assets/822243cc-0c54-4106-b7be-14f14a28ed4e" />



## Result:
Thus, the Java program to Count how many times a number appears in an array recursively is implemented successfully.
