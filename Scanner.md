Standard input and output:

import java.util.Scanner;

public class Solution {

    public static void main(String[] args) {
        Scanner scan = new Scanner(System.in);
        int i = scan.nextInt();
        double d = scan.nextDouble();
        scan.nextLine(); // adding another nextline to skip the cursor from int to string
        String s = scan.nextLine();

        System.out.println("String: " + s);
        System.out.println("Double: " + d);
        System.out.println("Int: " + i);
    }
}


Java Scanner Example with delimiter :

Let's see the example of Scanner class with delimiter. The \s represents whitespace.

import java.util.*;  
public class ScannerTest2{  
public static void main(String args[]){  
String input = "10 tea 20 coffee 30 tea buiscuits";  
Scanner s = new Scanner(input).useDelimiter("\\s");  
System.out.println(s.nextInt());  
System.out.println(s.next());  
System.out.println(s.nextInt());  
System.out.println(s.next());  
 s.close();   
}}  

Output:

10
tea
20
coffee