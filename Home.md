#include<stdio.h>
#include<stdlib.h>
struct node{
    int data;
    struct node *next;
};
struct node *head,*tail=NULL;
void add(int data){
    struct node newnode=(struct node)malloc(sizeof(struct node));
    newnode->data=data;
    newnode->next=NULL;
    if(head==NULL){
        head=newnode;
        tail=newnode;
    }
    else{
        tail->next=newnode;
        tail=newnode;
    }
}
void display(){
    struct node *tmp=head;
    if(head==NULL){
        printf("linledlist is empty\n");
        return ;
    }
    printf("nodes of singly linked list:\n");
    while(tmp!=NULL){
        printf("=>> %d =>> ",tmp->data);
        tmp=tmp->next;
    }
    printf("\n");
}
void insertBegin(int value){
    struct node newnode=(struct node)malloc(sizeof(struct node));
    newnode->data=value;
    if(head==NULL){
        newnode->next=NULL;
        head=newnode;
        
    }
    else{
        newnode->next=head;
        head=newnode;
    }
    printf("one node is inserted \n");
}

void insertBetween(int value, int loc1, int loc2) { struct node newnode = (struct node)malloc(sizeof(struct node)); 
newnode->data = value;
if(head == NULL) { 
newnode->next = NULL;
 head = newnode;
  } else 
  { struct node *temp = head; 
  while(temp->data != loc1 && temp->data != loc2) 	temp = temp->next;
   newnode->next = temp->next;
    temp->next = newnode; 
    }
     printf("\nOne node inserted!!!\n");
      }
      
void insertEnd(int value){
    struct node newnode =(struct node)malloc(sizeof(struct node));
    newnode->data=value;
    newnode->next=NULL;
    if(head==NULL)
    head=newnode;
    else{
        struct node *temp=head;
        while (temp->next!=NULL){
            temp=temp->next ;}
            
            temp->next=newnode;
            newnode->next=NULL;
        }
        printf ("a node is inserted\n");
    }
    void removeBeginning() { 
    if(head == NULL) 
    	printf("\n\nList is Empty!!!"); 
    else {
     struct node *temp = head;
      if(head->next == NULL) {
       	 head = NULL; 
       	 free(temp);
        }
         else {
          	head = temp->next; 
          	free(temp); 
          	printf("\nOne node deleted!!!\n\n");
           }
            }
             }
             
             
void removeEnd() { 
if(head == NULL) {
 printf("\nList is Empty!!!\n");
  } else 
  { 
  struct node *temp1 = head,*temp2; if(head->next == NULL) 
  	head = NULL;
   else { 
   	 while(temp1->next != NULL) 	 { 
   	 temp2 = temp1; 	
    temp1 = temp1->next; 
    	 } 	
     temp2->next = NULL;
      } 
      free(temp1); 
      printf("\nOne node deleted!!!\n\n"); 
      } 
      }
      
      void removeSpecific(int delValue) { 
      struct node *temp1 = head, *temp2; while(temp1->data != delValue) {
       if(temp1 -> next == NULL){ 	printf("\nGiven node not found in the list!!!"); 	
        } 
        temp2 = temp1; 
        temp1 = temp1 -> next;
         } 
         temp2 -> next = temp1 -> next; free(temp1);
          printf("\nOne node deleted!!!\n\n"); 
           }
int main(){
    int choice,pos1, pos2, val, i,n,k,a;
    while(1){
    printf("\n ***************\n      \t   WELCOME TO LINKEDLIST ADT \n ***************\n");

printf("!! Here are the operations to perform!! choose wished one\n");
printf (" 1.creating linkedlist \n 2.insertion at beginnig \n 3.insertion at end \n 4.insertion at particular place \n 5.Delete begining node \n 6.Delete end node \n 7.Delete particular node \n 8.Display \n 9.exit \n\n");
        printf("enter your choice:\n");
scanf("%d",&choice);
switch(choice )
{
    case 1:
    printf("insert value for creation of list \n");
    scanf("%d",&n);
    add(n);
            break;
    case 2:
    printf("enter value to insert begining of list:\n");
    scanf("%d",&k); 
            insertBegin(k);
            break;
    case 3:
    printf("enter value to insert at end:\n");
    scanf("%d",&i);
            insertEnd(i);
            break;
    case 4:
    printf("enter the values where you want to insert node:\n");
    scanf("%d %d",&pos1,&pos2 );
    printf("enter value to be inserted \n");
    scanf("%d",&a);
    insertBetween(a,pos1 ,pos2 );
            break;
    case 5:
    printf(" deletion at begining: \n");
    removeBeginning(); 
            break;
    case 6:
    printf(" deletion at end:");
    removeEnd();
            break;
    case 7:
    printf("enter the value to be deleted:\n");
    scanf("%d",&val);
    removeSpecific(val);
            break;
    case 8:
    display();
            break;
    default :
    exit(0);
}}
}