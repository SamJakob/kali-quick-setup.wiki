# Kali on Apple Silicon
Follow these steps to set up a VM from scratch.
Then you can clone or re-use that VM.

1. Install UTM for Mac: https://github.com/utmapp/UTM/releases
2. Install 'Kali Bare Metal' for Apple M1: https://www.kali.org/get-kali/#kali-bare-metal
    - NetInstaller works just fine.
    - Install packages as desired.
3. In UTM settings, change the Display settings to 'Console Only'
    - Whilst you're in Settings, you may also with to enable Input -> Invert Mouse Scroll and Sharing -> Enable Clipboard Sharing
4. Boot the VM and install Kali Linux as desired
5. Shut down the VM, and set the Display settings back to 'Full Graphics' (the following settings worked for me)
    ![image](https://user-images.githubusercontent.com/37072691/187042274-eb09eba0-c282-4aaf-837f-044e436c06e7.png)
6. Boot the VM back up and run [the setup script in this repo](https://github.com/SamJakob/kali-quick-setup)