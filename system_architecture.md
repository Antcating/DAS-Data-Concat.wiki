# System architecture

The network consists of the following elements:

- Febus-controlled part:
  - Febus DAS system
  - Febus DAS data sender 
- HUJI-controlled part:
  - HUJI receiver and concatenator
  - HUJI NAS
  - HUJI cluster

## Febus's DAS system

The Febus's DAS using is deployed at Mekorot site. The system is connected to the Febus's DAS data sender.

## Febus's DAS data sender

The Febus's DAS data sender is a computer that converts the data to ZMQ packets and sends them over local network to the HUJI receiver and concatenator.

## HUJI receiver and concatenator

The HUJI receiver and concatenator is a computer that receives the data from the Febus's DAS data sender using ZMQ protocol and concatenates the data to the HDF5 file. It consists of the following parts:
   1. ZMQ receiver
   2. HDF5 concatenator

### 1. ZMQ receiver

ZMQ receiver receives the data from the Febus's DAS data sender using ZMQ protocol. The data is received in the form of ZMQ packets. The packets are decoded, data is downsampled and converted to the HDF5 format. The data is saved to the internal storage of the HUJI receiver and concatenator for future concatenation.

### 2. HDF5 concatenator

HDF5 concatenator concatenates the data to the HDF5 files and saves them to the HUJI NAS. The concatenation is performed once a day at 03:00 AM. Data is concatenated in chucks of the defined size. The size of the chunk is defined in the configuration file. The files are saved to HUJI NAS in the directory defiend in configuration file. The files are saved in the following format: `YYYY/YYYYMMDD/YYYYMMDD_{chunk timestamp}.h5

## HUJI NAS

HUJI NAS is a local network storage that is used to store the data. The data is stored in the following format: `YYYY/YYYYMMDD/YYYYMMDD_{chunk timestamp}.h5. After 3 days the original data is deleted from the internal storage of the HUJI receiver and concatenator. 

## HUJI cluster

HUJI cluster is a cluster located at HUJI. The data is transferred to the cluster using the rsync protocol. The data is transferred in the following format: `YYYY/YYYYMMDD/YYYYMMDD_{chunk timestamp}.h5. Transfer is performed once a day at 12:00 PM.

## Alerts and notifications

The system is able to send alerts and notifications to the maintainers. All alerts and notifications are sent to the Telegram channel. The following alerts and notifications are implemented:
- Febus's DAS sender is not sending data and/or HUJI receiver and concatenator is not receiving data
- HUJI receiver and concatenator is not concatenating data (due to the unexpected error during the concatenation process)
- HUJI receiver and concatenator is not transferring data to the HUJI cluster
- Internal storage of the HUJI receiver and concatenator and/or HUJI NAS is nearly full
- HUJI receiver and concatenator is not able to connect to the HUJI NAS
- HUJI receiver and concatenator is not able to connect to the HUJI cluster