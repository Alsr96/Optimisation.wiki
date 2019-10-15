It is a type of single solution deterministic algorithm.
### Algorithm
1. Initialise a solution 'x' within the domain and an exploration radius 'r'.
2. All the variables are perturbed 1 by 1. The radius is added to each variable 1 by 1 and the new solution is evaluated, if the solution is better the best solution is updated else the other solution in the opposite direction along the same variable is checked.
3. The above process is done for all variables, if the solution doesn't improve the radius is halved.
4. The process is repeated till the end condition is met.

### Tests on standard functions

1. Effect of reduction factor:

From the algorithm we can see that the radius is reduced by half if a good solution is not found after perturbing all the variables. Instead of multiplying 0.5 we can vary it between 0 and 1 and see its effects.

The algorithm was tested on 50D Rastrigin, 50D Michalewicz and 50D Schwefel for reduction factors 0.01 to 0.99 with an increment of 0.01. The algorithm was run 30 times for each set of parameters.

![rfactorvsmin](https://user-images.githubusercontent.com/45761038/66810318-eddd2680-ef26-11e9-8d67-35ed8cd03432.jpg)

![schminvsr](https://user-images.githubusercontent.com/45761038/66810384-1107d600-ef27-11e9-84a5-f65d5e1ee0df.jpg)

![michminvsr](https://user-images.githubusercontent.com/45761038/66810459-38f73980-ef27-11e9-9304-5c0a3a7b0317.jpg)

![rfactorvsconv](https://user-images.githubusercontent.com/45761038/66810904-1154a100-ef28-11e9-9da9-3c8034144c76.jpg)

We can observe that there are certain reduction factors which give very good performance, they are very specific to the problem.

2. Effect of randomness

Instead of just adding the exploration radius to each variable we can also add a random number sampled from a normal distribution of mean 0 and standard deviation as the exploration radius.

* Rastrigin
![s_r rastrigin min](https://user-images.githubusercontent.com/45761038/66811992-f1be7800-ef29-11e9-9c44-c5f6c7b8e831.jpg)

* Schwefel
![s_r schwefel min](https://user-images.githubusercontent.com/45761038/66811995-f4b96880-ef29-11e9-9c15-46040b2bbbdb.jpg)

* Michalewicz
![s_r michalewicz min](https://user-images.githubusercontent.com/45761038/66812000-f71bc280-ef29-11e9-9620-fb0f12355a63.jpg)

The minimums found were much better with the randomness but it takes more time to converge. The effect of reduction factor is reduced.

3. Increasing radius

In the algorithm the radius always decreases, adding a method of increasing the radius can improve the exploration.

Blue: standard S, Red: S with randomness, Yellow: S with randomness and increasing radius
* Rastrigin
![s_comp_rast](https://user-images.githubusercontent.com/45761038/66812918-af963600-ef2b-11e9-8e34-f90e3287d6d8.png)

* Schwefel
![s_comp_sch](https://user-images.githubusercontent.com/45761038/66812922-b2912680-ef2b-11e9-8d90-3e15479870c3.png)

* Michalewicz
![s_comp_mich](https://user-images.githubusercontent.com/45761038/66812932-b45aea00-ef2b-11e9-8738-cffe056ecb67.png)