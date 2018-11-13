Here is the example of the plugin configuration for Spectrum Analyzer functionality:
```
pcm_scope.peppyalsa {
        type peppyalsa
        spectrum "/home/pi/myfifosa"
        spectrum_max 100
        spectrum_size 30
}
```
* **type** - this parameter defines the name of the ALSA plugin. This is required parameter and it should always be **peppyalsa**
* **spectrum** - this is optional parameter which can be used to define the name of the named pipe. If this parameter was not defined then the plugin will use the default name **/home/pi/myfifosa**. If the named pipe with such name doesn't exist then the plugin will create one. If VU Meter and Spectrum Analyzer are used together then the names of the named pipes should be different.
* **spectrum_max** - this parameter defines the maximum value of the amplitude signal for each frequency band.
* **spectrum_size** - this parameter defines the number of frequency bands in Spectrum Analyzer. 

The following image explains the meaning of such parameters as **spectrum_max** and **spectrum_size**:

<p align="center">
[[https://github.com/project-owner/peppyalsa.doc/blob/master/images/sa.png|alt=sa]]
</p>

[<<Previous](https://github.com/project-owner/peppyalsa.doc/wiki/VU-Meter) | [Next>>](https://github.com/project-owner/peppyalsa.doc/wiki/Plugin-Usage)
