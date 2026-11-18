---
layout: article
title: The Human Game - Unending War
custom_css: article.css
include_mathjax: true
publish: true
---
## Introduction

Life is a game of continuous interaction among entities pursuing their respective interests within an environment governed by the underlying mechanics of reality. Living organisms compete, cooperate, adapt, and evolve, influencing both their own circumstances and the conditions in which other organisms exist.

The human game is a particular manifestation of this broader Game of Life. Humans do not merely interact with the environment they inherit; they construct new environments within it. Through technology, institutions, economic systems, political structures, and social arrangements, they create mechanisms that fundamentally alter the conditions under which they and others operate.

This introduces a distinction between changing the state of a game and changing the game itself.

In conventional games such as Chess and Go, players compete by transforming the game state according to established rules. In the human game, agents can influence the underlying structures, mechanisms, and conditions governing their interactions.

Consequently, agents compete not only for resources, opportunities, influence, and control, but also for the ability to determine the conditions under which others operate.

These transformations produce consequences that extend beyond their creators. They alter the opportunities, constraints, dependencies, and strategic possibilities available to other agents, provoking further adaptation and competition.

The resulting environment is continuously evolving, shaped by agents who must simultaneously navigate it and contend with others seeking to reshape it.

**The human game is an unending strategic struggle in which agents compete not only to improve their positions, but to influence what the game itself becomes.**

## The Game of Life

The universe operates according to underlying physical laws that establish the conditions and constraints governing everything within it. Matter, energy, space, and time define the possibilities available to the entities that emerge within this reality.

Life introduces another level of complexity. Living organisms interact with their environments and with one another, competing for resources, cooperating, adapting, and evolving. Their actions affect not only their own circumstances but also the environments and opportunities available to other organisms.

The Game of Life encompasses these interactions. It is the broader environment in which living entities exist, pursue their objectives, and influence one another.

The Human Game emerges as a subset of this broader game:

$$
\mathcal{H}\subset\mathcal{L}
$$

Human beings have developed increasingly sophisticated mechanisms for interacting with and transforming their environments. Language, technology, institutions, economies, and political systems create additional layers of organization and interaction that extend far beyond immediate biological competition.

Consider how the introduction of the automobile transformed the environment in which people lived and operated. Manufacturers developed a new means of transportation, but its consequences extended far beyond the automotive industry. Governments constructed roads and highways, cities reorganized around automobile access, businesses relocated to accommodate new transportation patterns, and entire industries emerged around vehicle production, fuel, maintenance, and distribution. An innovation introduced by particular agents transformed the opportunities, constraints, and dependencies of millions of others.

The same pattern appears throughout human history. Agents create mechanisms that alter their environment, and those alterations become conditions that other agents must navigate, exploit, resist, or adapt to.

These constructed environments remain subject to the underlying constraints of reality, but introduce new possibilities for cooperation, competition, influence, and control.

**The Human Game is therefore not separate from the Game of Life. It is an increasingly complex layer of it, created and continuously transformed by the agents participating in it.**

## Fixed-Structure Games

Games such as Chess, Go, and Stratego provide useful examples of agents competing within a fixed structure.

Although their mechanics differ, they share a fundamental property: players can change the state of the game, but cannot change the rules governing its evolution.

Let $S_t$ represent the state of a game at time $t$, and $a_t$ the action taken by a player. The resulting state is determined by:

$$
S_{t+1}=F(S_t,a_t)
$$

The transition function $F$ remains fixed throughout the game. Players can change the configuration of the board, eliminate pieces, establish territorial control, and constrain their opponents' possibilities, but they cannot alter the underlying mechanics.

Importantly, a fixed structure does not imply a simple game. Go, for example, has an extraordinarily large strategic possibility space despite having relatively simple rules.

The distinction is therefore not one of complexity, but of structural mutability.

**In a fixed-structure game, agents compete to improve their positions within the rules. They do not compete to change the rules themselves.**

## Structural Mutability

The defining characteristic of the Human Game is that its agents can change not only the state of the game, but also the structures governing its evolution.

Humans create institutions, establish laws, develop technologies, construct infrastructure, form organizations, and establish economic systems. These mechanisms introduce new rules, opportunities, constraints, and dependencies into the environment.

Consider the development of the internet. What began as a network connecting research institutions evolved into a global communications and commercial infrastructure. This created opportunities for entirely new classes of agents: online businesses, digital platforms, content creators, and global communities. Existing businesses were forced to adapt, governments confronted new regulatory challenges, and individuals gained access to information and markets previously beyond their reach.

The agents responsible for developing this infrastructure did not simply improve their positions within an existing market. They helped create an entirely new environment in which millions of other agents would subsequently compete.

We can represent this transformation as:

$$
\mathcal{G}*{t+1}=G(\mathcal{G}t,P{i,t},a*{i,t})
$$

Unlike a fixed-structure game, the structure $\mathcal{G}$ itself can change through the actions of participating agents.

These transformations need not benefit the agents responsible for introducing them. They can create competitors, undermine established positions, redistribute power, and produce consequences far beyond their original intentions.

This introduces another dimension to strategic competition. Agents seek not only to improve their positions within existing structures, but also to establish, influence, control, or dismantle the structures themselves.

**In the Human Game, the environment is not merely where the game takes place. It is also something the agents compete to shape.**

## Environmental Influence and Power

The ability to shape the Human Game is not distributed equally. Agents differ in their capacity to influence the environment, and therefore in their ability to alter the conditions under which others operate.

This capacity can arise from control over resources, capital, technology, infrastructure, information, institutions, or organizational networks. But possessing these assets is not itself the defining feature of power. Their strategic significance lies in the ability to convert them into changes in the environment.

Consider the influence of OPEC over global energy markets. By coordinating production among member states, the organization can affect the global supply of oil. Changes in supply influence prices, production costs, transportation, government revenues, and the economic positions of agents far beyond the organization itself. Energy producers, importing nations, businesses, and consumers must all respond to conditions they did not individually determine.

The relationship can be represented as:

$$
E_{t+1}=G(E_t,P_{i,t},a_{i,t})
$$

$$
P_{j,t+1}=F_j(P_{j,t},E_{t+1})
$$

The first equation describes how agent $i$, acting from position $P_{i,t}$, changes the environment through action $a_{i,t}$. The second describes how that changed environment affects the position of another agent $j$.

In the OPEC example, production decisions alter the energy market, which changes the economic positions and available choices of producers, importing nations, businesses, and consumers. The effect does not require direct interaction between OPEC and each of these agents.

The greater an agent's capacity to produce consequential environmental changes, the greater its potential influence over the strategic positions of others.

**Power is therefore not merely the ability to act within the game. It is the ability to change the conditions under which other agents act.**

## Strategic Interaction and Environmental Feedback

Environmental changes rarely occur in isolation. When an agent alters the conditions of the game, other agents adapt their strategies in response. Their actions, in turn, produce further changes to the environment.

Consider Apple's introduction of the iPhone. By combining a touchscreen interface, mobile internet, and a centralized application ecosystem, Apple helped establish a new model for smartphones. Competitors were forced to respond. Google expanded Android, manufacturers adopted new hardware and software strategies, telecommunications providers adapted their services, and developers shifted toward mobile applications.

These responses transformed the market further. The resulting ecosystem created new opportunities, dependencies, and competitive pressures, including for Apple itself. What began as an attempt to establish a competitive advantage helped reshape the environment in which all smartphone manufacturers would subsequently compete.

This process can be represented as:

$$
\begin{aligned}
E_{t+1} &= G(E_t,P_{i,t},a_{i,t}) \\
P_{j,t+1} &= F_j(P_{j,t},E_{t+1}) \\
a_{j,t+1} &= \pi_j(P_{j,t+1},E_{t+1}) \\
E_{t+2} &= G(E_{t+1},P_{j,t+1},a_{j,t+1})
\end{aligned}
$$

Agent $i$ changes the environment through its action. That change affects the position of agent $j$, influencing the action $j$ takes in response. The response then produces another environmental change.

The process can involve any number of agents, each responding to changes introduced by others while attempting to advance their own objectives.

Consequently, an agent cannot fully determine the eventual consequences of changing the environment. Other agents retain the ability to adapt, exploit, resist, or redirect those changes.

**The Human Game evolves through an ongoing feedback loop in which agents continuously reshape the environment and one another's strategic possibilities.**

## Complexity and Predictability

As agents continuously transform the environment and respond to one another, the Human Game becomes increasingly difficult to predict.

Each environmental change can introduce new mechanisms, dependencies, opportunities, and constraints. These interact with existing structures, producing consequences that may extend far beyond the actions that initiated them.

Strategic feedback compounds this complexity. Agents do not passively experience environmental changes; they interpret them, adapt their strategies, and attempt to influence subsequent developments. Their responses become new inputs into an already evolving system.

The resulting problem is not simply that the game has many possible states. Its underlying structure is itself subject to change:

$$
\mathcal{G}_{t+1}=G(\mathcal{G}_t,P_{i,t},a_{i,t})
$$

Consequently, predicting the future requires accounting not only for the current state of the game, but also for the structural changes agents may introduce and the responses those changes provoke.

This raises a deeper question about the limits of prediction. In computer science, the halting problem demonstrates that no general algorithm can determine whether every arbitrary program will eventually terminate. The limitation is not merely computational complexity; it is a fundamental limit of what can be computed.

The Human Game is not equivalent to the halting problem. However, the analogy highlights an important distinction: sufficiently complex systems can exhibit limits to prediction that cannot be overcome simply by gathering more information or increasing computational power.

Agents must therefore make decisions within a game whose future they cannot fully determine, while simultaneously participating in the actions that produce it.

**The Human Game is not merely difficult to predict because of its complexity. Its future is continually being constructed by agents whose actions and reactions are themselves part of the system being predicted.**

## The Unending Game

The Human Game has no final state. Individual contests can be won, objectives achieved, and competitive environments effectively solved. But solving a particular game does not mean ending the broader game.

As explored in [**Strategic Solving and the Emergence of Inevitability**](https://diogenesanalytics.com/blog/2026/06/18/stratgic-solving-and-position), a game becomes effectively solved when the remaining available actions no longer meaningfully change its eventual outcome. Strategic alternatives may still exist, but their consequences have converged toward an effectively inevitable result.

In the Human Game, agents can create these conditions by establishing positions of overwhelming advantage, eliminating meaningful alternatives for competitors, or restructuring the environment to reinforce their dominance.

Yet strategic closure does not imply termination:

$$
\text{Strategic Closure}
\not\Rightarrow
\text{Game Termination}
$$

An organization may establish such a dominant market position that competitors have few meaningful paths to challenge it. But that dominance changes the broader environment. Competitors seek alternative technologies, new agents enter adjacent markets, and governments may introduce regulations that alter the competitive structure. The original contest may be effectively settled, while new contests emerge from the consequences of that settlement.

This is the recursive nature of the Human Game:

$$
\text{Competition}
\rightarrow
\text{Strategic Resolution}
\rightarrow
\text{Environmental Transformation}
\rightarrow
\text{New Competition}
$$

Every successful attempt to establish an advantage can create new dependencies, opportunities, constraints, and incentives. The consequences of solving one game become the conditions of another.

**The Human Game is unending not because individual contests cannot be solved, but because solving them continually creates the conditions for new contests to emerge.**

## Conclusion

The Human Game is fundamentally different from games played within fixed structures. Its agents do not merely compete for favorable outcomes within an established environment; they possess the capacity to transform the environment itself.

Through their actions, humans create technologies, institutions, organizations, markets, and systems that alter the opportunities and constraints facing others. These changes provoke responses, redistribute influence, and generate new competitive environments.

The result is a continuous process in which agents simultaneously navigate the game, compete with one another, and attempt to determine what the game becomes.

Understanding this distinction changes how we think about strategy. Success is not limited to improving one's position within existing conditions. It also involves recognizing which conditions can be changed, how those changes affect other agents, and what new possibilities or consequences they create.

Ultimately, **to play the Human Game is not merely to compete within the world as it exists, but to participate in determining the world that others will inherit.**
