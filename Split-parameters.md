## Silence threshold

The "Silence threshold" parameter indicates the minimum considered voice volume. 

- For example, here silence threshold is set so the phrase "I say" is split into two words:
<img width="400" src="https://github.com/user-attachments/assets/b79914c0-0982-4db2-a081-a10f15f58309"/>
 
- If you set it lower, the phrase would not be split:
<img width="400" src="https://github.com/user-attachments/assets/10373220-1bd7-4d60-a94e-e98f911047eb"/>

- If you set it too high, part of vocals can disappear:
<img width="400" src="https://github.com/user-attachments/assets/be2d09e0-4baa-49a8-a27e-dcafad18c089"/>

How to choose its value:
- Usually it is in the range 0-5% (up to 15% for noisy songs)
- Too low values can fail to detect pauses between song lines (especially in noisy parts)
- Too high values can "eat" some vocal parts, so it's better to err on the low value

## Max silence gap

The "Max silence gap" parameter indicates the time between vocal segments. It is applied after vocal segments are detected using the "Silence threshold" parameter - segments are either merged or remain separate.

- For example, here max silence gap is set so the phrase "I say" (detected as two segments by silence threshold) is merged into one segment:
<img width="400" src="https://github.com/user-attachments/assets/0a273c07-8f6a-4982-9c48-3aefc708e1c1"/>

- If you set it lower, the segments remain separate:
<img width="400" src="https://github.com/user-attachments/assets/485da886-5ca4-415b-a6b4-4bdd90c2949a"/>

How to choose its value:
- Usually it is in the range 10-500 ms (it highly depends on the song tempo)
- Too high values can fail to detect pauses between song lines, so the time accuracy is lower
- Too low values can split words into parts and give you too much manual work to align the segments
- Try to make not too few vocal segments (bad for accuracy) and not too much
- Ideally each lyrics line will match one vocal segment

