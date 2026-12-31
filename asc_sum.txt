#include<stdio.h>
void asc_sum(int [],int);//function declaration

int main()
{	
	int n=0;
	printf("\n How many numbers do you want?");
	scanf("%d",&n);
	int a[n],i=0;
	for(i=0;i<n;i++)
	{
		printf("\n Enter a[%d]: ",i);
		scanf("%d",&a[i]);
	}
	asc_sum(a,n);//function call
	return 0;
}
 void asc_sum(int m[],int x)
{
	int i=0;
	int j=0;
	int temp=0;
	for(i=0;i<x;i++)
	{
		for(j=i+1;j<x;j++)
		{
			if(m[i]>m[j])
			{
				temp=m[i];
				m[i]=m[j];
				m[j]=temp;	
			}
		}
	}	
	printf("\n The ascending order is:");
	for(i=0;i<x;i++)
	{
		printf("\n %d",m[i]);		
	}	
}





