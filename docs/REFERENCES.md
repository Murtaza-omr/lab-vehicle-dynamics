# References — LAB 27 Vehicle Dynamics & Automotive Engineering Lab

Developer: MURTAZA — المطور مرتضى / Developer Mortada · MURTAZA ENGINEERING & TECHNOLOGY LABS

- Gillespie, T. D. *Fundamentals of Vehicle Dynamics*, SAE International — longitudinal performance, road loads (aerodynamic drag, rolling resistance, grade), braking performance and longitudinal load transfer, ideal brake bias.
- Milliken, W. F. & Milliken, D. L. *Race Car Vehicle Dynamics*, SAE International — bicycle-model cornering, understeer gradient Kus = Wf/Cf − Wr/Cr, characteristic/critical speed, slip angles.
- Pacejka, H. B. *Tire and Vehicle Dynamics*, Butterworth-Heinemann — Magic Formula tire model; the lab implements only the labelled simplified fixed-coefficient form Fy = D·Fz·sin(C·atan(Bα − E(Bα − atan(Bα)))).
- Wong, J. Y. *Theory of Ground Vehicles*, Wiley — quarter-car suspension modelling, drivetrain gearing, tractive effort and gradeability.
- Gravity constant used throughout: g = 9.81 m/s². Top speed by bisection of P = F_res(v)·v; 0–100 km/h by labelled constant-power numerical integration; quarter-car frequencies are undamped 2DOF eigenvalues; road-step response by RK4 integration.
