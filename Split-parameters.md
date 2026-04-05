## Silence threshold

The "Silence threshold" parameter indicates the minimum considered voice volume. 

- For example, here silence threshold is set so the phrase "I say" is split into two words:
<img width="400" src="https://raw.githubusercontent.com/osobolev/karaed/master/docs/images/I%20say%20mid.png"/>
 
- If you set it lower, the phrase would not be split:
<img width="400" src="https://raw.githubusercontent.com/osobolev/karaed/master/docs/images/I%20say%20lo.png"/>

- If you set it too high, part of vocals can disappear:
<img width="400" src="https://raw.githubusercontent.com/osobolev/karaed/master/docs/images/I%20say%20hi.png"/>

How to choose its value:
- Usually it is in the range 0-5% (up to 15% for noisy songs)
- Too low values can fail to detect pauses between song lines (especially in noisy parts)
- Too high values can "eat" some vocal parts, so it's better to err on the low value

## Max silence gap

The "Max silence gap" parameter indicates the time between vocal segments. It is applied after vocal segments are detected using the "Silence threshold" parameter - segments are either merged or remain separate.

- For example, here max silence gap is set so the phrase "I say" (detected as two segments by silence threshold) is merged into one segment:
<img width="400" src="https://raw.githubusercontent.com/osobolev/karaed/master/docs/images/I%20say%20rect%20merge.png"/>

- If you set it lower, the segments remain separate:
<img width="400" src="https://raw.githubusercontent.com/osobolev/karaed/master/docs/images/I%20say%20rect%20split.png"/>

How to choose its value:
- Usually it is in the range 10-500 ms (it highly depends on the song tempo)
- Too high values can fail to detect pauses between song lines, so the time accuracy is lower
- Too low values can split words into parts and give you too much manual work to align the segments
- Try to make not too few vocal segments (bad for accuracy) and not too much
- Ideally each lyrics line will match one vocal segment

