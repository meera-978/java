:

```java
class Fibonacci {
    static int fib(int n) {
        if(n <= 1)
            return n;
        return fib(n-1) + fib(n-2);
    }

    public static void main(String args[]) {
        int n = 7, a = 0, b = 1;

        System.out.print("Non Recursive: ");
        for(int i=0; i<n; i++) {
            System.out.print(a + " ");
            int c = a+b;
            a = b;
            b = c;
        }

        System.out.print("\nRecursive: ");
        for(int i=0; i<n; i++)
            System.out.print(fib(i) + " ");
    }
}
```

Output:

```text
Non Recursive: 0 1 1 2 3 5 8
Recursive: 0 1 1 2 3 5 8
```

Memory trick:

* Non-recursive = Loop

* Recursive = Function calls itself.

### 2\. Multiplication of Two Matrices

Easy

Program:

```java
class Matrix {
    public static void main(String args[]) {
        int a[][] = {{1,2},{3,4}};
        int b[][] = {{5,6},{7,8}};
        int c[][] = new int[2][2];

        for(int i=0; i<2; i++)
            for(int j=0; j<2; j++)
                for(int k=0; k<2; k++)
                    c[i][j] += a[i][k] * b[k][j];

        System.out.println("Matrix Multiplication:");
        for(int i=0; i<2; i++) {
            for(int j=0; j<2; j++)
                System.out.print(c[i][j] + " ");
            System.out.println();
        }
    }
}
```

Output:

```text
Matrix Multiplication:
19 22
43 50
```

Memory trick:

Matrix multiplication = 3 loops.

* i = Row

* j = Column

* k = Multiplication

### 3\. Method Overloading and Constructor Overloading

Easy

Program:

```java
class Overload {
    Overload() {
        System.out.println("Default Constructor");
    }

    Overload(int a) {
        System.out.println("Value: " + a);
    }

    void add(int a, int b) {
        System.out.println(a+b);
    }

    void add(int a, int b, int c) {
        System.out.println(a+b+c);
    }

    public static void main(String args[]) {
        Overload ob = new Overload();
        Overload ob1 = new Overload(10);

        ob.add(5,10);
        ob.add(5,10,15);
    }
}
```

Output:

```text
Default Constructor
Value: 10
15
30
```

Memory trick:

* Constructor Overloading = Same constructor name, different parameters.

* Method Overloading = Same method name, different parameters.

### 4\. String Palindrome or Not

Very Easy

Program:

```java
class Palindrome {
    public static void main(String args[]) {
        String s = "madam";
        String rev = "";

        for(int i=s.length()-1; i>=0; i--)
            rev = rev + s.charAt(i);

        if(s.equals(rev))
            System.out.println("Palindrome");
        else
            System.out.println("Not Palindrome");
    }
}
```

Output:

```text
Palindrome
```

Memory trick:

* Get the string.

* Reverse the string.

* Compare original and reverse.

`equals()` = Compare two strings.

### 5\. Multithreading – Three Threads

Easy

Program:

```java
class MyThread extends Thread {
    public void run() {
        System.out.println(Thread.currentThread().getName());
    }

    public static void main(String args[]) {
        MyThread t1 = new MyThread();
        MyThread t2 = new MyThread();
        MyThread t3 = new MyThread();

        t1.start();
        t2.start();
        t3.start();
    }
}
```

Output:

```text
Thread-0
Thread-1
Thread-2
```

Note: The order may change because threads execute independently.

Memory trick:

* `extends Thread`

* `run()` = Thread task.

* `start()` = Start thread.

* Create 3 objects.

### 6\. Abstract Class with Example

Very Easy

Program:

```java
abstract class Animal {
    abstract void sound();
}

class Dog extends Animal {
    void sound() {
        System.out.println("Dog barks");
    }

    public static void main(String args[]) {
        Dog d = new Dog();
        d.sound();
    }
}
```

Output:

```text
Dog barks
```

Memory trick:

* `abstract class` = Parent class.

* `abstract void` = Method without body.

* `extends` = Child class.

* Child class defines the method.

### 7\. Mouse Events and Key Events

Slightly Important

Program:

```java
import java.awt.*;
import java.awt.event.*;

class Events {
    public static void main(String args[]) {
        Frame f = new Frame("Events");
        TextField t = new TextField();

        t.setBounds(50,50,200,30);
        f.add(t);

        f.addMouseListener(new MouseAdapter() {
            public void mouseClicked(MouseEvent e) {
                System.out.println("Mouse Clicked");
            }
        });

        t.addKeyListener(new KeyAdapter() {
            public void keyPressed(KeyEvent e) {
                System.out.println("Key Pressed");
            }
        });

        f.setSize(300,200);
        f.setLayout(null);
        f.setVisible(true);
    }
}
```

Output:

```text
Mouse Clicked
Key Pressed
```

Output appears when you click the frame or press a key inside the text field.

Memory trick:

* `Frame` = Window.

* `MouseAdapter` = Mouse event.

* `KeyAdapter` = Keyboard event.

* `mouseClicked()` = Mouse click.

* `keyPressed()` = Key press.

### 8\. JDBC – Connect to Database

Easy

Program:

```java
import java.sql.*;

class Connect {
    public static void main(String args[]) throws Exception {
        Class.forName("com.mysql.cj.jdbc.Driver");

        Connection con = DriverManager.getConnection(
            "jdbc:mysql://localhost:3306/college",
            "root", "password");

        System.out.println("Database Connected");

        con.close();
    }
}
```

Output:

```text
Database Connected
```

Memory trick – JDBC 3 main steps:

* `Class.forName()` – Load Driver.

* `getConnection()` – Connect Database.

* `close()` – Close Connection.

Note: MySQL JDBC driver must be available. Replace database name, username and password with your actual details.

### 9\. JDBC – Insert Values into Table

Easy

Program:

```java
import java.sql.*;

class Insert {
    public static void main(String args[]) throws Exception {
        Class.forName("com.mysql.cj.jdbc.Driver");

        Connection con = DriverManager.getConnection(
            "jdbc:mysql://localhost:3306/college",
            "root", "password");

        PreparedStatement ps = con.prepareStatement(
            "insert into student values(?,?)");

        ps.setInt(1, 101);
        ps.setString(2, "Aswini");

        ps.executeUpdate();

        System.out.println("Record Inserted");

        con.close();
    }
}
```

Output:

```text
Record Inserted
```

Memory trick:

* `prepareStatement()` = SQL query.

* `setInt()` = Integer value.

* `setString()` = String value.

* `executeUpdate()` = Insert data.

Table required:

```sql
CREATE TABLE student(
id INT,
name VARCHAR(30)
);
```

### 10\. JDBC – Delete Values from Table

Easy

Program:

```java
import java.sql.*;

class Delete {
    public static void main(String args[]) throws Exception {
        Class.forName("com.mysql.cj.jdbc.Driver");

        Connection con = DriverManager.getConnection(
            "jdbc:mysql://localhost:3306/college",
            "root", "password");

        PreparedStatement ps = con.prepareStatement(
            "delete from student where id=?");

        ps.setInt(1, 101);

        ps.executeUpdate();

        System.out.println("Record Deleted");

        con.close();
    }
}
```

Output:

```text
Record Deleted
```

Memory trick:

JDBC Insert and Delete almost same!

| Insert          | Delete          |
| --------------- | --------------- |
| insert into     | delete from     |
| setInt()        | setInt()        |
| executeUpdate() | executeUpdate() |

### 🧠 Important – How to Memorize All 10

இந்த 10 programs-ஐயும் ஒரே நேரத்தில் மனப்பாடம் செய்ய வேண்டாம். Concept-wise பிரித்துப் படி.

| No. | Program         | Main keyword to remember  |
| --- | --------------- | ------------------------- |
| 1   | Fibonacci       | fib()                     |
| 2   | Matrix          | 3 for loops               |
| 3   | Overloading     | Same name                 |
| 4   | Palindrome      | reverse + equals          |
| 5   | Multithreading  | start()                   |
| 6   | Abstract class  | abstract                  |
| 7   | Events          | MouseAdapter + KeyAdapter |
| 8   | JDBC Connection | getConnection()           |
| 9   | JDBC Insert     | executeUpdate()           |
| 10  | JDBC Delete     | delete from               |

### My suggestion for your lab preparation ❤️

முதலில் இந்த order-ல் படி:

* Palindrome

* Abstract Class

* Overloading

* Fibonacci

* Multithreading

* Matrix Multiplication

* JDBC Connection

* JDBC Insert

* JDBC Delete

* Mouse and Key Events

ஒரு முக்கியமான விஷயம்: 8, 9, 10 மூன்று JDBC programs-லும் முதல் connection code ஒன்றுதான். அதை ஒருமுறை மனப்பாடம் செய்தால் மூன்று programs-ஐயும் எளிதாக எழுதலாம்.

நீ ஒவ்வொரு program-ஐயும் குறைந்தது 3 முறை பார்த்து, பிறகு பார்க்காமல் எழுதிப் பழகு. அப்போதுதான் practical exam-ல் மறக்காமல் எழுத முடியும். 💗
