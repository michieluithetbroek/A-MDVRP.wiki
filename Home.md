Welcome to the Asymmetric Multi-Depot Vehicle Routing Problem (A-MDVRP) wiki!

The key components of the repository are the [valid inequalities](https://github.com/michieluithetbroek/A-MDVRP/wiki/Valid-Inequalities), the [branch-and-bound](https://github.com/michieluithetbroek/A-MDVRP/wiki/Branch-and-cut-details), and the [upper bound procedure](https://github.com/michieluithetbroek/A-MDVRP/wiki/Upper-bound-procedure). In short, our framework uses a branch-and-cut algorithm to provide lower bounds of the problem (implemented with CPLEX which focuses on improving the lower bound and not on finding new solutions) and uses an upper bound produced (implemented with Gurobi) to find feasible solutions.

### How to cite
Uit het Broek, MAJ, AH Schrotenboer, B Jargalsaikhan, KJ Roodbergen, and LC Coelho (2020). _Asymmetric multi-depot vehicle routing problems: valid inequalities and a branch-and-cut algorithm_. Operations Research.

### License
Our implementation is distributed under the [MIT License](https://github.com/michieluithetbroek/A-MDVRP/blob/master/LICENSE), which more or less states that you can do with the code whatever you want and that there is no warranty of any kind. 