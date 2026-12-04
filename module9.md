EXP NO:11 C PROGRAM TO DISPLAY STACK ELEMENTS USING AN ARRAY.

Aim:
To write a C program to display stack elements using an array.
Algorithm:
1.	Include Necessary Header Files
2.	Declare Global Variables
3.	Define the Display Function
4.	Main Function (or Other Relevant Code)
5.	Initialize the stack and top as needed.
6.	Perform stack operations (push, pop, etc.).
7.	Use the display function to visualize the stack's contents
 
Program:

```c
#include <stdio.h>

#define MAX 5

int stack[MAX];
int top = -1;

void push(int x) {
    if (top == MAX - 1) {
        printf("Stack Overflow\n");
        return;
    }
    stack[++top] = x;
}

void pop() {
    if (top == -1) {
        printf("Stack Underflow\n");
        return;
    }
    printf("Popped element: %d\n", stack[top--]);
}

void display() {
    int i;
    if (top == -1) {
        printf("Stack is empty\n");
        return;
    }
    printf("Stack elements (top to bottom):\n");
    for (i = top; i >= 0; i--)
        printf("%d\n", stack[i]);
}

int main() {
    push(10);
    push(20);
    push(30);
    push(40);

    display();

    pop();
    printf("After pop:\n");
    display();
    return 0;
}
```

Output:

<img width="780" height="262" alt="image" src="https://github.com/user-attachments/assets/c3a89f66-ee2f-4def-bc4e-dda99921bea5" />



Result:
Thus, the program to display stack elements using an array is verified successfully.
 

EXP NO:12  PROGRAM TO PUSH THE GIVEN ELEMENT IN TO A STACK USING ARRAY.
Aim:
To create a C program to push the given element in to a stack using array.
Algorithm:
1.	Declare global variables for the stack size, top index, and the stack itself.
2.	Define the push function to add a floating-point number to the stack.
3.	Initialize the stack size, top index, and the stack itself.
4.	Call the push function as needed.
 
Program:

```c
#include <stdio.h>

#define SIZE 5

float stack[SIZE];
int top = -1;

void push(float x) {
    if (top == SIZE - 1) {
        printf("Stack Overflow: cannot push %.2f\n", x);
        return;
    }
    stack[++top] = x;
    printf("%.2f pushed into the stack\n", x);
}

int main() {
    int n, i;
    float x;

    printf("Enter the number of elements to push: ");
    scanf("%d", &n);

    for (i = 0; i < n; i++) {
        printf("Enter element %d: ", i + 1);
        scanf("%f", &x);
        push(x);
    }

    printf("\nStack elements (top to bottom):\n");
    for (i = top; i >= 0; i--)
        printf("%.2f\n", stack[i]);
    return 0;
}
```

Output:

<img width="785" height="151" alt="image" src="https://github.com/user-attachments/assets/9452ad18-266b-4474-90aa-044d63b1982b" />




Result:
Thus, the program to push the given element in to a stack using array is verified successfully


 
EXP NO:13 C PROGRAM TO DISPLAY QUEUE ELEMENTS USING ARRAY.
Aim:
To write a C program to display queue elements using array

Algorithm:
1.	Declare global variables for the queue, rear, front, and iteration.
2.	Define the display function to print the elements of the queue.
3.	Initialize the queue, rear, and front as needed.
4.	Call the display function and perform other queue operations as needed.
 
Program:

```c
#include <stdio.h>

#define MAX 10

int queue[MAX];
int rear = -1, front = -1, i;

void display() {
    if (front == -1) {
        printf("Queue is empty\n");
        return;
    }
    printf("Queue elements: ");
    for (i = front; i <= rear; i++)
        printf("%d ", queue[i]);
    printf("\n");
}

int main() {
    /* initialise the queue with some elements */
    queue[0] = 10;
    queue[1] = 20;
    queue[2] = 30;
    queue[3] = 40;
    front = 0;
    rear = 3;

    display();
    return 0;
}
```

Output:

<img width="922" height="43" alt="image" src="https://github.com/user-attachments/assets/13b00d6e-9efe-42a0-addb-f4a74a54e5da" />


Result:
Thus, the program to display queue elements using array is verified successfully.


 
EXP NO:14 C PROGRAM TO INSERT ELEMENTS IN QUEUE USING ARRAY.
Aim:
To write a C program to insert elements in queue using array.

Algorithm:
1.	Declare global variables for the size, rear, front, and the queue itself.
2.	Define the enqueue function to add a float to the queue.
3.	Initialize the rear, front, and size of the queue as needed.
4.	Call the enqueue function as needed.

Program:

```c
#include <stdio.h>

#define SIZE 5

float queue[SIZE];
int rear = -1, front = -1;

void enqueue(float x) {
    if (rear == SIZE - 1) {
        printf("Queue Overflow: cannot insert %.2f\n", x);
        return;
    }
    if (front == -1)
        front = 0;
    queue[++rear] = x;
    printf("%.2f inserted into the queue\n", x);
}

int main() {
    int n, i;
    float x;

    printf("Enter the number of elements to insert: ");
    scanf("%d", &n);

    for (i = 0; i < n; i++) {
        printf("Enter element %d: ", i + 1);
        scanf("%f", &x);
        enqueue(x);
    }

    printf("\nQueue elements: ");
    for (i = front; i <= rear && front != -1; i++)
        printf("%.2f ", queue[i]);
    printf("\n");
    return 0;
}
```

Output:

<img width="800" height="177" alt="image" src="https://github.com/user-attachments/assets/4b9d6dfd-2ac8-4273-aff2-21d11adeb1e5" />

Result:
Thus, the program to insert elements in queue using array is verified successfully.



 
EXP NO:15 C FUNCTION TO DELETE ELEMENTS IN QUEUE USING ARRAY



Aim:

To create a function in C that deletes an element from a queue implemented using an array.

Algorithm:

1.	Check if the Queue is Empty
o	If the front pointer is -1, it means the queue is empty, and there are no elements to delete. Print a message indicating that the queue is empty.
2.	Delete the Front Element
o	If the queue is not empty, the element at the front index is deleted.
o	Increment the front pointer by 1 to remove the element and point to the next element in the queue.
3.	Check if the Queue Becomes Empty After Deletion:
o	After deletion, check if the front pointer has passed the rear pointer (front > rear). If this is true, reset both front and rear to -1, indicating that the queue is now empty.
4.	End the Function.



Program:

```c
#include <stdio.h>

#define SIZE 5

int queue[SIZE];
int front = -1, rear = -1;

void enqueue(int x) {
    if (rear == SIZE - 1) {
        printf("Queue Overflow\n");
        return;
    }
    if (front == -1)
        front = 0;
    queue[++rear] = x;
}

void dequeue() {
    if (front == -1) {
        printf("Queue is empty\n");
        return;
    }
    printf("Deleted element: %d\n", queue[front]);
    front++;
    if (front > rear)          /* queue became empty */
        front = rear = -1;
}

void display() {
    int i;
    if (front == -1) {
        printf("Queue is empty\n");
        return;
    }
    printf("Queue elements: ");
    for (i = front; i <= rear; i++)
        printf("%d ", queue[i]);
    printf("\n");
}

int main() {
    enqueue(10);
    enqueue(20);
    enqueue(30);
    display();

    dequeue();
    display();
    dequeue();
    dequeue();
    display();
    dequeue();
    return 0;
}
```

Output:

<img width="692" height="177" alt="image" src="https://github.com/user-attachments/assets/d47ee341-2ecd-462b-95e8-f89179bdc53b" />


Result:
Thus, the function that deletes an element from a queue implemented using an array is verified successfully.
