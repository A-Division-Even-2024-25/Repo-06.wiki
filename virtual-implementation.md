# virtual implementation of rope walking bot 
## 2D sketch 
![WhatsApp Image 2025-06-17 at 18 12 51_1179eee4](https://github.com/user-attachments/assets/ca7801ab-16d5-482b-a6be-1799a084b8de)

## 3D model of all parts 
![Screenshot (197)](https://github.com/user-attachments/assets/33c17696-d4ef-4817-a9ea-fef70e2c2948)
![Screenshot (198)](https://github.com/user-attachments/assets/3e807948-1fb9-4105-9db0-341b5e02a18e)
![Screenshot (199)](https://github.com/user-attachments/assets/fdf19815-35ab-4bc7-a392-a8ad7e579e09)
![Screenshot (201)](https://github.com/user-attachments/assets/0d8b8fbb-2da2-4f3e-bc24-e53f18e54afd)
![Screenshot (205)](https://github.com/user-attachments/assets/689396a6-97bc-4ccd-ba47-dfe4055114f2)
![Screenshot (207)](https://github.com/user-attachments/assets/60c7d7c8-e83d-455f-a7df-8b2c4235ac61)
![Screenshot (208)](https://github.com/user-attachments/assets/089a6951-4f2f-462d-9a76-9ffcc71251c5)
## 3D model assembly
![Screenshot (200)](https://github.com/user-attachments/assets/5577b854-5d9f-4372-b7ae-6591b8a7524d)
![Screenshot (202)](https://github.com/user-attachments/assets/12471fb8-0f07-4d7d-ac53-e2bf781bf302)
![Screenshot (203)](https://github.com/user-attachments/assets/09a9b840-5fec-4a58-aa72-6096a62d44cb)
## circuit diagram
![WhatsApp Image 2025-06-17 at 16 00 19_a8fa6b4d](https://github.com/user-attachments/assets/bab307c9-6b67-4639-9674-06e36dda481f)

## motor calculations
![WhatsApp Image 2025-06-18 at 16 29 40_8e45ca5e](https://github.com/user-attachments/assets/14fde530-d9f5-4545-9ab8-ed802e23822c)
Step 1: Calculate Weight Force
Formula: F = m × g
Given: m = 1.043 kg, g = 9.81 m/s²
Calculation: F = 1.043 × 9.81 = 10.229 N

Step 2: Torque Required to Move the Bot
Formula: Torque = F × r
Given: r = 0.02 m (2 cm pulley radius)
Calculation: Torque = 10.229 × 0.02 = 0.2046 Nm
Required Torque ≈ 0.205 Nm

Step 3: Speed with 60 RPM Motor
Pulley Circumference: C = 2 × π × r = 2 × 3.1416 × 0.02 = 0.1256 m
Distance moved per minute: 60 × 0.1256 = 7.536 m/min
Speed: 7.536 ÷ 60 = 0.1256 m/s = 12.56 cm/s

Step 4: Required RPM to Move at 5 cm/s
Formula: RPM = (Speed × 60) ÷ (2 × π × r)
Calculation: RPM = (0.05 × 60) ÷ (2 × 3.1416 × 0.02) ≈ 3 ÷ 0.1256 ≈ 23.87 RPM

Step 5: Suitability of 60 RPM Motor

Required Torque: ~0.205 Nm

Johnson 60 RPM motor provides ~0.3–0.5 Nm → Sufficient

Speed at 60 RPM: 12.56 cm/s → Higher than required (5 cm/s)

Can reduce speed via PWM control or software

Conclusion:
The 60 RPM motor is suitable in terms of torque and can be used effectively. Use PWM or code-based speed control to regulate its motion for precision.

## Flow Chart
![ChatGPT Image Jun 18, 2025, 05_07_37 PM](https://github.com/user-attachments/assets/77a18484-7c3c-4064-955d-8493d0a9a773)

