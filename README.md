#include <stdio.h>
int main() {
int i,n;
float
clarity,communication,class_control,interaction,teaching_methods,total,avg;
char evaluation[30];
printf("Enter number of students:");
scanf("%d",&n);
for(i=1;i<=n;i++)
{ printf("Enter the rating from 1to 10 for each point:\n");
printf("Clarity:");
scanf("%f",&clarity);
printf("Communication:");
scanf("%f",&communication);
printf("Class control:");
scanf("%f",&class_control);
printf("Interaction with students:");
scanf("%f",&interaction);
printf("Teaching methods:");
scanf("%f",&teaching_methods);
total= clarity+communication+class_control+interaction+teaching_methods;
avg= total/5;
printf("Average rating gave by the student:%f\n", avg);
if(avg>=9)
{
printf("evaluation=Excellent\n");
}
else if(avg>=7)
{
printf("evaluation=Very good\n");
}
else if(avg>=5)
{
printf("evaluation=Average\n");
}
else
{
printf("evaluation=Below average\n");
}
}
return 0;
}
