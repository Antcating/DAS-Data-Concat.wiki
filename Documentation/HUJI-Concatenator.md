# HUJI Concatenator


## Table of contents

- [HUJI Concatenator](#huji-concatenator)
  - [Table of contents](#table-of-contents)
  - [Additional external resources:](#additional-external-resources)
- [Top-level description](#top-level-description)
  - [Concatenation](#concatenation)
    - [Reading directories](#reading-directories)
    - [Reading files](#reading-files)
    - [Concatenation](#concatenation-1)
      - [Two-list concatenation](#two-list-concatenation)
    - [Saving data to NAS](#saving-data-to-nas)
  - [Schedulling](#schedulling)

The HUJI concatenator concatenates the data to the HDF5 files and saves them to the HUJI NAS. The concatenation is performed once a day at 03:00 AM. Data is concatenated in chucks of the defined size. The size of the chunk is defined in the configuration file. The files are saved to HUJI NAS in the directory defiend in configuration file. The files are saved in the following format: `YYYY/YYYYMMDD/YYYYMMDD_{chunk timestamp}.h5

## Additional external resources:

1. [Source code for HUJI Concatenator](https://github.com/Antcating/DAS-Febus-Concat)
2. [Installation instructions](./HUJI-Concatenator-Installation)

# Top-level description

## Concatenation

The concatenation is performed using the `h5py` library. The concatenation is started at 03:00 AM. The concatenation is performed in the following way:

### Reading directories
The concatenator scans for the directories in the path specified in the configuration file. The directories are scanned in the following format: `YYYY/YYYYMMDD`. The directories are sorted by date. All directories are checked if they were already concatenated. If the diretory was already concatenated, the concatenator skips it.

### Reading files

On the first iteration over the files in the directory, concatenator reads attributes from the JSON file to get the information about the data. The attributes are defined in the section [Saving Data](HUJI-Reciever.md/#saving-data). 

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

## Schedulling

As target system is Linux, the receiver is scheduled using `systemd service`. The service is defined in the `FebusConcatDaily.service` file. The service is started at the specified time.