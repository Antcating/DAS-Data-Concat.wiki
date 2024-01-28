# Documentation

- [Documentation](#documentation)
- [HUJI Receiver](#huji-receiver)
  - [Data specification](#data-specification)
  - [Receiver specification](#receiver-specification)
    - [Connecting to the sender](#connecting-to-the-sender)
    - [Receiving data](#receiving-data)
    - [Decoding data](#decoding-data)
    - [Downsampling data](#downsampling-data)
    - [Saving data](#saving-data)
  - [Schedulling](#schedulling)
- [HUJI Concatenator](#huji-concatenator)
  - [Concatenation](#concatenation)
    - [Reading directories](#reading-directories)
    - [Reading files](#reading-files)
    - [Concatenation](#concatenation-1)
      - [Two-list concatenation](#two-list-concatenation)
    - [Saving data to NAS](#saving-data-to-nas)
- [Logging](#logging)
  - [File logging](#file-logging)
  - [Telegram logging](#telegram-logging)
- [Alerts and notifications](#alerts-and-notifications)

# HUJI Receiver

The HUJI receiver and concatenator is a computer that receives the data from the Febus's DAS data sender using ZMQ protocol and concatenates the data to the HDF5 file.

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

# HUJI Concatenator

The HUJI concatenator concatenates the data to the HDF5 files and saves them to the HUJI NAS. The concatenation is performed once a day at 03:00 AM. Data is concatenated in chucks of the defined size. The size of the chunk is defined in the configuration file. The files are saved to HUJI NAS in the directory defiend in configuration file. The files are saved in the following format: `YYYY/YYYYMMDD/YYYYMMDD_{chunk timestamp}.h5

## Concatenation

The concatenation is performed using the `h5py` library. The concatenation is started at 03:00 AM. The concatenation is performed in the following way:

### Reading directories
The concatenator scans for the directories in the path specified in the configuration file. The directories are scanned in the following format: `YYYY/YYYYMMDD`. The directories are sorted by date. All directories are checked if they were already concatenated. If the diretory was already concatenated, the concatenator skips it.

### Reading files

On the first iteration over the files in the directory, concatenator reads attributes from the JSON file to get the information about the data. The attributes are defined in the section [Saving Data](#saving-data). 

The concatenator scans selected directory for files which end with `.h5`. Finds last concatenated file and starts concatenation from the nearest in the list of files. 

### Concatenation

The concatenator concatenates the data to the file until the file size is equal to the defined chunk size. If the file size is larger than the defined chunk size, the concatenator closes the file and starts concatenation to the new file.

If data contains the gaps, the concatenator concatenates the data until the gap. The concatenator closes the file and starts concatenation to the new file. 

If the concatenator reaches the end of the day, the concatenator closes the file and starts concatenation to the new file. 

The concatenator concatenates the data until the end of the directory.

#### Two-list concatenation

The concatenator concatenates the data in two lists: `major` and `minor`. The `major` and `minor` lists contain even and odd packets respectively. The concatenator concatenates the data in the following way:
- If previously concatenated packet has the timestamp that smaller than the timestamp of the next file in `major` list by unit size of the packet, the concatenator concatenates data with the packet from the `major` list.
- If previously concatenated packet has the timestamp that is larger than the timestamp of the next file in `major` list by unit size of the packet, the concatenator tries concatenate data with the packet from the `minor` list.
- If the concatenator cannot concatenate data with the packet from the `minor` list, the data has a gap. The concatenator closes the file and starts concatenation to the new file.

This approach allows to eliminate unnecessary resizes of the numpy arrays (which wold be necessary if the concatenator would concatenate data in one list, due to 2 seconds parity).

### Saving data to NAS

The concatenator saves the data to the NAS in the following format: `YYYY/YYYYMMDD/YYYYMMDD_{chunk timestamp}.h5`. The path is defined in the configuration file. The concatenator saves the data to the NAS mounted to the HUJI receiver and concatenator.

# Logging 

## File logging

Logging is performed using the `logging` library. The logs are saved `LOCALPATH` defined in the configuration file. The logs are written to the file `log`. The logs are rotated by size: the maximum size of the log is 100Mb. The logs are backed up 10 times. 

## Telegram logging

Also, the critical logs are sent to the Telegram channel. The Telegram channel and Telegram bot are defined in the configuration file.

# Alerts and notifications

The system is able to send alerts and notifications to the maintainers. All alerts and notifications are sent to the Telegram channel. The following alerts and notifications are implemented:
- Febus's DAS sender is not sending data and/or HUJI receiver and concatenator is not receiving data
- HUJI receiver and concatenator is not concatenating data (due to the unexpected error during the concatenation process)
- HUJI receiver and concatenator is not transferring data to the HUJI cluster
- Internal storage of the HUJI receiver and concatenator and/or HUJI NAS is nearly full
- HUJI receiver and concatenator is not able to connect to the HUJI NAS
- HUJI receiver and concatenator is not able to connect to the HUJI cluster