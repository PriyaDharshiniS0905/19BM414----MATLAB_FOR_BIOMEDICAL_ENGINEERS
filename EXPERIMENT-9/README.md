## EXPERIMENT 9: SIMULINK MODEL FOR PHYSIOLOGICAL SYSTEMS
## AIM:
To create and simulate a simple closed-loop physiological system using Simulink.
## INPUT:
No external dataset is required. Inputs are the reference step, controller gain, transfer function, solver and simulation time.
## THEORY / PRINCIPLE:
Simulink represents dynamic systems as connected blocks. The model contains a reference input, error summation, proportional controller, physiological plant, sensor feedback and Scope.
## PROCESSING FLOWCHART:
<img width="690" height="199" alt="image" src="https://github.com/user-attachments/assets/586e73b2-fcdc-4845-a4d4-036615d4b591" />

## PROCEDURE:
1. Open or create the Simulink model.
2. Add Step, Sum, Gain, Transfer Function, Scope and feedback blocks.
3. Connect the forward and feedback paths.
4. Set the solver and stop time.
5. Run the simulation.
6. Inspect the Scope waveform.
7. Record response characteristics and attach the block diagram.

## OBSERVATIONS:
1. Model name = Biomedical_Physiological_Feedback
2. Controller gain = 2
3. Plant = 1/(5s+1)
4. Simulation time = 30 s
## OUTPUT:
## BIOMEDICAL PHYSIOLOGICAL FEEDBACK
<img width="564" height="257" alt="image" src="https://github.com/user-attachments/assets/e7bea342-346f-40b4-94b5-4d4bd6dc2a6c" />

## RESULT:
The experiment was performed successfully using MATLAB. The input was processed according to the stated method and the expected biomedical output was obtained.
