import java.util.Scanner;

public class DLL {
    static class Node {
        int data;
        Node prev, next;
        Node(int d) { data = d; }
    }

    Node head;

    void insert(int d) {
        Node n = new Node(d);
        if (head == null) { head = n; return; }
        Node cur = head;
        while (cur.next != null) cur = cur.next;
        cur.next = n;
        n.prev = cur;
    }

    void delete(int val) {
        Node cur = head;
        while (cur != null && cur.data != val) cur = cur.next;
        if (cur == null) { System.out.println("Not found"); return; }
        if (cur.prev != null) cur.prev.next = cur.next;
        else head = cur.next;
        if (cur.next != null) cur.next.prev = cur.prev;
    }

    void display() {
        for (Node cur = head; cur != null; cur = cur.next)
            System.out.print(cur.data + " ");
        System.out.println();
    }

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        DLL list = new DLL();
        for (int x : new int[]{10, 20, 30, 40}) list.insert(x);

        System.out.print("Original: ");
        list.display();

        System.out.print("Delete value: ");
        list.delete(sc.nextInt());

        System.out.print("After deletion: ");
        list.display();
        sc.close();
    }
}


Program:
abstract class Shape {
    int a, b;
    abstract void printArea();
}

class Rectangle extends Shape {
    Rectangle(int l, int w) {
        a = l;
        b = w;
    }

    void printArea() {
        System.out.println("Rectangle Area = " + a * b);
    }
}

class Triangle extends Shape {
    Triangle(int base, int height) {
        a = base;
        b = height;
    }

    void printArea() {
        System.out.println("Triangle Area = " + (0.5 * a * b));
    }
}

class Circle extends Shape {
    Circle(int radius) {
        a = radius;
    }

    void printArea() {
        System.out.println("Circle Area = " + Math.PI * a * a);
    }
}

public class ShapeDemo {
    public static void main(String[] args) {
        Shape s = new Rectangle(10, 5);
        s.printArea();

        s = new Triangle(10, 6);
        s.printArea();

        s = new Circle(7);
        s.printArea();
    }
}
Output:
