
## Building blocks: $\Omega$ and $E$

Every probability model starts with a well defined experiment whose outcome is unsure:

- Sample Space ($\Omega$): The set of all possible outcomes of the experiment. Each individual outcome $\omega \in \Omega$ is a sample point
	- Discrete $\Omega$ : Finite or countably infinite outcomes. Example: Rollign two six-sided dice gives $\Omega = \{(i,j): 1\leq i,j \leq 6\}$ with $\lvert \Omega \rvert$ = 36
	- Continuos $\Omega$: Uncountably infinite outcomes, typically an interval or region. Example: Throwing a dart at $[0,1]$ gives $\Omega = [0,1]$ where all outcomes lie inbetween this range and at any point the P(E) = 0
- Event (E): Any subset of the sample space ($E\subseteq\Omega$). Event E occurs if the experiment's outcome $\omega$ satisifies $\omega \in E$
- Mutually Exclusive & Partitions: Events $E_{1},E_{2}$ are mutually exclusive (disjoint) if $E_{1}\cap E_{2}=\emptyset$. Events $E_{1},\dots,E_{n}$ partition F if they are pairwise mutually exclusive ($E_{i} \cap E_{j} = \emptyset \text{ for } i\neq j$)
 - The union of all $E_i = F$ given they are mutually exclusive

## Three Probability Axioms

A probability function P{$\cdot$} assigns a real number to every event $E\subseteq \Omega$ satisfying:
- 1. Non-negativity: $P\{E\}\geq 0$ for every event $E$
- 2. Normalization: $P\{\Omega\} = 1$
- 3. Countable Additivity: For pairwise mutually exclusive events $E_{1},E_{2},\dots$ $$P\left\{\bigcup_{i=1}^{\infty}\right\} = \sum_{i=1} ^{\infty}P\{E_{i}\}$$

### Why are basic rules missing

Rules such as $P(\emptyset) = 0$ are missing because axioms are kept minimal, we can prove such things with the existing axioms 

## Discrete vs Continuos Intuition

- Fair 6 Sided Die (Discrete): Each outcome has probability $\frac16$ . By Axiom 3, $P\{roll\leq 3\}=P\{1\}+P\{2\}+P\{3\} = \frac 16 = \frac 12$.
- Uniform Dart on $[0,1]$(Continuous): Probability is proportional to interval lenght. Thus $P\{dart \in [0,0.3]\} = 0.3$ whereas for a single point, P(dart = 0.3) = 0 because $[0.3,0.3]$ has length 0

## Inclusion-Exclusion & The Union Bound

When $E\cap F \neq \emptyset$, write $E \cup F = E \cup (F \cap \bar E) \text{ and } F = (E \cap F) \cup (F \cap \bar E)$ as disjoint unions. Applying Axiom 3 twice yields: $$P\{E\cup F\} = P\{E\} + P\{F\} - P\{E\cap F\}$$
Since Axiom 1 guarantees $P\{E\cap F \geq 0\}$, dropping the subtracted overlap gives the Union Bound (Boole's Inequality)$$P\left( \bigcup_{i=1}^{\infty} E_i \right) \leq \sum_{i=1}^{\infty} P(E_i)$$
## Knowledge Check 

> [!question]- **Concept Check:** Suppose A and B are events in a continuous sample space with $P(A) = 0.4 \text{ and } P(B) = 0.7$ .Can A and B be mutually exclusive, even if we make the distribution biased/unfair? Why or why not?
> You cannot, this is because they sum of the two probabilities merge so there must exists some overlap. 



2. **Mini-Practice:** Three servers crash with probabilities , , and in a given hour, with unknown dependence. What is the tightest guaranteed upper bound on the probability that at least one server crashes?

## Practice Questions

1. E = {Even} = {2,4,6}, F = {prime} = {2,3,5} the union of the two is {2,3,4,5,6} = 5/6
2. If $E\subseteq F$ then, P(E) $\leq$ P(F) with axiom 3 If E $\subseteq$ F then F = $E \cup G$  in which G is the remainding F, that means that P(E) must be larger than P(F) as P(F) = P(E) + P(G)
3. 3-1.2 = 1.8 so 1.8/4 , P(X=2) = 0 because it is continuos 