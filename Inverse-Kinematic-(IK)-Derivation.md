This page explains the mathematics behind the hexapod's Inverse Kinematics (IK) engine.
The goal of the solver: given a target 3D coordinate (x, y, z) for the leg to position, calculate the required angles for the three leg joints (coxa, femur, tibia) to reach that exact point.

## Calculation Process
### Yaw-Rotation (Top-Down View)
Because the coxa is fixed, we calculate the horizontal angle $\theta_1$ from the yaw joint. This is done by these steps:
1. Calculate the distance from the yaw joint to the target on the $x$ and $y$ axes.
2. Use $\arctan$ to find the angle of the resulting vector.
3. Calculate $L$, which is the total horizontal distance from the yaw joint to the target foot.

<img width="784" height="790" alt="image" src="https://github.com/user-attachments/assets/d8d0cc67-a20f-49a0-ad24-9213aba4b8a8" />


Formulas:
- $\theta_1 = \arctan(y_t, y_x)$
- $L = \sqrt{x_t^2 + y_t^2} - L_{coxa}$

## Planar IK (Side View)
Solving for the femur and tibia can be solved as a standard 2D geometry problem. Seeing the leg from the side, we can use the horizontal distance $L$ and the vertical target position $Z$.
1. Create a virtual hypothenuse $c$ and the elevation $\alpha$. $c$ is the straight line distance from the yaw joint to the target foot. $\alpha$ is the angle of elevation from the horizontal plane to $c$.
2. The femur, tibia, and virtual hypothenuse $c$ form a triangle. With the Law of Cosines we find the inner angles $\theta_3$ of the tibia joint and $\beta$, the angle between the femur and $c$.
3. The final angle for the femur servo is the sum of the elevation angle $\alpha$ and the inner triangle angle $\beta$.

<img width="898" height="790" alt="image" src="https://github.com/user-attachments/assets/c99d5565-c142-473d-8919-7ec0b25e181e" />

Formulas:
- $\cos{(\theta_3)} = \frac{L_{femur}^2 + L_{tibia}^2 - c^2}{2 \cdot L_{femur} \cdot L_{tibia}}$
- $\cos{(\beta)} = \frac{c^2 + L_{femur}^2 - L_{tibia}^2}{2 \cdot c \cdot L_{femur}}$
- $\theta_2 = \alpha + \beta$