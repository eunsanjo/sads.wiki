Welcome to the sads wiki!
**4. Update Worldmap using Naive Bayes Classifier**  
When examining one pixel of the worldmap 20 times, the result should be different when [road, obstacle]=[5,15]  and [road, obstacle]=[15,5]. It is also important to consider the reliability of the examining when the pitch and roll are large. Considering these, the Naïve Bayesian classification can be a good way.

Let $x_n$ be the examining for a pixel in a world map.

Examining n times,  
$$ (P(road\mid x_1,x_2,..,x_n ) > P(not\,road\mid x_1,x_2,..,x_n ))  $$
It is a road.

Since each Examining is independent,

$$ P(road\mid x_1,x_2,..,x_n )={{P(road)P(x_1,x_2,..,x_n\mid road)}\over P(x_1,x_2,..,x_n)} $$  

$$ P(x_1,x_2,..,x_n\mid road) = P(x_1\mid road)..P(x_n\mid road) $$  
$$ P(x_n\mid road)=p_n,\;P(x_n\mid not\,road)=1-p_n=q_n  $$  
$$ {P(road\mid x_1,x_2,..,x_n ) \over P(not\,road\mid x_1,x_2,..,x_n )} = {{P(road)\,p_1..p_n}\over{P(not\,road)\,q_1,..q_n}} > 1$$  

If it is greater than 1, it is road.  

'$p$' is depending on the condition of the rover. For example, you can reduce $p$ if you have a bigger roll or pitch, and you can give a bigger $p$ at close range to your car.