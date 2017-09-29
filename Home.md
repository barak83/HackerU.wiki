**This is a video that explains what Try and Catch are:**

[Catch&Try - Click Here](https://www.youtube.com/watch?v=K_-3OLkXkzY)

This is the code:

`package com.company;

import java.util.Scanner;

public class Main {

    public static void main(String[] args) {

    Scanner sc = new Scanner(System.in);

    try{
        System.out.println("Please Enter a Number ");
        int userInput = sc.nextInt();
        System.out.println(10 / userInput);
    }catch(Exception e){
            System.out.println("Error");
        }


    }
}
`


