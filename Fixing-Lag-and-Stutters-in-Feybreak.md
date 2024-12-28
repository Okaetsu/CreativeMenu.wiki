Since Feybreak released there has been issues with UE4SS causing stutter either actively or whenever the game autosaves, however there's a fix for it:

1. Install the latest experimental version of [UE4SS](https://github.com/UE4SS-RE/RE-UE4SS/releases/download/experimental/UE4SS_v3.0.1-240-g1244004.zip).

2. Navigate to where your UE4SS is installed and open UE4SS-settings.ini or just UE4SS-settings if you have extensions disabled.

![image](https://github.com/user-attachments/assets/e595f512-ea1d-4eec-8f39-d0d0e24e7de2)

3. Change `bUseUObjectArrayCache` to false.

![image](https://github.com/user-attachments/assets/3665688d-1ca4-4a7d-8294-46b0cc21a476)

4. Done, you should be stutter free now.