#include<stdio.h>
int main()
{
   int math,scie;
    printf("Enter 1 if He passed MATHS otherwise Enter 0:");
    scanf("%d",&math);
    printf("Enter 1 if He passed SCIENCE otherwise Enter 0:");
    scanf("%d",&scie);
    if(math && scie == 1)
    {
        printf("\nGift of 45/- price\n");
    }
    else if((math == 1 && scie == 0)||(math == 0 && scie == 1))
    {
        printf("\nGift of 15/- price\n");
    }
    else
        printf("\nGift of 00/- price\n");
  return 0;
}

