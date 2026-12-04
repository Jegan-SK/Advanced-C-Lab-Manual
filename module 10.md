EXP NO:16 C PROGRAM TO SEARCH A GIVEN ELEMENT IN THE GIVEN LINKED LIST.
Aim:
To write a C program to search a given element in the given linked list.

Algorithm:
1.	Define the structure for a node in a linked list.
2.	Define the search function to find a specific character in the linked list.
3.	Initialize the head of the linked list as needed.
4.	Call the search function and perform other linked list operations as needed.
 
Program:

```c
#include <stdio.h>
#include <stdlib.h>

struct node {
    char data;
    struct node *next;
};

struct node *head = NULL;

void insert(char ch) {
    struct node *newNode = (struct node *)malloc(sizeof(struct node));
    struct node *temp;
    newNode->data = ch;
    newNode->next = NULL;
    if (head == NULL) {
        head = newNode;
        return;
    }
    temp = head;
    while (temp->next != NULL)
        temp = temp->next;
    temp->next = newNode;
}

/* returns position (starting from 1) of ch, or 0 if not found */
int search(char ch) {
    struct node *temp = head;
    int pos = 1;
    while (temp != NULL) {
        if (temp->data == ch)
            return pos;
        temp = temp->next;
        pos++;
    }
    return 0;
}

int main() {
    char key;
    int pos;

    insert('a');
    insert('b');
    insert('c');
    insert('d');
    insert('e');
    printf("Linked list: a -> b -> c -> d -> e\n");

    printf("Enter the character to search: ");
    scanf(" %c", &key);

    pos = search(key);
    if (pos)
        printf("Element '%c' found at position %d\n", key, pos);
    else
        printf("Element '%c' not found in the list\n", key);
    return 0;
}
```

Output:

<img width="716" height="85" alt="image" src="https://github.com/user-attachments/assets/e768c4a5-f9f8-4959-b177-d7d08e4cd202" />



Result:
Thus, the program to search a given element in the given linked list is verified successfully.


 
EXP NO:17  PROGRAM TO INSERT A NODE IN A LINKED LIST.
Aim:
To write a C program to insert a node in a linked list.
Algorithm:
1.	Define the structure for a node in a linked list
2.	Define the insert function to insert a new node with character data at the end of the linked list.
3.	Initialize the head of the linked list as needed.
4.	Call the insert function and perform other linked list operations as needed.
 
Program:

```c
#include <stdio.h>
#include <stdlib.h>

struct node {
    char data;
    struct node *next;
};

struct node *head = NULL;

/* inserts a new node with character data at the end of the list */
void insert(char ch) {
    struct node *newNode = (struct node *)malloc(sizeof(struct node));
    struct node *temp;
    newNode->data = ch;
    newNode->next = NULL;

    if (head == NULL) {
        head = newNode;
        return;
    }
    temp = head;
    while (temp->next != NULL)
        temp = temp->next;
    temp->next = newNode;
}

void display() {
    struct node *temp = head;
    while (temp != NULL) {
        printf("%c -> ", temp->data);
        temp = temp->next;
    }
    printf("NULL\n");
}

int main() {
    int n, i;
    char ch;

    printf("Enter the number of nodes to insert: ");
    scanf("%d", &n);

    for (i = 0; i < n; i++) {
        printf("Enter character %d: ", i + 1);
        scanf(" %c", &ch);
        insert(ch);
    }

    printf("Linked list: ");
    display();
    return 0;
}
```

Output:

<img width="1005" height="108" alt="image" src="https://github.com/user-attachments/assets/e1890d35-021f-487b-bebb-28bd1b4e1014" />

 
Result:
Thus, the program to insert a node in a linked list is verified successfully.


 
EXP NO:18 C PROGRAM TO TRAVERSE A DOUBLY LINKED LIST
Aim:
To write a C program to traverse a doubly linked list.

Algorithm:
1.	Initialize a temporary pointer (temp) to the head of the list.
2.	Use a while loop to traverse the list until the end (temp == NULL) is reached.
3.	Inside the loop, print the data of the current node.
4.	Move to the next node by updating the temp pointer to point to the next node (temp = temp->next).
 
Program:

```c
#include <stdio.h>
#include <stdlib.h>

struct node {
    int data;
    struct node *prev;
    struct node *next;
};

struct node *head = NULL;

void insert(int value) {
    struct node *newNode = (struct node *)malloc(sizeof(struct node));
    struct node *temp;
    newNode->data = value;
    newNode->next = NULL;
    newNode->prev = NULL;
    if (head == NULL) {
        head = newNode;
        return;
    }
    temp = head;
    while (temp->next != NULL)
        temp = temp->next;
    temp->next = newNode;
    newNode->prev = temp;
}

void traverse() {
    struct node *temp = head;
    printf("Doubly linked list: NULL <-> ");
    while (temp != NULL) {
        printf("%d <-> ", temp->data);
        temp = temp->next;
    }
    printf("NULL\n");
}

int main() {
    insert(10);
    insert(20);
    insert(30);
    insert(40);

    traverse();
    return 0;
}
```

Output:

<img width="1047" height="48" alt="image" src="https://github.com/user-attachments/assets/32c61b13-44b3-48d5-a336-d66153f37859" />


Result:
Thus, the program to traverse a doubly linked list is verified successfully. 



EXP NO:19 C PROGRAM TO INSERT AN ELEMENT IN DOUBLY LINKED LIST
Aim:
To write a C program to insert an element in doubly linked list

Algorithm:
1.	Create a new node (newNode) and allocate memory for it.
2.	Set the data of the new node to the provided value.
3.	If the list is empty, set the new node as the head.
4.	If the list is not empty, traverse the list to find the last node.
5.	Set the new node's prev pointer to the last node and update the last node's next pointer to the new node.
 
Program:

```c
#include <stdio.h>
#include <stdlib.h>

struct node {
    int data;
    struct node *prev;
    struct node *next;
};

struct node *head = NULL;

void insert(int value) {
    struct node *newNode = (struct node *)malloc(sizeof(struct node));
    struct node *last;

    newNode->data = value;
    newNode->next = NULL;
    newNode->prev = NULL;

    if (head == NULL) {          /* list is empty */
        head = newNode;
        return;
    }

    last = head;                 /* find the last node */
    while (last->next != NULL)
        last = last->next;

    last->next = newNode;
    newNode->prev = last;
}

void display() {
    struct node *temp = head;
    printf("List (forward): ");
    while (temp != NULL) {
        printf("%d ", temp->data);
        if (temp->next == NULL)
            break;
        temp = temp->next;
    }
    printf("\nList (backward): ");
    while (temp != NULL) {
        printf("%d ", temp->data);
        temp = temp->prev;
    }
    printf("\n");
}

int main() {
    int n, i, value;

    printf("Enter the number of elements to insert: ");
    scanf("%d", &n);

    for (i = 0; i < n; i++) {
        printf("Enter element %d: ", i + 1);
        scanf("%d", &value);
        insert(value);
    }

    display();
    return 0;
}
```

Output:

<img width="1030" height="121" alt="image" src="https://github.com/user-attachments/assets/560eb3c5-6fa7-4f17-8731-a8fda846af2a" />


Result:
Thus, the program to insert an element in doubly linked list is verified successfully.




EXP NO:20 C FUNCTION TO DELETE A GIVEN ELEMENT IN THE GIVEN LINKED LIST




Aim:
To write a C function that deletes a given element from a linked list.

Algorithm:
1.	Check if the Linked List is Empty:
o	If the head of the linked list is NULL, print a message indicating the list is empty and exit the function.
2.	Traverse the Linked List:
o	Start from the head node and iterate through the list to find the node that contains the given element (data).
3.	Handle Deletion of the First Node:
o	If the element to be deleted is found in the head node:
	Update the head of the linked list to point to the next node (i.e., head = head->next).
	Free the memory allocated to the node to be deleted.
	Exit the function.
4.	Traverse and Delete from the Middle or End:
o	If the element is not in the head node, continue traversing the list by checking each node’s next pointer.
o	When the node with the element is found, update the previous node’s next pointer to point to the next node of the node to be deleted (prev->next = current->next).
o	Free the memory allocated to the node to be deleted.
5.	Handle the Case when the Element is Not Found:
o	If the element is not found in any node, print a message indicating the element is not present in the list.
6.	End the Function.


Program:

```c
#include <stdio.h>
#include <stdlib.h>

struct node {
    int data;
    struct node *next;
};

struct node *head = NULL;

void insert(int value) {
    struct node *newNode = (struct node *)malloc(sizeof(struct node));
    struct node *temp;
    newNode->data = value;
    newNode->next = NULL;
    if (head == NULL) {
        head = newNode;
        return;
    }
    temp = head;
    while (temp->next != NULL)
        temp = temp->next;
    temp->next = newNode;
}

void display() {
    struct node *temp = head;
    while (temp != NULL) {
        printf("%d -> ", temp->data);
        temp = temp->next;
    }
    printf("NULL\n");
}

void delete_element(int key) {
    struct node *current, *prev;

    if (head == NULL) {
        printf("The list is empty\n");
        return;
    }

    if (head->data == key) {          /* first node */
        current = head;
        head = head->next;
        free(current);
        printf("Element %d deleted\n", key);
        return;
    }

    prev = head;
    current = head->next;
    while (current != NULL) {
        if (current->data == key) {
            prev->next = current->next;
            free(current);
            printf("Element %d deleted\n", key);
            return;
        }
        prev = current;
        current = current->next;
    }
    printf("Element %d is not present in the list\n", key);
}

int main() {
    int key;

    insert(10);
    insert(20);
    insert(30);
    insert(40);
    insert(50);

    printf("Original list: ");
    display();

    printf("Enter the element to delete: ");
    scanf("%d", &key);

    delete_element(key);
    printf("List after deletion: ");
    display();
    return 0;
}
```

Output:

<img width="905" height="107" alt="image" src="https://github.com/user-attachments/assets/514d4b90-1103-495e-9f11-65ddd9c237ee" />





Result:
Thus, the function that deletes a given element from a linked list is verified successfully.





