Trying to think of an algorithm for deciding whether or not to show code completions.

## Abstract Nonsense

Abstractly, this probability is

![\sum_{i}{{P(m_i)}\over{f(i)}}](http://rogercortesi.com/eqn/tempimagedir/eqn4916.png)

where <i>m<sub>i</sub></i> is the <i>i</i> th match in the code completion list.

<i>i.e.</i> the probability that one of our matches is actually what the user wanted, is the sum of the probabilities of the individual matches, weighted by their distance from the top of the list [we would want f(x) to be piecewise, so that matches above the "fold" are treated _far_ more favourably than those below the fold].


## More Concrete Observations

The number of matches in the list divided by the number of possible items in total is a rough (but useful) indicator. The converse is more intuitive: if there's a lot of matches, then the probability that any *one* of them is the correct one is perhaps going to be small (we have to be careful here since, as stated earlier, those matches below the fold are rather useless.

## P(m<sub>i</sub>)

It's best to view this as a function of the match string and the query string. Without knowing anything about the characters themselves, just the lengths of the strings reveal an awful lot.

Let M be the length of the match string, and let Q be the length of the query string. Let's assume we're just doing prefix matching and so Q < M. Let's define X = M - Q.

A P(m<sub>i</sub>) is inversely proportional to X. The smaller X is, the closer we are to a full match (at X = 0), which should obviously have P(m<sub>i</sub>) = 1. The larger X is, the more uncertain we are.

## What we have to work with

So this is what we have to work with. Any solution should probably use all of them (`N` might only get used as an upper bound in a summation, but that counts!).

    M_i              the length of the ith match
    N                the number of matches in our list
    P                the total size of our "population". Importantly, this is **not** dependent on the query string!!! The total number of vaguely relevant items in our database, basically.
    F                the "fold" -- how many items get shown in one go. Might be an idea to make this variable at some point... (but that's nothing to do with any of the other material on this page!)
    Q                the length of the query string (the word fragment that the user currently has their cursor next to)