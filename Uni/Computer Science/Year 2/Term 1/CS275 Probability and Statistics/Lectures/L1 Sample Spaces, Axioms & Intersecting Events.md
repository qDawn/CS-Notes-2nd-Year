
## Building blocks: $\Omega$ and $E$

Every probability model starts with a well defined experiment whose outcome is unsure:

- Sample Space ($\Omega$): The set of all possible outcomes of the experiment. Each individual outcome $\omega \in \Omega$ is a sample point
	- Discrete $\Omega$ : Finite or countably infinite outcomes. Example: Rollign two six-sided dice gives $\Omega = \{(i,j): 1\leq i,j \leq 6\}$ with $\lvert \Omega \rvert$ = 36
	- Continuos $\Omega$: Uncountably infinite outcomes, typically an interval or region. Example: Throwing a dart at $[0,1]$ gives $\Omega = [0,1]$ where all outcomes lie inbetween this range and at any point the P(E) = 0
- Event (E): Any subset of the sample space ($E\subseteq\Omega$). Event E occurs if the experiment's outcome $\omega$ satisifies $\omega \in E$
- Mutually Exclusive & Partitions: Events $E_{1},E_{2}$ are mutually exclusive (disjoint) if $E_{1}\cap E_{2}=\emptyset$. Events $E_{1},\dots,E_{n}$ partition F if they are pairwise mutually exclusive ($E_{i} \cap E_{j} = \emptyset \text{ for } i\neq j$)
 - The union of all $E_i = F$ given they are mutually exclusive

## Three Probability Axioms

