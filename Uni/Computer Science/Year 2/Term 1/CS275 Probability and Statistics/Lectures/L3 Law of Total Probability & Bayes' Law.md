## The Law of Total Probability 

Often an event E is hard to compute directly, but easy once we know which scenario F, occured. If $F_{1},F_{2},\dots,F_{n}$ partition $\Omega$ (pairwise disjoint) then E splits into disjoint slices $E \cap F$  

$$ P\{E\} = \sum_{i=1}^{n} P\{E \mid F_{i}\} P\{F_{i}\}$$

This also works when everything is conditioned on an extra event G:

$$^{3}a to do rn$$

## Bayes' Law (Inverting Conditioning)

Suppose we know the forward probability $P( E \mid F)$ (e.g. probabilitiy of a positive test given disease) and want the inverse probability $P(F\mid E)$  (probability of disease given a posiitve test). Since $P(F \cap E) = P(E\mid F) P(F)$ combining with the Law of Total Probability gives Bayes' Law

