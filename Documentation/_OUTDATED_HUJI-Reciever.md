# HUJI Receiver

The HUJI receiver and concatenator is a computer that receives the data from the Febus's DAS data sender using ZMQ protocol and concatenates the data to the HDF5 file.

## Table of Contents

- [HUJI Receiver](#huji-receiver)
  - [Table of Contents](#table-of-contents)
  - [Additional resources:](#additional-resources)
  - [Data specification](#data-specification)
  - [Receiver specification](#receiver-specification)
    - [Connecting to the sender](#connecting-to-the-sender)
    - [Receiving data](#receiving-data)
    - [Decoding data](#decoding-data)
    - [Downsampling data](#downsampling-data)
    - [Saving data](#saving-data)
  - [Schedulling](#schedulling)

## Additional resources:

1. [Source code for HUJI Reciever](https://github.com/Antcating/DAS-Febus-Client)
2. [Installation instructions](./HUJI-Reciever-Installation)


## Data specification

The data is received from the Febus's DAS data sender in the form of ZMQ packets. Data contains 4 seconds of the data with first 2 being the parity data and last 2 being the new data.

## Receiver specification

ZMQ connection is established using PyZMQ library. The receiver operates in REQ mode. The receiver sends the request to the Febus's DAS data sender and waits for responce. The request is composed of timestamp of the last received packet. If the timestamp is not defined, the receiver requests the data with timestamp 0.

### Connecting to the sender

The receiver tries to connect to the Febus's DAS data sender. This connection is done through the local network. The IP and PORT of the Febus's DAS data sender are defined in the configuration file. The receiver tries to connect to the sender until the connection is established.

### Receiving data

If the receiver does not receive the data within the defined timeout (`zmq.RCVTIMEO`, `zmq.SNDTIMEO`), the receiver sends the request again. If the receiver does not receive the data within the defined number of retries (`self.attempts`), the receiver closes ZMQ connection and tries to reconnect from the beginning.

If the receiver receives the packet, the receiver checks the timestamp of the received data. If the timestamp is not equal to the timestamp of the last received packet, the receiver continues processing this packet. The timestamp of the new packet is saved to the temporal file, which can be used upon restart of the receiver. 

### Decoding data

The receiver decodes the data and attibutes using `unpack` library (built-in Python). 

### Downsampling data

The receiver downsamples data to the defined sampling rate in space and in time (defined in the configuration file). If provided in configuration file sampling rates are equal to zero, the receiver does not downsample the data. 

### Saving data

After downsampling the data is saved to internal drive of the HUJI receiver and concatenator in HDF5 format. This is done using the `h5py` library. The data is saved in the following format: `YYYYMMDD/FILENAME_PREFIX_{packet timestamp}.h5`. 

Along-side with the data, the receiver saves the metadata about the data once a day in the JSON format. The metadata contains the following information:
- `packet_time` - timestamp of the last received packet
- `spacing` - array of the temporal and spatial sampling rates
- `origin` - metadata provided by the Febus's DAS system
- `index` - indexed size of the packet in both time and space (from 0 up to size-1)
- `down_factor_space` - downsampling factor in space
- `down_factor_time` - downsampling factor in time
- `unit_size` - size of the data in seconds

## Schedulling

As target system is Linux, the receiver is scheduled using `systemd service`. The service is defined in the `FebusDASClient.service` file. The service is started at the boot and restarted if the receiver is stopped.
