## Configuration of Cemu to use SteamDeckGyroDSU

Cemu version: 2.0

1. Install **SteamDeckGyroDSU** on Steam Deck
2. Open Cemu on host PC (or Steam Deck)
3. Select *Options* -> *Input Settings*

![image](https://github.com/kmicki/SteamDeckGyroDSU/assets/1463619/58c546b0-8fb1-4656-90d3-031b495069be)

4. Select **Wii U GamePad** as *Emulated Controller*

![image](https://github.com/kmicki/SteamDeckGyroDSU/assets/1463619/eb04420e-b3b2-44b4-8867-64258fc4a1e6)

5. Click *+* button near the *Controller* field.

![image](https://github.com/kmicki/SteamDeckGyroDSU/assets/1463619/730b8b67-3bc9-4ca0-aa65-883b07f11cf1)

6. Select *API*: **DSUController**. 
7. Input IP of Steam Deck (if Cemu is running on Steam Deck, input 127.0.0.1).
8. Open the *Controller* list and wait until Cemu detects the controller (**Controller 1** will show up after a while).
9. Choose **Controller 1** and click *Add*.

![image](https://github.com/kmicki/SteamDeckGyroDSU/assets/1463619/8ed331e4-0715-4c42-8d0d-e7abb70bb26a)

10. Make sure that **Controller 1 [DSUController]** is selected as *Controller*.

![image](https://github.com/kmicki/SteamDeckGyroDSU/assets/1463619/934055b9-d43b-47a0-ba04-50b64d308398)

11. Click *Settings*.
12. Check *Use motion*. Click *OK*.

![image](https://github.com/kmicki/SteamDeckGyroDSU/assets/1463619/7a1a0c99-54b7-475c-bef3-7a7cb1e75af1)

13. Done.

Remark: All controllers in the *Controller* dropdown list are used for emulating the Wii U GamePad simultaneously. DSUController will be used for motion only. Another controller has to be added (if not present already, e.g. XInput Controller) to configure button presses/axes etc.