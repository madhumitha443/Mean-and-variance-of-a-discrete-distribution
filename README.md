**EXP:1 Mean and variance of a discrete distribution**

Aim:

To find mean and variance of arrival of objects from the feeder using probability distribution

Software Required:

Python and Visual components tool

Theory:
 
The expectation or the mean of a discrete random variable is a weighted average of all possible values of the random variable. The weights are the probabilities associated with the corresponding values. It is calculated as,

The variance of a random variable shows the variability or the scatterings of the random variables. It shows the distance of a random variable from its mean. It is calculated as

Procedure :

1.Construct frequency distribution for the data

2.Find the probability distribution from frequency distribution.

3.Calculate mean using

4.Find

5.Calculate variance using
~~~
Program:
Name: Madhumitha R
Register Number: 212225230158
import numpy as np
L=[int(i) for i in input().split()]
N=len(L); M=max(L) 
x=list();f=list()
for i in range (M+1):
    c = 0
    for j in range(N):
        if L[j]==i:
            c=c+1
    f.append(c)
    x.append(i)
sf=np.sum(f)
p=list()
for i in range(M+1):
    p.append(f[i]/sf) 
mean=np.inner(x,p)
EX2=np.inner(np.square(x),p)
var=EX2-mean**2 
SD=np.sqrt(var)
print("The Mean arrival rate is %.3f "%mean)
print("The Variance of arrival from feeder is %.3f "%var) 
print("The Standard deviation of arrival from feeder is %.3F "%SD)
~~~
Output :
<img width="1200" height="686" alt="image" src="https://github.com/user-attachments/assets/f634b70e-e50f-4631-8d1a-d1f9d9e81cdd" />
<img width="932" height="180" alt="image" src="https://github.com/user-attachments/assets/7d6dfb2d-cf7a-463e-b14d-fbefcb6130fb" />

Results:

The mean and variance of arrivals of objects from feeder using probability distribution are calculated.
