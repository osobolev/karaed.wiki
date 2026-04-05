## Silence threshold

The "Silence threshold" parameter indicates the minimum considered voice volume. 

- For example, here silence threshold is set so the phrase "I say" is split into two words:
<img width="400" src="https://github.com/user-attachments/assets/b79914c0-0982-4db2-a081-a10f15f58309"/>
 
- If you set it lower, the phrase would not be split:
<img width="400" src="https://github.com/user-attachments/assets/10373220-1bd7-4d60-a94e-e98f911047eb"/>

- If you set it too high, part of vocals can disappear:
<img width="400" src="https://github.com/user-attachments/assets/be2d09e0-4baa-49a8-a27e-dcafad18c089"/>

How to choose its value:
- Usually it is in the range 0-5%
- Too low values can fail to detect pauses between song lines (especially in noisy parts)
- Too high values can "eat" some vocal parts, so it's better to err on the low value

## Max silence gap
