This repo provides details for implementation of GAA procedures and details of the inventory management and multiserver queuing problems in Section 6 of the paper: "Sequential Additivity in Distributionally Robust Ranking and Selection".


# Appendix D: Supplement to Section 6

## D.1. Implementation Details of GAA Procedures

We provide implementation details for three GAA instances: GAA-TTTS, GAA-KG, and GAA-BOLD. All three procedures employ uniform $\epsilon$-exploration with $\epsilon=0.1$ to satisfy the sufficient-exploration conditions in Assumptions 1 and 2. For TTTS and KG, we use their unknown-variance implementations with uninformative normal-gamma priors. Posterior updating follows Section 9 of [Frazier and Powell (2008)](https://doi.org/10.1137/070693424).

**GAA-TTTS** applies TTTS ([Russo 2020](https://doi.org/10.1287/opre.2019.1911)) jointly to the concatenated set of $m$-step and $k$-step scenarios, as described in Section 5.2. The top-two sampling parameter is set to $\beta=0.5$, following the recommended value in [Russo (2020)](https://doi.org/10.1287/opre.2019.1911). Our implementation follows Section 3.5 of the work, with a minor modification to avoid a known numerical issue: we deactivate the first-best scenario when sampling the second-best scenario to accelerate computation. This modification aligns with the discussion around the pseudocode.

**GAA-KG** applies KG ([Frazier and Powell 2008](https://doi.org/10.1137/070693424)) separately for the $k$-step and $m$-step allocations, with $\Delta_m=\Delta_k=1$, as described in Procedure 2.

**GAA-BOLD** applies BOLD ([Chen and Ryzhov 2023](https://doi.org/10.1287/mnsc.2022.4527)) under normal distributions separately for the $k$-step and $m$-step allocations, with $\Delta_m=\Delta_k=1$.

## D.2. Details of the Inventory Management and Multiserver Queuing Problems

### Inventory Management

We consider the $(s,S)$ inventory management problem from the SimOpt library, where each alternative is a policy specified by the reorder point $s$ and order-up-to level $S$, with the goal of minimizing average cost over a 1,000-period horizon. Demand follows an exponential distribution with mean $\mu$, and lead times follow a Poisson distribution with mean $\theta$. We set $\theta=6$, the holding cost $h=0.5$, fixed cost $f=36$, unit cost $c=1$, and initialize inventory at 1,000. We consider candidate values $s\in\lbrace 240,260,\ldots,340\rbrace$ and $S\in\lbrace 350,370,\ldots,450\rbrace$. After imposing the operational constraints on feasible $(s,S)$ combinations, 18 policies remain. Together with the ambiguity set of demand means $\mu\in\lbrace10,320,330,340\rbrace$, these policies yield 72 scenarios in total. Ground-truth means are approximated from 10,000 independent replications per scenario. We set $n_0=3$ and vary $n_1$ from 60 to 140, estimating PCS from 4,000 macro replications per budget level.

### Multiserver Queuing

Following [Fan et al. (2020)](https://doi.org/10.1287/mnsc.2018.3213), we study a $G/G/s+G$ system with customer abandonment, where the decision variable is the staffing level $s$. Interarrival, service, and patience times are independent; the service time is represented by a finite ambiguity set obtained by fitting candidate families (log-normal, gamma, Weibull, exponential) to an input sample and retaining those that pass a Kolmogorov-Smirnov (KS) goodness-of-fit test. The queuing logic is standard: customers arrive, take service immediately if a server is free, otherwise join a first-in-first-out queue while drawing an individual patience time; a customer abandons if their waiting time exceeds this patience, and whenever a service completes, the longest-waiting non-abandoning customer begins to be served. Performance is evaluated by a cost combining abandonment, waiting, and staffing terms; the robust objective is to minimize the worst-case mean cost over the ambiguity set. In our implementation, alternatives are $s\in\lbrace9,10,11,12\rbrace$. Interarrival and patience times are exponentially distributed with means 0.09 and 4.0, respectively; service times are drawn from each ambiguity set distribution. The cost weights are $c_A=0.5$ (abandonment), $c_W=15$ (waiting), and $c_S=0.5$ (staffing). We estimate the mean cost for each scenario via 40,000 independent replications. For the procedures, we set $n_0=3$ and vary $n_1$ from 2 to 18, estimating PCS from 4,000 macro replications per budget level.

## References

1. Frazier, P. I., Powell, W. B., and Dayanik, S. (2008).A knowledge-gradient policy for sequential information collection. *SIAM Journal on Control and Optimization*, 47(5), 2410–2439. [https://doi.org/10.1137/070693424](https://doi.org/10.1137/070693424)

2. Russo, D. (2020). Simple Bayesian algorithms for best-arm identification.” *Operations Research*, 68(6), 1625–1647. [https://doi.org/10.1287/opre.2019.1911](https://doi.org/10.1287/opre.2019.1911)

3. Chen, Y., and Ryzhov, I. O. (2023). Balancing optimal large deviations in sequential selection.” *Management Science*, 69(6), 3457–3473. [https://doi.org/10.1287/mnsc.2022.4527](https://doi.org/10.1287/mnsc.2022.4527)

4. Fan, W., Hong, L. J., and Zhang, X. (2020). Distributionally robust selection of the best. *Management Science*, 66(1), 190–208. [https://doi.org/10.1287/mnsc.2018.3213](https://doi.org/10.1287/mnsc.2018.3213)
