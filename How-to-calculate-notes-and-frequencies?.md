# 12-tone / Chromatic Scale
There seems to be much terminology to refer to the same scale: (Western scale, 12-tone scale, 12-tet, Chromatic scale, equal-temperament).

This following calculations and formulas in this document aim to conform to Scientific Pitch Notation (SPN) / International Pitch Notation (IPN). Following these definitions and rules:
* An octave number increases by 1 upon an ascension from B to C.
* Middle C = C4
* A4 = MIDI Note 69
* A440 = 440 Hz
* 1 semitone smallest musical interval on a standard musical keyboard.
* 1 cent = 1/100th of a semitone

Code snippets will be pythonic, but the formulas should be simple enough to understand and implement in any language.

We can define notes from A to G#. However, I started at C here because piano nomenclature is typically represented as "starting on C". And by starting our array at C it makes calculating octaves simpler.

`notes = ('C', 'C#', 'D', 'D#', 'E', 'F', 'F#', 'G', 'G#', 'A', 'A#', 'B')`

But here it is alphabetically:

`notes = ('A', 'A#', 'B', 'C', 'C#', 'D', 'D#', 'E', 'F', 'F#', 'G', 'G#')`

todo: handle sharps and flats appropriately

A semitone is a musical interval that corresponds to the smallest step on a standard piano keyboard. It is the interval between one key and the next adjacent key on the keyboard, whether white or black. In Western music, a semitone is equal to half of a whole tone, which is the interval between two adjacent keys separated by a black key. 
 * For example, the interval between the notes C and C# is a semitone, as is the interval between B and C.

## Calculating pitch for note
Pitch of a note is typically expressed in terms of its frequency in hertz (Hz).


## twelfth root of two


`pitch = reference frequency * (2^(steps from reference note / 12))`

The reference frequency is the pitch of the reference note, which is typically A4 (also known as A440) with a frequency of 440 Hz in equal temperament. 

`A4 = 440.0Hz`

The steps from reference note is the number of steps (or intervals) the note is from the reference note on the musical scale. For example, if you want to calculate the pitch of C4 (middle C), you would use the following calculation:

`pitch = 440 * (2^((3 - 9) / 12)) = 261.6255653005986`

This means that the pitch of C4 is 261.6255653005986 Hz.

```python
def todo
```

## Mapping MIDI key ID's to notes
Using A4 as a reference note. The MIDI note for A4 is 69. steps from reference note = 
(midiNote - a4KeyMIDI)

```python
a4Freq = 440.0
a4KeyMIDI = 69

def MIDINoteToFrequency(midiNote):    
    return a4Freq * math.pow(2, (midiNote - a4KeyMIDI) / 12)
```


## Converting frequency to cents 
A cent is a unit of measure used to describe the difference in pitch between two notes. It is equal to 1/100th of a semitone, which is the smallest interval commonly used in Western 12-tone music. For example are 100 cents between notes C4 and C#4.

To convert the frequency of a note to cents, you can use the following formula:

`cents = 1200 * log2(frequency / reference frequency)`

1200 = 12 notes * 100 cents. The reference frequency is a pitch that is considered to be the "zero" point for the scale, against which all other pitches are measured. For example, in equal temperament, the reference pitch is typically the note A4 (also known as A440), which has a frequency of 440 Hz.

Therefore, to calculate the number of cents for a given frequency in equal temperament, you can use the following formula:

`cents = 1200 * log2(frequency / 440)`

For example, if you want to calculate the number of cents for a frequency of 220 Hz (which is the pitch of A3), you would use the following calculation:

`cents = 1200 * log2(220 / 440) = -1200`

This means that the pitch of A3 is 1200 cents lower than the reference pitch of A4. A3 is 12 semitones, or 1 octave less than A4.

```python
def todo 
```

## What are all the scales?
2048 scales.
define scale....
```python
def todo
```


## A432 and other tunings
```python
def todo  
```

## Pythagorean Tuning

```python
def todo  
```

# just give me data
Note and pitch from octave -1 to 13 (`C-1 | 8.18 | 0` to `B13 | 252868.25 | 179` ) and a reference tuning of A4@440 Hz:
| Note | Pitch (Hz) | MIDI Note |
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
| C8   | 4186.01 |  108 |
| C#8  | 4434.92 |  109 |
| D8   | 4698.64 |  110 |
| D#8  | 4978.03 |  111 |
| E8   | 5274.04 |  112 |
| F8   | 5587.65 |  113 |
| F#8  | 5919.91 |  114 |
| G8   | 6271.93 |  115 |
| G#8  | 6644.88 |  116 |
| A8   |  7040.0 |  117 |
| A#8  | 7458.62 |  118 |
| B8   | 7902.13 |  119 |
| C9   | 8372.02 |  120 |
| C#9  | 8869.84 |  121 |
| D9   | 9397.27 |  122 |
| D#9  | 9956.06 |  123 |
| E9   | 10548.08 |  124 |
| F9   | 11175.3 |  125 |
| F#9  | 11839.82 |  126 |
| G9   | 12543.85 |  127 |
| G#9  | 13289.75 |  128 |
| A9   | 14080.0 |  129 |
| A#9  | 14917.24 |  130 |
| B9   | 15804.27 |  131 |
| C10  | 16744.04 |  132 |
| C#10 | 17739.69 |  133 |
| D10  | 18794.55 |  134 |
| D#10 | 19912.13 |  135 |
| E10  | 21096.16 |  136 |
| F10  | 22350.61 |  137 |
| F#10 | 23679.64 |  138 |
| G10  | 25087.71 |  139 |
| G#10 | 26579.5 |  140 |
| A10  | 28160.0 |  141 |
| A#10 | 29834.48 |  142 |
| B10  | 31608.53 |  143 |
| C11  | 33488.07 |  144 |
| C#11 | 35479.38 |  145 |
| D11  | 37589.09 |  146 |
| D#11 | 39824.25 |  147 |
| E11  | 42192.33 |  148 |
| F11  | 44701.21 |  149 |
| F#11 | 47359.29 |  150 |
| G11  | 50175.42 |  151 |
| G#11 | 53159.0 |  152 |
| A11  | 56320.0 |  153 |
| A#11 | 59668.96 |  154 |
| B11  | 63217.06 |  155 |
| C12  | 66976.14 |  156 |
| C#12 | 70958.75 |  157 |
| D12  | 75178.18 |  158 |
| D#12 | 79648.51 |  159 |
| E12  | 84384.65 |  160 |
| F12  | 89402.43 |  161 |
| F#12 | 94718.57 |  162 |
| G12  | 100350.83 |  163 |
| G#12 | 106318.0 |  164 |
| A12  | 112640.0 |  165 |
| A#12 | 119337.92 |  166 |
| B12  | 126434.13 |  167 |
| C13  | 133952.29 |  168 |
| C#13 | 141917.51 |  169 |
| D13  | 150356.36 |  170 |
| D#13 | 159297.02 |  171 |
| E13  | 168769.31 |  172 |
| F13  | 178804.85 |  173 |
| F#13 | 189437.14 |  174 |
| G13  | 200701.66 |  175 |
| G#13 | 212636.01 |  176 |
| A13  | 225280.0 |  177 |
| A#13 | 238675.85 |  178 |
| B13  | 252868.25 |  179 |

Typical range of human hearing is 20 Hz to 20,000 kHz. So you're unlikely to hear much of anything below octave 0 (though you may feel it) and anything above octave 10.

### Shut up, I want sub octave -1 data
These notes aren't within hearing and the frequency becomes so low 
Note and pitch from octave -11 to -2 (`C-11 | 0.01 | -120` to `B-2 | 7.72 | -1`) and a reference tuning of A4@440 Hz:
| Note | Pitch (Hz) | MIDI Note |
| --- | --- |  --- |
| C-11 |       0.01 | -120 |
| C#-11 |       0.01 | -119 |
| D-11 |       0.01 | -118 |
| D#-11 |       0.01 | -117 |
| E-11 |       0.01 | -116 |
| F-11 |       0.01 | -115 |
| F#-11 |       0.01 | -114 |
| G-11 |       0.01 | -113 |
| G#-11 |       0.01 | -112 |
| A-11 |       0.01 | -111 |
| A#-11 |       0.01 | -110 |
| B-11 |       0.02 | -109 |
| C-10 |       0.02 | -108 |
| C#-10 |       0.02 | -107 |
| D-10 |       0.02 | -106 |
| D#-10 |       0.02 | -105 |
| E-10 |       0.02 | -104 |
| F-10 |       0.02 | -103 |
| F#-10 |       0.02 | -102 |
| G-10 |       0.02 | -101 |
| G#-10 |       0.03 | -100 |
| A-10 |       0.03 |  -99 |
| A#-10 |       0.03 |  -98 |
| B-10 |       0.03 |  -97 |
| C-9  |       0.03 |  -96 |
| C#-9 |       0.03 |  -95 |
| D-9  |       0.04 |  -94 |
| D#-9 |       0.04 |  -93 |
| E-9  |       0.04 |  -92 |
| F-9  |       0.04 |  -91 |
| F#-9 |       0.05 |  -90 |
| G-9  |       0.05 |  -89 |
| G#-9 |       0.05 |  -88 |
| A-9  |       0.05 |  -87 |
| A#-9 |       0.06 |  -86 |
| B-9  |       0.06 |  -85 |
| C-8  |       0.06 |  -84 |
| C#-8 |       0.07 |  -83 |
| D-8  |       0.07 |  -82 |
| D#-8 |       0.08 |  -81 |
| E-8  |       0.08 |  -80 |
| F-8  |       0.09 |  -79 |
| F#-8 |       0.09 |  -78 |
| G-8  |        0.1 |  -77 |
| G#-8 |        0.1 |  -76 |
| A-8  |       0.11 |  -75 |
| A#-8 |       0.11 |  -74 |
| B-8  |       0.12 |  -73 |
| C-7  |       0.13 |  -72 |
| C#-7 |       0.14 |  -71 |
| D-7  |       0.14 |  -70 |
| D#-7 |       0.15 |  -69 |
| E-7  |       0.16 |  -68 |
| F-7  |       0.17 |  -67 |
| F#-7 |       0.18 |  -66 |
| G-7  |       0.19 |  -65 |
| G#-7 |        0.2 |  -64 |
| A-7  |       0.21 |  -63 |
| A#-7 |       0.23 |  -62 |
| B-7  |       0.24 |  -61 |
| C-6  |       0.26 |  -60 |
| C#-6 |       0.27 |  -59 |
| D-6  |       0.29 |  -58 |
| D#-6 |        0.3 |  -57 |
| E-6  |       0.32 |  -56 |
| F-6  |       0.34 |  -55 |
| F#-6 |       0.36 |  -54 |
| G-6  |       0.38 |  -53 |
| G#-6 |       0.41 |  -52 |
| A-6  |       0.43 |  -51 |
| A#-6 |       0.46 |  -50 |
| B-6  |       0.48 |  -49 |
| C-5  |       0.51 |  -48 |
| C#-5 |       0.54 |  -47 |
| D-5  |       0.57 |  -46 |
| D#-5 |       0.61 |  -45 |
| E-5  |       0.64 |  -44 |
| F-5  |       0.68 |  -43 |
| F#-5 |       0.72 |  -42 |
| G-5  |       0.77 |  -41 |
| G#-5 |       0.81 |  -40 |
| A-5  |       0.86 |  -39 |
| A#-5 |       0.91 |  -38 |
| B-5  |       0.96 |  -37 |
| C-4  |       1.02 |  -36 |
| C#-4 |       1.08 |  -35 |
| D-4  |       1.15 |  -34 |
| D#-4 |       1.22 |  -33 |
| E-4  |       1.29 |  -32 |
| F-4  |       1.36 |  -31 |
| F#-4 |       1.45 |  -30 |
| G-4  |       1.53 |  -29 |
| G#-4 |       1.62 |  -28 |
| A-4  |       1.72 |  -27 |
| A#-4 |       1.82 |  -26 |
| B-4  |       1.93 |  -25 |
| C-3  |       2.04 |  -24 |
| C#-3 |       2.17 |  -23 |
| D-3  |       2.29 |  -22 |
| D#-3 |       2.43 |  -21 |
| E-3  |       2.58 |  -20 |
| F-3  |       2.73 |  -19 |
| F#-3 |       2.89 |  -18 |
| G-3  |       3.06 |  -17 |
| G#-3 |       3.24 |  -16 |
| A-3  |       3.44 |  -15 |
| A#-3 |       3.64 |  -14 |
| B-3  |       3.86 |  -13 |
| C-2  |       4.09 |  -12 |
| C#-2 |       4.33 |  -11 |
| D-2  |       4.59 |  -10 |
| D#-2 |       4.86 |   -9 |
| E-2  |       5.15 |   -8 |
| F-2  |       5.46 |   -7 |
| F#-2 |       5.78 |   -6 |
| G-2  |       6.12 |   -5 |
| G#-2 |       6.49 |   -4 |
| A-2  |       6.88 |   -3 |
| A#-2 |       7.28 |   -2 |
| B-2  |       7.72 |   -1 |