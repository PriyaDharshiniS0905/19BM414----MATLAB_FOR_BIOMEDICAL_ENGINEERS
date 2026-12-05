## EXPERIMENT 6: SIMULATION OF HEART DYNAMICS
## AIM:
To simulate simplified cardiac activation and pressure dynamics in MATLAB.

## INPUT:
No external dataset is required. Inputs are heart rate, time step, time constant, baseline pressure and peak pressure.

## THEORY / PRINCIPLE:
A dynamic physiological system describes how a variable changes over time. A periodic cardiac activation signal is used to drive a first-order pressure response. This is a simplified educational model, not a clinical patient model.
## PROCESSING FLOWCHART:
<img width="576" height="175" alt="image" src="https://github.com/user-attachments/assets/8b69828d-4584-4a70-aab2-87d9972faace" />

## PROCEDURE:
1. Set heart-rate and model parameters.
2. Generate a periodic cardiac activation signal.
3. Initialize pressure.
4. Use a first-order difference equation to simulate pressure.
5. Plot activation and pressure.
6. Compare activation at different heart rates.
7. Record numerical model outputs.

## OBSERVATIONS:
1. Heart rate = 72.0 bpm.
2. Time constant = 0.200s.
3. Mean pressure = 55.97 mmHg.
4. Maximum pressure = 86.07 mmHg.
5. Minimum pressure = 40.00 mmHg.

## OUTPUT:
## CARDIAC ACTIVATION
<img width="520" height="406" alt="image" src="https://github.com/user-attachments/assets/6ed7c144-7850-4db3-8c67-12536a7ac454" />

## SIMULATED PRESSURE
<img width="531" height="411" alt="image" src="https://github.com/user-attachments/assets/1e769108-d197-4785-badd-43ef54864a50" />

## HEART RATE COMPARISON
<img width="532" height="403" alt="image" src="https://github.com/user-attachments/assets/f7bf3c13-ac72-4cf9-942d-a8133176d9f0" />

## RESULT:
The experiment was performed successfully using MATLAB. The input was processed according to the stated method and the expected biomedical output was obtained.
