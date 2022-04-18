# Hardware testing

*IR SENSOR ISSUES*
- Distance sensed for each color varies.
- Distance sensed is highly influenced by ambient lighting.
- Rate of rotation whilst moving cannot be altered.
- _Reason: digital input is used due to limitations on the pi, no way of working out the degree of closeness_
- _Possible solution: use an ADC to acquire analog input from IR sensors.

*MOTOR ISSUES*
- Very difficult to get the wheels to rotate at the designated speed.
- _Possible reasons: Unequal mass of chassis, different motor condition, the surface of maneuvring._
- _Possible solution: Use motor with feedback and deploy controller_