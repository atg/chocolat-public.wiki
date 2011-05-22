Trying to think of an algorithm for deciding whether or not to show code completions. Abstractly, this probability is

![\sum_{i}{{P(m_i)}\over{f(i)}}](http://rogercortesi.com/eqn/tempimagedir/eqn4916.png)

where <i>m<sub>i</sub></i> is the <i>i</i> th match in the code completion list.

_ie_ the probability that one of our matches is actually what the user wanted, is the sum of the probabilities of the individual matches, weighted by their distance from the top of the list [we would want f(x) to be piecewise, so that matches above the "fold" are treated _far_ more favourably than those below the fold].