# Western / 12-tone scale / 12-tet / Chromatic scale / equal-temperament 

We can define notes from A to G#.
(I started on C here because piano is typically represented as "starting on C")

`notes = ('C', 'C#', 'D', 'D#', 'E', 'F', 'F#', 'G', 'G#', 'A', 'A#', 'B')`

Here also is alphabetically:

`notes = ('A', 'A#', 'B', 'C', 'C#', 'D', 'D#', 'E', 'F', 'F#', 'G', 'G#')`


## Calculating pitch for note:
Pitch of a note is typically expressed in terms of its frequency in hertz (Hz).


`pitch = reference frequency * (2^(steps from reference note / 12))`

The reference frequency is the pitch of the reference note, which is typically A4 (also known as A440) with a frequency of 440 Hz in equal temperament. 

`A4 = 440.0Hz`

The steps from reference note is the number of steps (or intervals) the note is from the reference note on the musical scale. For example, if you want to calculate the pitch of C4 (middle C), you would use the following calculation:

`pitch = 440 * (2^((3 - 9) / 12)) = 261.6255653005986`

This means that the pitch of C4 is 261.6255653005986 Hz.


# mapping midi key ID's to notes:

```
a4Freq = 440.0
a4KeyMIDI = 69
frequency = math.pow(2, (midiNote - a4KeyMIDI) / 12) * a4Freq
```


##  Converting frequency to cents:
A cent is a unit of measure used to describe the difference in pitch between two notes. It is equal to 1/100th of a semitone, which is the smallest interval commonly used in Western 12-tone music. 100 cents between notes.

To convert the frequency of a note to cents, you can use the following formula:

`cents = 1200 * log2(frequency / reference frequency)`

1200 = 12 notes * 100 cents. The reference frequency is a pitch that is considered to be the "zero" point for the scale, against which all other pitches are measured. For example, in equal temperament, the reference pitch is typically the note A4 (also known as A440), which has a frequency of 440 Hz.

Therefore, to calculate the number of cents for a given frequency in equal temperament, you can use the following formula:

`cents = 1200 * log2(frequency / 440)`

For example, if you want to calculate the number of cents for a frequency of 220 Hz (which is the pitch of A3), you would use the following calculation:

`cents = 1200 * log2(220 / 440) = -1200`

This means that the pitch of A3 is 1200 cents lower than the reference pitch of A4. A3 is 12 notes or 1 octave less than A4.

## what are all the scales?
2048 scales.

## Pythagorean tuning
todo


# just give me data

| Note | Pitch (Hz) | Midi Note |
| --- | --- |  --- |
| C-1  |    8.18 |    0 |
| C#-1 |    8.66 |    1 |
| D-1  |    9.18 |    2 |
| D#-1 |    9.72 |    3 |
| E-1  |    10.3 |    4 |
| F-1  |   10.91 |    5 |
| F#-1 |   11.56 |    6 |
| G-1  |   12.25 |    7 |
| G#-1 |   12.98 |    8 |
| A-1  |   13.75 |    9 |
| A#-1 |   14.57 |   10 |
| B-1  |   15.43 |   11 |
| C0   |   16.35 |   12 |
| C#0  |   17.32 |   13 |
| D0   |   18.35 |   14 |
| D#0  |   19.45 |   15 |
| E0   |    20.6 |   16 |
| F0   |   21.83 |   17 |
| F#0  |   23.12 |   18 |
| G0   |    24.5 |   19 |
| G#0  |   25.96 |   20 |
| A0   |    27.5 |   21 |
| A#0  |   29.14 |   22 |
| B0   |   30.87 |   23 |
| C1   |    32.7 |   24 |
| C#1  |   34.65 |   25 |
| D1   |   36.71 |   26 |
| D#1  |   38.89 |   27 |
| E1   |    41.2 |   28 |
| F1   |   43.65 |   29 |
| F#1  |   46.25 |   30 |
| G1   |    49.0 |   31 |
| G#1  |   51.91 |   32 |
| A1   |    55.0 |   33 |
| A#1  |   58.27 |   34 |
| B1   |   61.74 |   35 |
| C2   |   65.41 |   36 |
| C#2  |    69.3 |   37 |
| D2   |   73.42 |   38 |
| D#2  |   77.78 |   39 |
| E2   |   82.41 |   40 |
| F2   |   87.31 |   41 |
| F#2  |    92.5 |   42 |
| G2   |    98.0 |   43 |
| G#2  |  103.83 |   44 |
| A2   |   110.0 |   45 |
| A#2  |  116.54 |   46 |
| B2   |  123.47 |   47 |
| C3   |  130.81 |   48 |
| C#3  |  138.59 |   49 |
| D3   |  146.83 |   50 |
| D#3  |  155.56 |   51 |
| E3   |  164.81 |   52 |
| F3   |  174.61 |   53 |
| F#3  |   185.0 |   54 |
| G3   |   196.0 |   55 |
| G#3  |  207.65 |   56 |
| A3   |   220.0 |   57 |
| A#3  |  233.08 |   58 |
| B3   |  246.94 |   59 |
| C4   |  261.63 |   60 |
| C#4  |  277.18 |   61 |
| D4   |  293.66 |   62 |
| D#4  |  311.13 |   63 |
| E4   |  329.63 |   64 |
| F4   |  349.23 |   65 |
| F#4  |  369.99 |   66 |
| G4   |   392.0 |   67 |
| G#4  |   415.3 |   68 |
| A4   |   440.0 |   69 |
| A#4  |  466.16 |   70 |
| B4   |  493.88 |   71 |
| C5   |  523.25 |   72 |
| C#5  |  554.37 |   73 |
| D5   |  587.33 |   74 |
| D#5  |  622.25 |   75 |
| E5   |  659.26 |   76 |
| F5   |  698.46 |   77 |
| F#5  |  739.99 |   78 |
| G5   |  783.99 |   79 |
| G#5  |  830.61 |   80 |
| A5   |   880.0 |   81 |
| A#5  |  932.33 |   82 |
| B5   |  987.77 |   83 |
| C6   |  1046.5 |   84 |
| C#6  | 1108.73 |   85 |
| D6   | 1174.66 |   86 |
| D#6  | 1244.51 |   87 |
| E6   | 1318.51 |   88 |
| F6   | 1396.91 |   89 |
| F#6  | 1479.98 |   90 |
| G6   | 1567.98 |   91 |
| G#6  | 1661.22 |   92 |
| A6   |  1760.0 |   93 |
| A#6  | 1864.66 |   94 |
| B6   | 1975.53 |   95 |
| C7   |  2093.0 |   96 |
| C#7  | 2217.46 |   97 |
| D7   | 2349.32 |   98 |
| D#7  | 2489.02 |   99 |
| E7   | 2637.02 |  100 |
| F7   | 2793.83 |  101 |
| F#7  | 2959.96 |  102 |
| G7   | 3135.96 |  103 |
| G#7  | 3322.44 |  104 |
| A7   |  3520.0 |  105 |
| A#7  | 3729.31 |  106 |
| B7   | 3951.07 |  107 |


