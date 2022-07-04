# Welcome to the Java-Programming-Exercise wiki!

Graphical representation of OOP
![image](https://user-images.githubusercontent.com/101885285/177183357-728f9a88-46d9-4a3b-9a9f-ae1f84effc1f.png)

## Pillars of Object Oriented Programming (OOP)
### 1. Encapsulation 
Grouping Related variables and functions into objects, hence, reducing complexity and boost code re-usability. 
### 2. Abstraction 
Hiding some of the functions and their properties, contributing to complexity minimization and isolating the impact of change. 
### 3. Inheritance
Used to eliminate redundant code.

### 3. Polymorphism 
It means "Many [Poly] forms [morph]), which allows to manage long if-else and switch-case statements. 

## Object Oriented Programming Vs Procedural Programming 
Let's take an example to see the practical coding differences between OOP and Procedural programming.
### Procedural Programming
```
let baseSalary = 30_000;  
let overTime = 10;   
let rate = 20;      

function getWage(baseSalary, overTime, rate) {  
   return baseSalary + (overTime * rate);  
}  
employee.getWage();
```  

### Object Oriented Programming

```
let employee = {  
baseSalary: 30_000,    
overTime: 10,     
rate: 20,        

getWage: function() {     
   return this.baseSalary + (this.overTime * this.rate)      
}  
};   
employee.getWage();
```   

