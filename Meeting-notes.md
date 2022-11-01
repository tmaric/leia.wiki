
# Meeting 2022-11-1

- Julian: Implement a FunctionObject that evaluates $`|\nabla \psi| - 1`$ and stores this vol scalar field for visualization in Paraview.

# Meeting 2022-10-17 

- Implement own class hierarchy for the source term [https://arxiv.org/abs/2208.01269](https://arxiv.org/abs/2208.01269). First model is explicit, test it with Crank-Nicolson+linear. 
- Linearization of Source Terms (Patankar): linearizing the source term, do we need it, how does the source term influence the stability (von Neumann) and monotonicity of the solution? 