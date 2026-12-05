## EXPERIMENT 7: BLOOD PRESSURE REGULATION MODELS
## AIM:
To simulate simplified negative-feedback regulation of blood pressure and study disturbance rejection.
## INPUT:
No external dataset is required. Inputs are reference BP, initial BP, controller gain, time constant and disturbance.
## THEORY / PRINCIPLE:
A feedback controller compares measured pressure with a desired reference. The controller produces a compensatory signal. A temporary disturbance demonstrates how the closed loop responds and returns toward the reference.
## PROCESSING FLOWCHART:
<img width="578" height="161" alt="image" src="https://github.com/user-attachments/assets/92d081be-8136-4423-bf93-43408093375a" />

## PROCEDURE:
1. Set reference and initial pressure.
2. Create a temporary disturbance.
3. Calculate pressure error.
4. Generate a proportional control signal.
5. Simulate the physiological plant.
6. Plot reference and controlled pressure.
7. Compare several controller gains.
## OBSERVATIONS:
1. Reference BP = 100.0 mmHg.
2. Feedback gain = 2.00
3. Minimum BP during disturbance = 95.01 mmHg
4. Final BP = 100.00 mmHg.
## OUTPUT:
## SIMPLIFIED BLOOD PRESSURE REGULATION
<img width="410" height="314" alt="image" src="https://github.com/user-attachments/assets/0a42270d-3d80-413f-9f21-0052699c91c5" />

## DISTURBANCE AND FEEDBACK CONTROL
<img width="402" height="312" alt="image" src="https://github.com/user-attachments/assets/17963c6d-5e3e-4e60-8f5e-b026de64b594" />

## EFFECT OF FEEDBACK GAIN
<img width="462" height="320" alt="image" src="https://github.com/user-attachments/assets/fd17fb5e-8baf-4853-96a3-46588881ed67" />

## RESULT:
The experiment was performed successfully using MATLAB. The input was processed according to the stated method and the expected biomedical output was obtained.
