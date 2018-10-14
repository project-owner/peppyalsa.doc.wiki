### Data flow

The following image shows the data flow between different components involved into the process of displaying spectrum data:

<p align="center">
[[https://github.com/project-owner/peppyalsa.doc/blob/master/images/sa-flow.png|alt=vu-flow]]
</p>

### Using Peppy Player

[Peppy Player](https://github.com/project-owner/Peppy.doc/wiki) can be used as the example of software Spectrum Analyzer which is using **peppyalsa** plugin. Starting from Goya Edition the player will have Spectrum Analyzer screensaver:

<p align="center">
[[https://github.com/project-owner/peppyalsa.doc/blob/master/images/spectrum.png|alt=spectrum]]
</p>

Additional program can be written in any language and output spectrum signal to the available hardware interface (e.g. Serial, I2C etc.). That can allow to create hardware Spectrum Analyzer which could looks like this:

<p align="center">
[[https://github.com/project-owner/peppyalsa.doc/blob/master/images/sa-example.png|alt=sa-example]]
</p>

### Writing your own program

The following image explains the data structure in the pipe for the Spectrum Analyzer:

<p align="center">
[[https://github.com/project-owner/peppyalsa.doc/blob/master/images/sa-bytes.png|alt=vu-bytes]]
</p>

[<<Previous](https://github.com/project-owner/peppyalsa.doc/wiki/VU-Meter-Usage)