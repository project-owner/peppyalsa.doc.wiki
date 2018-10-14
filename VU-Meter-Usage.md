The **peppyalsa** plugin has the [example pipe reader program written in **C**](https://github.com/project-owner/peppyalsa/blob/master/src/peppyalsa-client.c). It can be used to learn the logic of reading data from the named pipe. When the program is running it reads data from the named pipe and shows ASCII VU Meter:

<p align="center">
[[https://github.com/project-owner/peppyalsa.doc/blob/master/images/client.png|alt=client]]
</p>

To compile the program:
```
cd /home/pi/peppyalsa/src
gcc peppyalsa-client.c -o peppyalsa-client
```
To run the program:
```
./peppyalsa-client
```

### Data format in the pipe

The plugin always sends the signal for two channels to the named pipe even if the signal is mono. The maximum value in each channel is 32767 (can be reduced using parameter **fifo_vu_max_value**). Therefore two bytes are used for each channel. The signal in pipe is the stream of bytes. The first byte in the stream is the low byte of the **LEFT** channel. The second byte is the high byte of the **LEFT** channel. The third byte is the low byte of the **RIGHT** channel. And the fourth byte is the high byte of the **RIGHT** channel. And so on...
