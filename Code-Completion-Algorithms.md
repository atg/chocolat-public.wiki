Trying to think of an algorithm for deciding whether or not to show code completions.

## Abstract Nonsense

Abstractly, this probability is

![\sum_{i}{{P(m_i)}\over{f(i)}}](http://rogercortesi.com/eqn/tempimagedir/eqn4916.png)

where <i>m<sub>i</sub></i> is the <i>i</i> th match in the code completion list.

<i>i.e.</i> the probability that one of our matches is actually what the user wanted, is the sum of the probabilities of the individual matches, weighted by their distance from the top of the list [we would want f(x) to be piecewise, so that matches above the "fold" are treated _far_ more favourably than those below the fold].


## More Concrete Observations

The number of matches in the list is a rough (but useful) indicator. The converse is more intuitive: if there's a lot of matches, then the probability that any *one* of them is the correct one is perhaps going to be small (we have to be careful here since, as stated earlier, those matches below the fold are rather useless.

We can refine this by taking the number of matches in the list *divided by the number of possible items in total*.