# Audacity Mind Machine Suite

Audacity 2.1.0 which introduces great new features such as spectral editing is highly recommended. It is available at <http://web.audacityteam.org/>

The Audacity Mind Machine Suite is a set of plugins, effect chains, and presets to create meditation sessions for light and sound mind machines.

It provides the ability to create light control tracks for LED glasses. The 2 primary technologies, AudioStrobe and SpectraStrobe, are supported for controlling LEDs with sound tracks.

The first is AudioStrobe which supports 2 colors with one audio signal at 19.2khz.

The second is SpectraStrobe which controls all RGB color channels and also requires a reference track to identify the SS stream. SpectraStrobe's tone channels are 18.7khz for Red, 19.2khz for Green (same as AudioStrobe) and 19.7khz for Blue. The reference track is an 18.2khz sine wave tone that is modulated by a pulse wave at 10hz per channel with the second channel being 180 degrees out of phase. The easiest way to program the reference channel is to use an autopan set to a square wave at 20hz.

In addition, several types of audio entrainment methods are supported. These include binaural beats, monaural beats, and isochronic pulses using either audio tracks, tones or noise.

---

## Audacity Plugin Installation

On Windows and OS X, place new Nyquist plugins in the "Plug-Ins" folder inside your Audacity installation folder and restart Audacity.

Your installation folder is usually under C:\Program Files on Windows computers, or under Mac Hard Disk > Applications on OS X.

On Linux, place new Nyquist plugins in one of the following locations:
 * /usr/share/audacity/plug-ins if Audacity was installed from a repository package
 * /usr/local/share/audacity/plug-ins if you compiled Audacity from source code
 * ~/.audacity-files/plug-ins which is a per-user directory for which super-user privileges are not required (Note: The .audacity-files folder is not created during installation so must be created manually)
 * in a Nyquist directory specified in the AUDACITY_PATH environment variable.
Restart Audacity then new plugins will be visible in either the Effect, Analyze, or Generate menu depending on the Nyquist plugins defined type.

---

## Audacity Chains Installation

Install all required plugins in the Needed Plugins folder. Chains will not work without them.

### Audacity Chains Locations 

 * Windows XP: Documents and Settings\<user name>\Application Data\Audacity\Chains
 * Windows Vista/Windows 7/Windows 8: Users\<user name>\AppData\Roaming\Audacity\Chains
 * OS X: ~/Library/Application Support/audacity/Chains
 * Linux: ~/.audacity-data/Chains

Create a new folder and name it Chains if one doesn't already exist in the above location on your computer. If the Chain does not recognize your installed plugin then use the Edit Chains menu command (under File). Locate the Chain to edit and make note of the values in the Parameters field. Locate the plugin the Chain refers to and add the Parameters back in.

---

## List of Inclusions

### Replacement Audacity Plugins
* **Notch Filter** - this needed to be edited to expand the range to 20khz. Replace factory plugin with this one. Note: Audacity updates might overwrite this change.

### Audacity Mind Machine Suite
* **Audacity Chains** - accessible from the File menu - Apply Chain - in Audacity.
 * **AVS High Pass**
 * **AVS Low Pass**
 * **SS Blue Notch Remove**
 * **SS Blue to Green**
 * **SS Blue to Red**
 * **SS Green Notch Remove**
 * **SS Green to Blue**
 * **SS Green to Red**
 * **SS Normalize 2 Tones**
 * **SS Normalize 3 Tones**
 * **SS Normalize Single Tone**
 * **SS Normalize Soundtrack**
 * **SS Red Notch Remove**
 * **SS Red to Blue**
 * **SS Red to Green**
 * **SS Ref LFO**
 * **SS Ref Normalize**
 * **SS Ref Notch Remove**
* **Effect Plugins**
  * **AudioStrobe Tone Generator Effect** - tone-generator-audiostrobe-effect.ny
  * **SpectraStrobe Tone Generator Channels Effect** - tone-generator-ss-channels-effect.ny
  * **SpectraStrobe Color Effect** - tone-generator-ss-picker-effect.ny
* **Equalization Presets**  - need to be imported into the Equalization effect. Can be placed anywhere on your hard drive.
  * **AudioStrobe Notch**
  * **SS Blue Notch**
  * **SS Green Notch**
  * **SS Red Boost**
  * **SS Red Notch**
  * **SS Red Reduce**
* **Generate Plugins**
  * **AudioStrobe Tone Generator** - tone-generator-audiostrobe.ny
  * **SpectraStrobe Tone Generator Channels** - tone-generator-ss-channels.ny
  * **SpectraStrobe Color Generator** - tone-generator-ss-picker.ny
  * **SpectraStrobe Reference Generator** - tone-generator-ss-ref.ny

### Needed Plugins
* **IsoMod2**
* **PanLFO2a**

### Extra Plugins
* **AM Tone Generator** - AMToneGenerator.ny
* **Binaural**
 * **Binaural Tone** - binaural-tone.ny 
 * **Binaural Tones** - binaural-tones.ny 
 * **Binaural Tone (Effect)** - binaural-effect.ny
* **Binaural Tones with surf 2** - bitone2.ny
* **Binaural Tones from List** - bitonelist.ny
* **Stereo Butterfly [LFO]** - Buttrlfo.ny
* **Regular interval audio splitter** - equasplit.ny
* **FM Tone Generator** - FMToneGenerator.ny
* **HQ-Tone** - hq-tone.ny
* **IsoMod** - isomod.ny
* **Monaural**
 * **Monaural Tone** - monaural-tone.ny
 * **Monaural Tone (Effect)** - monaural-tone-effect.ny
* **Narrowband Noise** - noiseband.ny
* **Pulse Train Generator** - pulse-train-generator.ny
* **PWM** - pwm.ny
* **Shepard glissando** - shepard.ny
* **Surf [LFO]** - surf-lfo.ny
* **Surf [Oxygene]** - surf-oxy.ny
* **Tone Generator**
* **Variable Tremolo** - vari-tremolo.ny

### Docs and Links
 
Folder with documentation, most of which is reproduced here. Also internet links to authors project pages and a tribute page to David Sky, RIP.