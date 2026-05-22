#include<stdio.h>
int main()

{
    int num,i, flag;
    printf(" ENTER YOUR NUMBER: ");
    scanf("%d",&num);

   if(num == 0 || num == 1)
   {
       flag =1;
   }

   for( i =2 ; i<=num/2 ; i++)
   {
       if (num % i==0 )
       {
           flag =1;
           break;
       }
   }
   if (flag==0)
   {
       printf(" prime NUMBER: %d",num);
   }
   else
   {
       printf(" not prime NUMBER: %d",num);
   }


return 0;
}


