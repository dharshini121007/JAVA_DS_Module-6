# EX3 Write a program to count the number of digits in an integer.
## DATE:07/12/2026
## AIM:
To write a C program to implement Tower of Hanoi

## Algorithm
1. Check the base case: If n == 1, move disk 1 directly from Source to Destination, then stop.
2. Move top disks aside: Recursively move n - 1 disks from Source to Auxiliary, using Destination as the temporary rod.
3. Move the largest disk: Move the remaining single disk n directly from Source to Destination.
4.  Move disks onto destination: Recursively move the n - 1 disks from Auxiliary to Destination, using Source as the temporary rod.
5.  Finish: Repeat until all n disks reach Destination in valid size order 

## Program:
```
Developed by: Dharshini.M
RegisterNumber:  212225220025
/*
Program To determine the minimum value (e.g., lowest heartbeat), implement a recursive method.
*/
import java.util.*;

public class Main {
    static int getMin(int[] arr, int i, int n) {
        if (i == n - 1) {
            return arr[i];
        }

    
        int minRest = getMin(arr, i + 1, n);
       
        return Math.min(arr[i], minRest);
    }

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int n = sc.nextInt();
        int[] arr = new int[n];
        for (int i = 0; i < n; i++) {
            arr[i] = sc.nextInt();
        }
        System.out.println(getMin(arr, 0, n));
    }
}


```

## Output:

<img width="649" height="254" alt="image" src="https://github.com/user-attachments/assets/37463dca-3dbc-4368-99c6-eafbd60bee67" />



## Result:
Thus, the Java program to to count the number of digits in an integer is implemented successfully.
