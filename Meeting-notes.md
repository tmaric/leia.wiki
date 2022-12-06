# Meeting 2022-12-06

- divRho schemes from multiphase cases test with deformation, shear, rotation, hex-perturbed + poly
- strong scaling for deformation 
- Calculate sum(Sf) - for perturbed and polyhedral meshes, does the Gauss divergence law still hold? 

# Meeting 2022-11-15

- Julian&Tomislav: why are calculated BCs set to (0,0,0) for all boundary patches for U - implement evaluation of U across domain boundaries
- Tomislav: psi in parallel on MPI boundary for translation has a kink 
- Julian: check [least squares grad in OpenFOAM](https://www.openfoam.com/documentation/guides/latest/api/classFoam_1_1fv_1_1leastSquaresGrad.html)

# Meeting 2022-11-04

- Julian: check out how to refactor error calculation in leiaLevelSetFoam, so that we have the exact $\psi(t=t_{end})$ available only for translation.

    - One option: use initialization to store an alternative field psiEnd, using the known centroid and radius position at $t=t_{end}$. Then refactor the error calculation function to check if $psiEnd$ exists in 0, to use this field, otherwise, to use the the $\psi(t=0)$ - for cases where the interface doesn't return to original position. 

- Julian: implementing the implicit source term without modification. Does it destroy the diagonal dominance of the matrix? Can it be reformulated (Patankar)

- Julian: in error calculation function, calculate $|\nabla \psi| - 1$ and save it as $gradPsiError$ volScalarField for visualization. 

- Julian: run the 3Ddeformation, 3Dshear, 3Drotation, 3Dtranslation as parameter studies on the workstation: time - CrankNicolson1, space - linear, explicit / source term. The CFL condition is set up already.


# Meeting 2022-11-01

- Julian: Implement a FunctionObject that evaluates $`|\nabla \psi| - 1`$ and stores this vol scalar field for visualization in Paraview.

# Meeting 2022-10-17 

- Implement own class hierarchy for the source term [https://arxiv.org/abs/2208.01269](https://arxiv.org/abs/2208.01269). First model is explicit, test it with Crank-Nicolson+linear. 
- Linearization of Source Terms (Patankar): linearizing the source term, do we need it, how does the source term influence the stability (von Neumann) and monotonicity of the solution? 