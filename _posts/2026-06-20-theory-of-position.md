---
layout: article
title: A Formal Theory of Position and Its Dimensions
custom_css: article.css
include_mathjax: true
publish: true
---
## Introduction
In the [universal decision-making framework](https://diogenesanalytics.com/blog/2026/03/05/universal-decision-making-framework) developed previously, action is evaluated in terms of its effect on position:

$$
U(P) = A(P) - T(P) + D^+(P) - D^-(P)
$$

In that formulation, position $P$ is the central object of decision-making. It represents the current state of the agent, while the utility function $U(P)$ evaluates the desirability of that state.

Before a position can be evaluated, however, a more fundamental question must be answered:

> **What information actually constitutes a position?**

This question is deceptively difficult because the world contains vastly more information than is relevant to decision-making.

Let

$$
\Omega
$$

denote the complete state of reality.

The world contains every fact about the current situation: physical properties, historical events, measurements, relationships, and countless other details. Only a small fraction of this information, however, is relevant to determining whether the agent is winning or losing.

We therefore distinguish between the complete world state and the information that is actually relevant for decision-making.

Let

$$
\omega = r(\Omega)
$$

denote the complete **decision-relevant information** extracted from the world.

The object $\omega$ represents the ideal position. It contains all information required to correctly evaluate the current state and determine the consequences of possible actions.

An actual agent, however, never has direct access to $\omega$. Instead, it operates using an approximation:

$$
P
$$

constructed from whatever information is currently available.

Decision-making therefore becomes a continual process of refining both the agent's representation of the world ($P$) and its method of evaluating that representation ($U$):

$$
P \rightarrow \omega,
\qquad
U \rightarrow U^*
$$

where $U^*$ represents the ideal evaluation function that would correctly evaluate the complete decision-relevant state.

If the ideal evaluation function were known, then improving the representation of position alone would cause the evaluation to converge:

$$
\lim_{P \to \omega} U^*(P) = U^*(\omega)
$$

This expression represents the pure **representation problem**: given a perfect evaluator, how accurately can the agent approximate the true position?

In reality, however, agents generally possess neither complete information nor a perfect evaluation function. Their decision process involves simultaneously improving both:

$$
\lim_{\substack{
P \to \omega \\
U \to U^*}
}
\lvert U(P)-U^*(\omega) \rvert = 0
$$

This expression represents the broader learning problem: accurate decision-making requires both an increasingly complete representation of the relevant state *and* an increasingly accurate method for evaluating that state.

This article concerns the first half of this problem.

It does **not** ask how utility should be computed. Instead, it asks a prior question:

> **What information must a position contain before it can be meaningfully evaluated?**

A common approach is to represent position as a collection of measurable variables,

$$
P = (x_1, x_2, \dots, x_n)
$$

but these variables are not the position itself. They are merely one possible **encoding** of the underlying information.

Let

$$
e(P)
$$

denote an arbitrary encoding of position.

Different encodings may employ different variables, units, or coordinate systems while preserving exactly the same decision-relevant information. The essential question is therefore not whether two representations use the same variables, but whether they preserve the same meaningful distinctions about the state.

Consequently, the central problem is not:

> Which variables should be included?

but:

> **Which information is fundamentally necessary, and which information is merely a redundant representation?**

This distinction separates two independent problems.

The first is the **representation problem**:

> What information constitutes position?

The second is the **evaluation problem**:

> How should utility be assigned to that position?

The present article addresses only the first problem. The second will be considered in future work.

To develop a principled criterion, we require a domain in which the relevant information can be identified exactly. The game of [Wordle](https://en.wikipedia.org/wiki/Wordle) provides such an environment. Because every state, action, and update rule is explicitly specified, competing representations of position can be tested directly rather than justified by intuition alone.

The goal of this article is to derive a general criterion for identifying the fundamental dimensions of position. The central claim is that position is not defined by the measurements we choose to record, but by the decision-relevant information that an agent must preserve in order to distinguish meaningful states of the world.

## The Problem of Identifying Position
Identifying candidate variables is easy.

Identifying **fundamental** variables is not.

In most real-world domains there is no shortage of measurements that appear relevant to decision-making. Financial systems contain hundreds of economic indicators. Biological systems contain thousands of measurable quantities. Human decision-making depends on an enormous collection of observations, beliefs, experiences, and environmental factors.

The challenge is therefore not generating possible descriptions of a state.

The challenge is determining which information is genuinely fundamental.

For example, a person's financial position might be described using:

$$
P =
(
\text{income},
\text{savings},
\text{assets},
\text{debt},
\text{credit score},
\text{net worth},
\dots
)
$$

A health position might be represented by:

$$
P =
(
\text{weight},
\text{blood pressure},
\text{fitness},
\text{diet},
\text{sleep},
\dots
)
$$

A strategic position might include:

$$
P =
(
\text{resources},
\text{opportunities},
\text{constraints},
\text{relationships},
\dots
)
$$

Each of these representations appears reasonable. Each contains information that may be useful for decision-making.

However, usefulness alone does not imply that a quantity is a fundamental component of position.

Some quantities represent information that is essential. Others merely summarize information already present elsewhere. Some are derived from more fundamental variables. Others correlate with desirable outcomes without actually describing the underlying state.

A proposed dimension of position therefore typically falls into one of four categories:

1. **Fundamental information**, required to distinguish meaningful states.
2. **Derived information**, computed from more fundamental quantities.
3. **Predictive indicators**, which correlate with outcomes without representing the underlying state.
4. **Redundant representations**, which encode information already contained elsewhere.

For example, net worth may be an extremely useful financial quantity, yet it is computed from assets and liabilities. A credit score may predict future financial success, but it is itself derived from historical financial behavior. Likewise, in information-based games such as Wordle, quantities such as entropy or the number of remaining candidates provide valuable summaries of the state while discarding information about the underlying hypothesis space.

The difficulty is therefore not proposing candidate dimensions.

The difficulty is determining which information is **irreducible**.

Given a proposed representation,

$$
P =
(x_1,x_2,\dots,x_n),
$$

how can we determine whether each component represents genuinely fundamental information, or whether it is simply another way of describing information already contained elsewhere?

This is the central methodological problem addressed in this article:

> **Given a proposed representation of position, how can we determine whether it preserves the information that is fundamentally required for decision-making?**

Answering this question requires a domain in which the complete decision-relevant information is known exactly. Most real-world systems do not satisfy this requirement.

The game of Wordle does.

Because every state, action, and observation is explicitly specified, Wordle provides a controlled environment in which competing hypotheses about the representation of position can be tested directly.

## Wordle as a Fully Specified Decision System
To determine what information is necessary for a position, we require a system where the evolution of information can be described exactly. Wordle provides such an environment.

At the beginning of a game of Wordle, the agent knows only that the hidden solution is a valid five-letter word.

Let:

$$
\mathcal C
$$

denote the finite set of **all valid candidate words**.

The hidden solution is:

$$
c^* \in \mathcal C
$$

At the beginning of the game, the agent has no information that distinguishes one candidate from another. Every word is therefore considered possible:

$$
S_0 = \mathcal C
$$

As the game progresses, guesses eliminate candidates that are inconsistent with the observed feedback. At time $t$, the remaining hypothesis space is:

$$
S_t \subseteq \mathcal C
$$

where each element of $S_t$ represents a candidate word that remains consistent with every observation obtained so far.

Since every possible information state is simply a subset of the candidate dictionary, the collection of all possible information states is the power set of $\mathcal C$:

$$
\mathcal S = 2^{\mathcal C}
$$

Each element of $\mathcal S$ therefore represents one possible **information state** of the agent—that is, one possible collection of candidate words consistent with the observations obtained so far.

To make this concrete, suppose:

$$
\mathcal C =
\{
\text{CRANE},
\text{STAIN},
\text{PLANE}
\}
$$

Then
$$
2^{\mathcal C} =
\left\{
\begin{aligned}
&
\emptyset,\\
&
\{\text{CRANE}\},\\
&
\{\text{STAIN}\},\\
&
\{\text{PLANE}\},\\
&
\{\text{CRANE},\text{STAIN}\},\\
&
\{\text{CRANE},\text{PLANE}\},\\
&
\{\text{STAIN},\text{PLANE}\},\\
&
\{\text{CRANE},\text{STAIN},\text{PLANE}\}
\end{aligned}
\right\}
$$

The current information state

$$
S_t
$$

is therefore one particular element of the state space

$$
\mathcal S
$$

Notice that the hidden solution itself never changes.

Throughout the game,

$$
c^*
$$

remains fixed.

What changes is the agent's information about that hidden solution. Each observation reduces uncertainty by eliminating candidate words that are inconsistent with the evidence accumulated so far.

The agent interacts with the system by selecting actions.

A guess is an action:

$$
a_t \in\mathcal C
$$

After playing $a_t$, the environment returns a feedback pattern comparing the guess with the hidden solution.

This feedback is generated by the observation function

$$
y_t = g(c^*, a_t)
$$

where:

$$
g:\mathcal C\times\mathcal C
\rightarrow
\{\text{🟩},\text{🟨},\text{⬛}\}^{5}
$$


maps a hidden word and a guess to the familiar five-tile Wordle response and:

* 🟩 indicates correct letter in correct position
* 🟨 indicates correct letter in incorrect position
* ⬛ indicates letter not present in the target word

Unlike a scalar reward or score, this observation is structured information. Each tile indicates whether the corresponding letter is correctly positioned, present elsewhere in the word, or absent from the hidden solution.

For example, if

$$
c^* = \text{CRANE}
$$

then different guesses produce different observations:

$a_t = \text{CRANE}$


    
![svg](/assets/images/2026-06-20-theory-of-position_files/2026-06-20-theory-of-position_7_0.svg)
    


$a_t = \text{STAIN}$


    
![svg](/assets/images/2026-06-20-theory-of-position_files/2026-06-20-theory-of-position_9_0.svg)
    


$a_t = \text{PLANE}$


    
![svg](/assets/images/2026-06-20-theory-of-position_files/2026-06-20-theory-of-position_11_0.svg)
    


This feedback pattern is the observation:

$$
y_t=g(c^*,a_t)
$$

The observation is not the hidden word itself. Instead, it provides information that separates possible hidden worlds into those that are consistent with the observation and those that are not.

The feedback pattern is therefore a representation of information, not the information itself.

To understand what information the observation contains, we ask:

> **Which possible hidden words would have produced this same information if they were the true solution?**

Again consider the actual hidden word:

$$
c^*=\text{CRANE}
$$

and the guess:

$$
a_t=\text{STAIN}
$$

As we have seen this produces the feedback pattern:


    
![svg](/assets/images/2026-06-20-theory-of-position_files/2026-06-20-theory-of-position_13_0.svg)
    


This is the observed feedback:

$$
y_t = g(\text{CRANE},\text{STAIN})
$$

At this point, the agent does not know that the hidden word is CRANE. It only knows the information encoded by this observation.

Now consider another possible word as the *potential hidden word*:

$$
c^* = \text{PLANE}
$$

If PLANE were the hidden solution, the same guess ($a_t = \text{STAIN}$) would produce:


    
![svg](/assets/images/2026-06-20-theory-of-position_files/2026-06-20-theory-of-position_15_0.svg)
    


The resulting observation contains the same relevant constraints:

* the same letters are known to exist 
* the same letters are known to be absent
* the same positional restrictions are preserved

Therefore, from the perspective of the agent, CRANE and PLANE remain indistinguishable after this observation.

Both hidden worlds are consistent with the information revealed by the feedback.

Now consider:

$$
c^* = \text{BRICK}
$$

which with the same guess ($a_t = \text{STAIN}$) produces:


    
![svg](/assets/images/2026-06-20-theory-of-position_files/2026-06-20-theory-of-position_17_0.svg)
    


This feedback contains different information.

It implies a different set of possible hidden words:

* different letters are present
* different letters are absent
* different constraints are imposed

Therefore, BRICK belongs to a different information class and can be eliminated.

The important distinction is that candidates are **not retained because their raw feedback patterns are visually identical**. They are retained because the feedback patterns contain equivalent information about the hidden state.

To formalize this, define an information extraction function:

$$
I(y)
$$

which maps an observation into the information contained within that observation.

For two observations:

$$
y_1, y_2
$$

we define an information equivalence relation:

$$
E(y_1,y_2) =
\begin{cases}
1,
&
I(y_1)=I(y_2)
\\
0,
&
\text{otherwise}
\end{cases}
$$

Thus, two observations are equivalent only when they preserve the same information about the hidden state.

The equality is therefore not:

$$
y_1 = y_2
$$

because two representations may differ while preserving the same information.

Instead, the relevant condition is:

$$
I(y_1) = I(y_2)
$$

or equivalently:

$$
E(y_1, y_2) = 1
$$

Returning to Wordle, suppose the observed feedback is:

$$
y_t = g(c^*, a_t)
$$

Now consider an arbitrary candidate:

$$
c \in S_t
$$

If $c$ were actually the hidden solution, the same guess would produce the hypothetical observation:

$$
g(c, a_t)
$$

The candidate survives exactly when this hypothetical observation contains the same information as the actual observation:

$$
E(g(c, a_t), g(c^*, a_t)) = 1
$$

Candidates failing this information-equivalence condition are removed from the hypothesis space.

Consequently, the transition function that allows us to update $S_t$ to $S_{t+1}$ is defined as:

$$
S_{t+1} = F(S_t, a_t)
$$

where:

$$
F(S_t, a_t) =
\left\{
c\in S_t
\;\middle|\;
E(g(c,a_t),g(c^*,a_t))=1
\right\}
$$

The transition therefore consists of filtering the current hypothesis space according to the information revealed by the latest observation.

Repeated application of this update rule generates a monotone refinement process:

$$
S_0
\supseteq
S_1
\supseteq
S_2
\supseteq
\cdots
\supseteq
S_T,
\qquad
\lvert S_T \rvert = 1
$$

Equivalently, the evolution of the system may be viewed as a deterministic process over the state space:

$$
\mathcal S = 2^{\mathcal C}
$$

where each action uniquely determines the next position:

$$
S_t \xrightarrow{a_t} S_{t+1}
$$

The mathematical structure of the Wordle environment is now completely specified. Every world state, observation, information transformation, and state transition can be computed exactly.

This makes Wordle an ideal laboratory for studying the representation problem introduced in the previous section. Rather than relying on intuition, we can directly test competing hypotheses about what information must be preserved in order to represent position.

The remaining question is therefore no longer how the game evolves, but how its information should be represented.

In the next section, we use this fully specified model to evaluate competing candidate representations of position and determine which information is fundamental, and which is merely a redundant description of the same underlying state.

## A Criterion for Sufficient Representation
The Wordle model gives us a completely specified information state:

$$
S_t\in\mathcal S
$$

and a deterministic transition function:

$$
S_{t+1} = F(S_t,a_t)
$$

We can now use this system to test proposed representations of the information state.

Suppose we attempt to represent an information state using some function

$$
R:\mathcal S\rightarrow\mathcal R
$$

where $R(S)$ is a potentially compressed representation of the underlying state $S$.

The purpose of such a representation is to discard information that is unnecessary while preserving information that is relevant to the future evolution of the system.

This creates a fundamental requirement.

Suppose two information states,

$$
S_A,S_B\in\mathcal S
$$

have the same representation:

$$
R(S_A) = R(S_B)
$$

The representation is therefore treating these two states as indistinguishable.

This is valid only if the information discarded by $R$ can never affect the subsequent evolution of the system.

To test this, consider applying the same action $a$ to both states. The resulting information states are

$$
F(S_A, a)
$$

and

$$
F(S_B, a)
$$

If the representation has preserved all information relevant to the evolution of the system, then these successor states must remain indistinguishable under the same representation:

$$
R(F(S_A, a)) = R(F(S_B, a))
$$

Therefore, a representation is sufficient with respect to the transition dynamics if

$$
R(S_A) = R(S_B) \quad\Longrightarrow\quad R(F(S_A, a)) = R(F(S_B, a))
$$

for every pair of states $S_A,S_B\in\mathcal S$ and every admissible action $a$.

This condition says something important.

The representation does **not** necessarily need to preserve the complete state itself. Two different states may legitimately share the same representation if no future action can cause their relevant behavior to diverge.

What matters is whether the information discarded by the representation can affect what happens next.

Conversely, a representation fails if we can find two states for which

$$
R(S_A) = R(S_B)
$$

but, for some action $a$,

$$
R(F(S_A, a)) \neq R(F(S_B, a))
$$

Such a pair constitutes a **counterexample** to the representation.

The two states are indistinguishable according to $R$, yet the same action causes their represented futures to diverge. The representation has therefore discarded information that is relevant to the evolution of the system.

This gives us a direct computational test.

For a proposed representation $R$, we can:

1. generate information states $S$
2. compute $R(S)$ for each state
3. group states that have the same representation
4. apply the same admissible action to states within each group
5. compute their successor states using $F$
6. compare the representations of those successor states

If two states share a representation but produce different represented successors under the same action, we have found a counterexample and the representation fails.

Wordle makes this test unusually powerful because the transition function is completely specified. We do not need to estimate the behavior of the system, infer hidden dynamics, or rely on empirical correlations. For any candidate state and any guess, the resulting feedback and successor information state can be computed exactly.

We can therefore test proposed representations exhaustively over a finite model.

The first candidate is the simplest possible compression of the information state:

$$
R_1(S) = \lvert S \rvert
$$

Under this representation, the entire state is reduced to a single number: the number of candidate words that remain possible.

If two states contain the same number of candidates, then

$$
\lvert S_A \rvert = \lvert S_B \rvert
$$

and therefore

$$
R_1(S_A) = R_1(S_B)
$$

The question is whether that information is sufficient to preserve the future evolution of the system.

If we can find

$$
S_A, S_B
$$

such that

$$
\lvert S_A \rvert = \lvert S_B \rvert
$$

but for some guess $a$,

$$
R_1(F(S_A, a)) \neq R_1(F(S_B,a))
$$

then the number of remaining candidates is insufficient.

The same procedure can then be applied to increasingly sophisticated representations: letter-frequency summaries, entropy, positional statistics, or any other proposed compression of the information state.

The objective is not merely to find representations that correlate with the state or predict its value. The stronger requirement is that the representation preserve the information necessary to determine how the system can evolve under future actions.

Wordle therefore gives us a controlled environment in which the representation problem can be turned into an explicit experimental question:

> **How much information can be removed from an information state before that removal changes the future behavior of the system?**

We can now run these tests directly and examine the counterexamples produced by the system.

## Candidate Count
The first representation to test is the number of remaining candidates.

$$
R_1(S)=\lvert S\rvert
$$

This representation discards the identities of the candidates and retains only their count. If that information is sufficient, then any two states with the same number of candidates must remain indistinguishable under every admissible action.

To test this, consider two information states with five candidates each:

$$
S_A=
\{
\text{SLATE},
\text{STALE},
\text{STATE},
\text{STAKE},
\text{STAGE}
\}
$$

and

$$
S_B=
\{
\text{SHAPE},
\text{SHADE},
\text{SHARE},
\text{SHAME},
\text{SHAVE}
\}
$$

By construction,

$$
R_1(S_A)=R_1(S_B)=5
$$

The representation treats these states as identical. We can now apply the same guess to both and test whether their successor representations remain indistinguishable.

We now apply the same action to both states. Let the guess be

$$
a=\text{CRANE}
$$

and compute the resulting successor information states.

$S_A$ successors:

      ['SLATE', 'STAGE', 'STAKE', 'STALE', 'STATE']


$S_B$ successors:

      ['SHARE']
      ['SHADE', 'SHAME', 'SHAPE', 'SHAVE']


The difference is immediate.

For $S_A$, `CRANE` produces only one possible successor: all five candidates produce the same feedback.

For $S_B$, the same guess produces two successor states. Four candidates produce one feedback pattern, while `SHARE` produces another.

We can compare the candidate counts of these successor states directly.

$S_A$:

    5 candidates: SLATE, STAGE, STAKE, STALE, STATE
    



    
![svg](/assets/images/2026-06-20-theory-of-position_files/2026-06-20-theory-of-position_27_1.svg)
    


$S_B$:

    4 candidates: SHADE, SHAME, SHAPE, SHAVE
    



    
![svg](/assets/images/2026-06-20-theory-of-position_files/2026-06-20-theory-of-position_29_1.svg)
    


    
    1 candidates: SHARE
    



    
![svg](/assets/images/2026-06-20-theory-of-position_files/2026-06-20-theory-of-position_29_3.svg)
    


    


The successor representations are therefore

$$
\{5\}
$$

for $S_A$, and

$$
\{1,4\}
$$

for $S_B$.

Thus,

$$
R_1(F(S_A,\text{CRANE}))
\neq
R_1(F(S_B,\text{CRANE}))
$$

even though

$$
R_1(S_A)=R_1(S_B)=5.
$$

Candidate count therefore fails the sufficiency criterion.

The feedback reveals why. For $S_A$, all five candidates produce the same feedback, so `CRANE` leaves a single successor state containing all five candidates. For $S_B$, four candidates produce one feedback pattern, while `SHARE` produces another. The same guess divides the candidates into two successor states, containing four and one candidate, respectively.

The distinction can be expressed in terms of a partition. For an information state $S$ and action $a$, let

$$
\mathcal P(S,a)
$$

denote the partition of $S$ induced by the feedback produced by $a$. Each group in this partition is a possible successor state.

The two original states have the same cardinality,

$$
|S_A|=|S_B|=5,
$$

but their partitions under `CRANE` differ:

$$
|\mathcal P(S_A,\text{CRANE})|=1
$$

while

$$
|\mathcal P(S_B,\text{CRANE})|=2.
$$

Candidate count preserves the size of the information state but discards information about how its candidates respond to actions.

The two states therefore have the same candidate count but different future behavior. Candidate count tells us how many possibilities remain, but not how those possibilities respond to future actions. A representation can capture one property of the current state accurately while discarding information needed to determine its possible successor states.

## Letter Frequencies
Candidate count preserves only the number of remaining candidates. A richer representation records the frequency of each letter across the remaining candidates.

Define the representation

$$
R_2(S)=(f_A(S),f_B(S),\ldots,f_Z(S)),
$$

where

$$
f_\ell(S)=\sum_{w\in S}\operatorname{count}(\ell,w).
$$

Here, $\operatorname{count}(\ell,w)$ denotes the number of occurrences of letter $\ell$ in word $w$. Repeated occurrences count separately.

This representation retains more information than candidate count, but discards the positions of letters within words and the combinations of letters that form individual candidates.

To test whether letter frequencies are sufficient, we need two states satisfying

$$
R_2(S_A)=R_2(S_B)
$$

for which some guess $a$ produces different successor representations:

$$
R_2(F(S_A,a))\neq R_2(F(S_B,a)).
$$

We will construct such a pair and apply the guess `CRANE` to both states.

Both states contain two words formed from the same five letters. Each letter therefore occurs twice across either candidate set.

Consequently,

$$
R_2(S_A)=R_2(S_B).
$$

The following cell verifies that their complete letter-frequency vectors are identical.

$R_2(S_A)$:

    (2, 0, 0, 0, 2, 0, 0, 2, 0, 0, 0, 0, 0, 0, 0, 0, 0, 2, 2, 0, 0, 0, 0, 0, 0, 0)


$R_2(S_B)$:

    (2, 0, 0, 0, 2, 0, 0, 2, 0, 0, 0, 0, 0, 0, 0, 0, 0, 2, 2, 0, 0, 0, 0, 0, 0, 0)


Now apply `CRANE` to both states and group the candidates according to their Wordle feedback.

$R_2(S_A)$:

    1 candidates: HEARS
    



    
![svg](/assets/images/2026-06-20-theory-of-position_files/2026-06-20-theory-of-position_39_1.svg)
    


    1 candidates: SHARE
    



    
![svg](/assets/images/2026-06-20-theory-of-position_files/2026-06-20-theory-of-position_39_3.svg)
    


$R_2(S_B)$:

    2 candidates: HARES, SHEAR
    



    
![svg](/assets/images/2026-06-20-theory-of-position_files/2026-06-20-theory-of-position_41_1.svg)
    


The two states have identical letter-frequency representations before the guess:

$$
R_2(S_A)=R_2(S_B).
$$

However, the guess `CRANE` partitions the states differently. The candidates in $S_A$ produce distinct feedback patterns, while the candidates in $S_B$ produce a single shared pattern.

Consequently, the successor representations differ:

$$
R_2(F(S_A,\text{CRANE}))
\neq
R_2(F(S_B,\text{CRANE})).
$$

**Letter frequencies therefore fail the sufficiency criterion.** They preserve the aggregate frequency of each letter but discard which letters occur together in individual candidates, information that can determine how a guess partitions the remaining possibilities.

## The Full Candidate Set

The preceding experiments showed that neither candidate count nor letter frequencies uniquely determines the next state of a Wordle game. We now examine the full candidate set to determine whether it preserves the information needed to calculate every possible transition.

Let the current state be the set of remaining candidate words,

$$
S_t \subseteq \mathcal{C},
$$

where $\mathcal{C}$ is the set of possible Wordle answers.

For a guess $g$ and feedback result $r$, the next state is

$$
F(S_t,g,r)
=
\{c\in S_t:\operatorname{feedback}(c,g)=r\}.
$$

A representation $R(S)$ is sufficient for determining transitions if equal representations always produce equal successor states:

$$
R(S_1)=R(S_2)
\implies
R(F(S_1,g,r))=R(F(S_2,g,r))
$$

for every pair of states $S_1,S_2$ and every guess $g$ and feedback result $r$.

Consider the following two states:

$$
S_A=\{\text{SHARE},\text{HEARS}\}
$$

$$
S_B=\{\text{SHEAR},\text{HARES}\}.
$$

Both states contain two candidates. They also have identical aggregate letter frequencies: the letters A, E, H, R, and S each occur twice across the two words, and every other letter occurs zero times.

Consequently, candidate count and aggregate letter frequencies cannot distinguish these states.

Now consider the guess `CRANE`. The feedback produced by each candidate determines which successor state contains that word. If the two states divide their candidates into different feedback groups, their transitions differ despite their identical counts and letter frequencies.

The experiment below displays the feedback groups for both states. Each group contains the candidates that would remain together after receiving the corresponding feedback.

$S_A$:

    Counts: 2
    Frequencies: (2, 0, 0, 0, 2, 0, 0, 2, 0, 0, 0, 0, 0, 0, 0, 0, 0, 2, 2, 0, 0, 0, 0, 0, 0, 0)


With feedback:

    HEARS
    



    
![svg](/assets/images/2026-06-20-theory-of-position_files/2026-06-20-theory-of-position_46_1.svg)
    


    
    SHARE
    



    
![svg](/assets/images/2026-06-20-theory-of-position_files/2026-06-20-theory-of-position_46_3.svg)
    


    


$S_B$:

    Counts: 2
    Frequencies: (2, 0, 0, 0, 2, 0, 0, 2, 0, 0, 0, 0, 0, 0, 0, 0, 0, 2, 2, 0, 0, 0, 0, 0, 0, 0)


With feedback:

    HARES, SHEAR
    



    
![svg](/assets/images/2026-06-20-theory-of-position_files/2026-06-20-theory-of-position_50_1.svg)
    


    


The experiment shows that the two states have equal candidate counts and equal aggregate letter frequencies, but different feedback partitions.

For $S_A$, the guess CRANE produces different feedback for the two candidates:

- SHARE produces ⬛🟨🟩⬛🟩.
- HEARS produces ⬛🟨🟩⬛🟨.

They therefore enter separate successor states.

For $S_B$, SHEAR and HARES both produce ⬛🟨🟨⬛🟨. They remain together in the same successor state.

The difference arises from the positions of the letters within the individual words. Aggregate letter frequencies preserve how often each letter occurs, but discard which letters occupy which positions in each candidate. Candidate count discards even more information.

Representing the state by its full candidate set preserves the identities of the words. Define

$$
R(S)=S.
$$

If two states have equal representations, then

$$
R(S_1)=R(S_2)\implies S_1=S_2.
$$

Applying the same guess and feedback to identical candidate sets produces identical successor sets:

$$
S_1=S_2
\implies
F(S_1,g,r)=F(S_2,g,r).
$$

Consequently, the full candidate set satisfies the sufficiency criterion: equal representations necessarily produce equal successor states.

## A Criterion for Fundamental Dimensions of Position

The preceding experiments applied the criterion for sufficient representation to three descriptions of a Wordle information state. Representing the state by the number of remaining candidates was insufficient. Aggregate letter frequencies preserved more information but were also insufficient. Representing the state by the complete candidate set was sufficient.

These results demonstrate that the adequacy of a representation depends not on how much information it contains in the abstract, but on whether it preserves the distinctions necessary to determine the system's transitions. Candidate count describes the size of the possibility set but not its composition. Aggregate letter frequencies describe properties of the candidates but not their complete arrangement. The full candidate set preserves the information required to calculate the successor state under every guess.

The second experiment makes this distinction particularly clear. Consider the states

$$
S_A=\{\text{SHARE},\text{HEARS}\}
$$

and

$$
S_B=\{\text{SHEAR},\text{HARES}\}.
$$

Both states contain two candidates, and each has the same aggregate letter frequencies: the letters A, E, H, R, and S each occur twice. Consequently, both representations assign the same value to these states.

Yet the guess CRANE produces different feedback partitions. In \(S_A\), the two candidates produce different feedback, so the successor state depends on which feedback is observed. In \(S_B\), both candidates produce the same feedback, so the guess does not distinguish between them. The aggregate representation cannot capture this difference because it has discarded the arrangement of letters within individual words.

The counterexample identifies information that matters to the transition function but is absent from the proposed representation. This is the central value of the method: a failed representation does not merely tell us that a description is inadequate. It shows us where the description loses a distinction that affects the system's evolution.

The full candidate set avoids this problem. Let

$$
R(S)=S.
$$

For a guess \(g\) and feedback \(r\), the successor state is

$$
F(S,g,r)=
\{w\in S:\operatorname{feedback}(w,g)=r\}.
$$

The successor is determined entirely by the current candidate set, the guess, and the observed feedback. If two states have identical candidate sets, they necessarily produce identical successor sets under the same guess and feedback. The representation therefore satisfies the criterion for sufficient representation.

This result establishes sufficiency, not minimality. It shows that retaining the complete candidate set preserves the transition structure, but it does not show that every candidate must be represented individually or that no smaller representation could preserve the same information. A different representation might encode the transition-relevant structure more compactly.

The distinction between sufficiency and minimality leads to a broader question: can the same method help us identify which components of a position are necessary, and which can be removed without losing the information required to determine its future evolution?

Suppose a position is described by a collection of components,

$$
P=(x_1,x_2,\ldots,x_n),
$$

and its evolution is governed by a deterministic transition function,

$$
F:\mathcal P\times\mathcal A\rightarrow\mathcal P.
$$

A proposed representation of position is a mapping

$$
R:\mathcal P\rightarrow\mathcal R.
$$

As established earlier, the representation is sufficient with respect to the transition dynamics if

$$
R(P)=R(P')
\implies
R(F(P,a))=R(F(P',a))
$$

for every pair of admissible positions \(P,P'\) and every admissible action \(a\).

This condition requires that positions treated as identical by the representation remain indistinguishable after the same action. Equivalently, there must exist a represented transition function

$$
\widehat F:\mathcal R\times\mathcal A\rightarrow\mathcal R
$$

such that

$$
R(F(P,a))=\widehat F(R(P),a).
$$

The represented successor must be determined by the represented position and the action, without requiring access to information discarded by the representation.

We can use this condition to test whether a component is necessary within a proposed representation. Let

$$
R_{-i}(P)=(x_1,\ldots,x_{i-1},x_{i+1},\ldots,x_n)
$$

denote the representation obtained by omitting \(x_i\). If

$$
R_{-i}(P)=R_{-i}(P')
\implies
R_{-i}(F(P,a))=R_{-i}(F(P',a))
$$

for all admissible positions and actions, then the remaining components are sufficient to preserve the represented transition dynamics. The omitted component is redundant relative to that representation and transition model.

If the condition fails, there exist two positions that agree on all retained components but produce different successor representations under some action. The omitted information is therefore necessary to distinguish those transitions within the proposed representation.

This is the connection between sufficient representation and the investigation of fundamental dimensions. The question is no longer simply whether a variable describes something about the position. It is whether removing the information associated with that variable leaves a representation that still preserves the relevant transitions.

However, we must distinguish necessity within a representation from fundamentality in reality. A component can be necessary in one representation because it contains information that is not encoded elsewhere. Another representation might encode the same information through different variables or a different combination of components. Likewise, two components may contain overlapping information, making the result of removing one depend on which other components are retained.

Consequently, testing components individually does not necessarily identify a unique minimal representation. A stronger investigation would compare alternative representations and determine whether their transition-preserving information can be expressed with fewer independent components. Even then, minimality relative to a specified transition model would not, by itself, prove that the resulting components are ontologically fundamental.

The distinction becomes particularly important when moving from formal systems to reality. In Wordle, the information state and transition function are precisely specified. We can calculate the successor state for any candidate set and guess, and in principle exhaustively test representations over the finite model. If a counterexample exists within the tested domain, we can identify it directly.

In real-world environments, the corresponding state space and transition dynamics may not be completely known. We may not know which variables affect future possibilities, which apparent variables encode the same underlying information, or which distinctions become relevant under actions we have not considered. A representation may therefore appear sufficient under our current model while failing when a previously unrecognized relationship or possibility is discovered.

This limitation does not make the criterion useless. It clarifies what our investigation must establish and where uncertainty remains. We can formulate a candidate representation, test whether it preserves the transitions described by our model, examine counterexamples, and revise the representation when those counterexamples reveal missing information. As our understanding of the underlying dynamics improves, we can repeat the process against the revised model.

The objective is to identify a representation that preserves the information required to determine how a position can evolve. The Wordle experiments demonstrate how this can be done in a completely specified system. Extending the method to more complex systems requires us to discover both the relevant information and the dynamics that make that information relevant.

A sufficient representation preserves the distinctions required by the transition model. A minimal sufficient representation would do so without retaining unnecessary information. Identifying the fundamental dimensions of reality would require the further result that these distinctions capture the irreducible structure of reality's actual dynamics. The criterion gives us a way to investigate the first two properties rigorously, while making clear that the third remains a deeper question.

## Conclusion

The central result is that position is not defined by the variables we happen to measure, but by the information required to preserve the transition structure of a system. A representation of position is sufficient when it retains every distinction necessary to determine the successor state under any admissible action.

The Wordle example demonstrates this principle in a fully specified environment. The candidate set $S_t$ provides a sufficient representation of the game's position because it preserves the information needed to determine its future evolution:

$$
S_{t+1}=F(S_t,a_t)
$$

Simpler quantities, such as candidate count, entropy, or letter frequencies, may summarize useful properties of the position, but they do not preserve the complete transition structure. Two candidate sets can share these summaries while producing different successor states under the same guess.

This suggests a systematic process for identifying the information that belongs in a position. Begin with a proposed representation and test whether it preserves the transition structure. If two positions are indistinguishable under that representation but produce distinguishable successor positions under the same action, the representation is insufficient. The counterexample identifies information that must be restored. The representation can then be refined and tested again.

$$
\text{Representation}
\rightarrow
\text{Testing}
\rightarrow
\text{Counterexample}
\rightarrow
\text{Refinement}
$$

This process continues until the representation satisfies the sufficiency criterion. Its components can then be examined individually to determine whether any information can be removed without losing that property. Sufficiency establishes that a representation retains enough information; minimality asks whether it retains more than necessary. Together, these provide a rigorous method for investigating the dimensions of position without assuming that the variables currently used to describe a system are fundamental.

However, identifying position is only one part of decision-making. Once the informational structure of a position has been established, a separate question remains: how should different positions be evaluated?

In the [general framework](https://diogenesanalytics.com/blog/2026/03/05/universal-decision-making-framework), this question is represented by the utility function:

$$
U(P)=A(P)-T(P)+D^+(P)-D^-(P)
$$

The present article establishes what the argument $P$ must contain before such a function can be meaningfully applied. The complementary problem is to determine how utility functions are constructed over positions.

The distinction between these two problems is fundamental. Position describes the information state of the agent: what is currently known and which future states remain reachable. Utility evaluates that position according to the objectives, preferences, or goals of the agent. A complete decision framework therefore requires both a representation that preserves the structure of possible transitions and a method for assigning value within that structure.

Wordle provides a simple illustration of this separation. Once position is represented by the candidate set $S_t$, additional functions can be defined over that structure to measure properties of the position. For example, an information-based progress metric can measure the reduction in uncertainty:

$$
I(S_t)=\log\frac{\lvert\mathcal{W}\rvert}{\lvert S_t\rvert}
$$

This quantity measures the reduction in the remaining hypothesis space relative to the initial set of possible words. It is not a complete theory of utility, but it demonstrates a more general principle: once the informational structure of a position has been correctly identified, functions can be defined to evaluate the positions an agent reaches.

The problem of decision-making therefore extends beyond determining what information defines a position. It requires understanding how actions transform that position, which distinctions must be preserved to represent those transformations, and ultimately how the resulting positions should be valued. **A theory of decision-making must explain not only how an agent moves from one position to another, but what makes one position better than another.**
