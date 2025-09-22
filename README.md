# sum-of-the-elements-in-list
list=list(map(int,input("enter the list items:").split()))
n=len(list)
sum=0
for i in range(0,n):
    sum+=list[i]
print("the sum of elemnts in list",sum)
