The easiest way to use the plugin is to deploy binary and configuration files fetched from GitHub. First, clone the plugin repository on your computer:
```
git clone https://github.com/project-owner/peppyalsa.git
```
Let's assume that the cloning command was executed in folder **/home/pi**. The command creates the folder **/home/pi/peppyalsa**.

Copy plugin library **/home/pi/peppyalsa/libs/libpeppyalsa.so** to the folder **/usr/local/lib**:
```
sudo cp /home/pi/peppyalsa/libs/libpeppyalsa.so /usr/local/lib/
```
Copy the default ALSA configuration file **asound.conf** to the **/etc** folder:
```
sudo cp /home/pi/peppyalsa/alsa-config/asound.conf /etc
```
That's it. After completing these steps you can start using **peppyalsa** plugin for example by running any audio player:
```
aplay -D peppyalsa /usr/share/sounds/alsa/Side_Left.wav
```
The plugin will send VU Meter signal to the named pipe with default name **/home/pi/myfifo**. The name can be changed in the plugin settings in ALSA configuration file **asound.conf**.

[<<Previous](https://github.com/project-owner/peppyalsa.doc/wiki/Installation) | [Next>>](https://github.com/project-owner/peppyalsa.doc/wiki/Expert)
