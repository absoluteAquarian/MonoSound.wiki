**It is highly recommended to check the [Basic Setup](Basic-Setup) page if you haven't already.**  
**The features mentioned in this page will not work if MonoSound has not been initialized.**

Table of Contents |
--- |
[Preface](#preface) |
[Filters](#filters) |
[Updating Filters](#updating-filters) |

## Preface
MonoSound was initially just a library for using SoLoud sound filters in C# without requiring bindings.  
While that is no longer the main focus of the library, it's still an important feature and, thus, will be described here.

MonoSound currently implements five of SoLoud's sound filters:

1. Low Pass (Biquad Resonant)
2. Band Pass (Biquad Resonant)
3. High Pass (Biquad Resonant)
4. Echo
5. Reverb

(More filter types will be added in future updates.)

## Filters
Filters work by manipulating sample data to produce a distinct effect.  
Some filters — notably Echo and Reverb — require knowledge of previous sample data and cannot be used in audio streams.

### Biquad Resonant
This filter type is typically classified via three subtypes: _Low Pass_, _Band Pass_ and _High Pass_.

#### Low Pass
The _Low Pass_ sound filter reduces the amplitude of all frequencies above a specified threshold.

This filter has three parameters:
- Strength / Wetness
  - How strongly the filter modifies all samples
  - Range: `0` to `1`
  - Default value: `1`
- Frequency Cap
  - The frequency threshold
  - Range: `10` to `8000`
  - Default value: `2000`
- Resonance
  - How strongly the filter modifies samples above the frequency cap
  - Range: `0.1` to `20`
  - Default value: `2`

To register a _Low Pass_ filter, call `FilterLoader.RegisterBiquadResonantFilter()` with `SoundFilterType.LowPass`:
```cs
MyLowPass = FilterLoader.RegisterBiquadResonantFilter(SoundFilterType.LowPass, strength: 1f, frequencyCap: 1000, resonance: 5);
```

Storing the result in a global variable is encouraged.

#### Band Pass
The _Band Pass_ sound filter reduces the amplitude of all frequencies considered "out of range" of a certain frequency.  
That may be confusing, but just treat the _Band Pass_ as a pseudo-combination of a _Low Pass_ and _High Pass_.

This filter has three parameters:
- Strength / Wetness
  - How strongly the filter modifies all samples
  - Range: `0` to `1`
  - Default value: `1`
- Frequency Cap
  - The frequency threshold
  - Range: `10` to `8000`
  - Default value: `2000`
- Resonance
  - How strongly the filter modifies samples below the frequency cap
  - Range: `0.1` to `20`
  - Default value: `2`

To register a _Band Pass_ filter, call `FilterLoader.RegisterBiquadResonantFilter()` with `SoundFilterType.BandPass`:
```cs
MyBandPass = FilterLoader.RegisterBiquadResonantFilter(SoundFilterType.BandPass, strength: 1f, frequencyCap: 20000, resonance: 3);
```

Storing the result in a global variable is encouraged.

#### High Pass
The _High Pass_ sound filter reduces the amplitude of all frequencies below a specified threshold.

This filter has three parameters:
- Strength / Wetness
  - How strongly the filter modifies all samples
  - Range: `0` to `1`
  - Default value: `1`
- Frequency Cap
  - The frequency threshold
  - Range: `10` to `8000`
  - Default value: `2000`
- Resonance
  - How strongly the filter modifies samples below the frequency cap
  - Range: `0.1` to `20`
  - Default value: `2`

To register a _High Pass_ filter, call `FilterLoader.RegisterBiquadResonantFilter()` with `SoundFilterType.HighPass`:
```cs
MyHighPass = FilterLoader.RegisterBiquadResonantFilter(SoundFilterType.HighPass, strength: 0.5f, frequencyCap: 1500, resonance: 8);
```

Storing the result in a global variable is encouraged.

### Echo
The _Echo_ sound filter causes previous samples in an audio file to be overlapped over the "current" samples.

This filter has 4 parameters:
- Strength / Wetness
  - How strongly the filter modifies all samples
  - Range: `0` to `1`
  - Default value: `1`
- Delay
  - How many seconds should pass between each echo
  - Range: `0.0001` to `float.MaxValue`
  - Default value: `0.3`
- Decay Factor
  - The factor applied to each successive echo's volume
  - Range: `0` to `1`
  - Default value: `0.7`
- Sample Bias
  - The bias toward older samples when mixing echoes with "current" samples
  - Range `0` to `1`
    - `0` = no bias, `1` = full bias
  - Default value: `0`

To register an _Echo_ filter, call `FilterLoader.RegisterEchoFilter()`:
```cs
MyEcho = FilterLoader.RegisterEchoFilter(strength: 0.5f, delay: 0.125f, decayFactor: 0.6f, filterStrength: 0.7f);
```

Storing the result in a global variable is encouraged.

### Reverb
The _Reverb_ sound filter simulates playing the sound in a small room, where the resulting sound is compounded from the resulting reflections off of walls.

This filter has 4 parameters:
- Strength / Wetness
  - How strongly the filter modifies all samples
  - Valid range: `0` to `1`
- Low Frequency Factor
  - How strongly the filter affects low frequencies
  - Valid range: `0` to `1`
- High Frequency Factor
  - How strongly the filter affects high frequencies
  - Valid range: `0` to `1`
- Reverb Factor
  - How strong the reverb is applied to the original samples
  - Different behavior compared to Strength, which is just a volume adjustment
  - Valid range: `0` to `1`

To register a _Reverb_ filter, call `FilterLoader.RegisterReverbFilter()`:
```cs
MyReverb = FilterLoader.RegisterReverbFilter(filterStrength: 0.5f, lowFrequencyReverbStrength: 0.5f, highFrequencyReverbStrength: 0.5f, reverbStrength: 1f);
```

Storing the result in a global variable is encouraged.

## Updating Filters
`FilterLoader` also contains methods that allow you to modify already-existing filters:
```cs
void UpdateBiquadResonantFilter(int filterID, SoundFilterType? type = null, float? strength = null, float? frequencyCap = null, float? resonance = null)
```
```cs
void UpdateEchoFilter(int filterID, float? strength = null, float? delay = null, float? decayFactor = null, float? filterStrength = null)
```
```cs
void UpdateReverbFilter(int filterID, float? strength = null, float? lowFrequencyReverbStrength = null, float? highFrequencyReverbStrength = null, float? reverbStrength = null)
```

To not update a filter parameter, pass `null` to the corresponding method argument.