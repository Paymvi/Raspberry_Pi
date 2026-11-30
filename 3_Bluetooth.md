### Add bluetooth device

This is easy.

Just go to the top right of the taskbar and you will see the bluetooth icon.
Click it → **Add Device...** → put your speaker/headphones in pairing mode → pick it from the list → **Pair**.

<img src="./img/pi-bluetooth-1.jpg" alt="pi bluetooth" width="500"/>

Here, I was able to connect my speaker!

To send audio to it, right-click the **speaker icon** in the taskbar and choose your Bluetooth device as the output.

No bluetooth icon? Run `sudo rfkill unblock bluetooth` and reboot.

