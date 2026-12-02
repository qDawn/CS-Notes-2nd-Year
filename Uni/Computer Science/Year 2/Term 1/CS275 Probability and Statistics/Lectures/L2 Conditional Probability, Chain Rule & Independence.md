## Conditional Probability: Shirnking the sample space

When we learn that event F has occurred (P{F} > 0), F becomes our new universe. Any sample point outside F is ruled out, and we divide by P(F) so the new probabilities sum to 1:
$$P(E\mid F) = \frac{P(E \cap F)}{P(F)}$$
$\newcommand{\indep}{\perp\!\!\!\perp}$

### Example - Two foals Problem

A horse couple has two foals, each independently equally likely to be a colt(C) or filly(F):
$\Omega = \{C C,CF,FC,FF\}$ 

Given at least on foal is a colt ($F=\{C C,CF,FC\}$), what is the P(both colts $\mid$ at least 1 colt)?
$$P((CC)\mid\{C C,CF,FC\}) = \frac{\frac{1}{4}}{\frac{3}{4}}= \frac{1}{3}$$
## Chain Rule

Rearranging P(E$\mid$F) gives $P(E \cap F) = P(E\mid F)P(F)$. Iterating across n events yields:
$$P\left\{ \bigcap_{i=1}^{n} E_i \right\}
= P\{E_1\} \cdot P\{E_2 \mid E_1\} \cdot P\{E_3 \mid E_1 \cap E_2\} \cdots
P\left\{ E_n \,\middle|\, \bigcap_{i=1}^{n-1} E_i \right\}$$

## Independence: Formal, Pairwise, Mutual & Conditional

- Independence (E$\indep$F): Formally, $P(E \cap F) = P(E)P(F)$ . Intuitively (for P(F) > 0), $P(E\mid F)=P(E)$, knowing F occurred does not change the probability of E.
- Two-Dice Example: Roll two fair dice. Let
	- $E_{1}=\{D_{1}-D_{2} = 3 \} = \{(1,4),(4,1),(2,5),(5,2),(3,6),(6,3)\}, (P(E_{1}) = \frac{1}{6})$
	- $E_{2}= \{D_{2}=4\},\{ P(E_{2}) = \frac{1}{6} \}$ . Subce $E_{1}\cap E_{2}=\{(1,4)\}$ has probability $\frac{1}{36}=\frac{1}{6} \cdot \frac{1}{6}, E_{1} \indep E_{2}$ ,By contrast $D_{1}-D_{2} = 4\text{and} D_{2}=4$ have empty intersection, so they are dependent
- Pairwise vs Mutual independence: $A_{1},\dots A_{n}$ are pairwise independent if $P(A_i \cap A_j) = P(A_i)P(A_j)$ for all $i \neq j$. They are mutually independent if every subset $S \subseteq \{1,\dots,n\}$ satisfies $P(\bigcap_{i\in S} A_i) = \Pi_i\in S P(A_i)$. Pairwise does not imply mutual!
- Conditional Independence: E and F are conditionally independent given G (P{G}) > 0 if $P(E \cap F \mid G) = P(E\mid G)P(F \mid G)$. Unconditional independence does not imply condittional independence. 

