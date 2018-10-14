**peppyalsa** is the ALSA plugin which sends a current audio volume level to a named pipe. Any application written in any language (e.g. C, C++, Java, Python etc.) can read that data from the other end of the named pipe and use it for its own purposes. The most common usage is displaying volume level either in GUI or in some hardware device.

Another functionality provided by **peppyalsa** is a **Spectrum Analyzer**. The plugin sends amplitude signal for each frequency band to a specified named pipe. Any application can read that data from the other end of the named pipe and either display it in GUI or in some hardware device.

<p align="center">
[[https://github.com/project-owner/peppyalsa.doc/blob/master/images/peppyalsa.png|alt=peppyalsa]]
</p>

[Next>>](https://github.com/project-owner/peppyalsa.doc/wiki/Why-new-ALSA-plugin%3F)
