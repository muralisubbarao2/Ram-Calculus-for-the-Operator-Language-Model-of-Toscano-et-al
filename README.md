Abstract:
Where can a local analysis of a physical field improve a learned PDE solver? In the forward routes of
Toscano, Jiang and Karniadakis [1], the classical solver starts from the supplied state. Its result does
not depend on an intermediate forecast once the law and numerical settings are fixed. We therefore
distinguish three interventions: estimate or check the law before integration, use the forecast to
initialize a solver that actually accepts a trajectory, or propagate the solution directly by local
operator expansions. For inverse problems a fourth intervention is often decisive: integrate each
admissible solution against the physical sensor response.
We give a family-by-family design, a weak parameter fit, a reduced space–time correction, and a
frequency-split error bound that gives a sufficient test for genuine endpoint improvement without
knowing the exact solution. In twelve synthetic periodic Allen–Cahn cases a restricted correction
reduced the median time-averaged relative error from 2.915% to 0.954%, saving one subsequent
full Newton update. A full correction reached 0.161%. With a wrong reaction rate, however, a
smaller residual accompanied a larger solution error. In viscous Burgers flow a standalone derivative
recurrence gave small time errors at modest resolution but became unstable under spatial refinement
at fixed step. In a pulsatile slit flow, a point-sensor fit concealed a 14.05% amplitude error behind
nearly perfect predictions of averaged data.
These are independent tests of mathematical components, not runs of the trained OLM. The
recommended first implementation retains its classical solver, adds checks of what the measurements
identify, and tries reduced corrections only where their total cost can be recovered. The report
distinguishes proved estimates, measured results and proposals requiring model access.
