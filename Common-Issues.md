# https://ttsvoicewizard.com/docs/getting-started/TextInVRChat#osc-debug-shows-parameters-solution-to-most-cases

# Text flickering in/out and being unable to fill the box

[Write defaults](https://notes.sleightly.dev/write-defaults/) are 99% of the time the issue, you will have to turn them all **OFF**. If your avatar has issues after this, look into creating a reset layer.
It _may_ also work with them all **ON**, but i haven't tested if it works perfectly in all scenarios

# Not working at all / OSC not sending 

1. Make sure OSC is enabled!

![EnableOSC](https://raw.githubusercontent.com/killfrenzy96/KillFrenzyAvatarText/main/Images/EnableOSC.gif)

2. In the same menu, try "Reset OSC Config"

3. Delete the OSC folder in %appdata%..\LocalLow\VRChat

4. Make sure no other program is hogging port 9000 (check resource manager)

# (TTS-Voice-Wizard) Text spaced out 

please make sure your parameter sync count in the settings **matches up** to what you installed!

![image](https://github.com/Frosty704/Billboard/assets/36753686/2c2f3da5-e5b2-4041-a450-4e4f4676fb1d)

# Text growing with distance / misalligned

Turn this OFF in the text material

![image](https://github.com/Frosty704/Billboard/assets/36753686/e9be80f6-01d2-4c84-8fa5-4d80f0b82d5d)


# (TextboxSTT) Text spaced out 

TextboxSTT should auto detect the sync count by listening to 9001, if you have an OSC program already listening (max 1) that can be it and you will require an OSC router.

If not, try resetting OSC config## 

# Hiragana character 'ふ' at character 37, value -127

https://github.com/Frosty704/Billboard/assets/36753686/0e8c1fdb-9ca9-4db0-9ec1-13f1906691a8

Usually due to the presence of certain scripts in your project such as modular avatar, or d4rk's avatar optimizer

