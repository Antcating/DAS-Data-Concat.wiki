# 1. DAS Concat Documentation

## 1.1. Table of contents

- [1. DAS Concat Documentation](#1-das-concat-documentation)
  - [1.1. Table of contents](#11-table-of-contents)
  - [1.2. High-level description](#12-high-level-description)
  - [1.3. Technical overview](#13-technical-overview)
    - [1.3.1. Concatenation](#131-concatenation)
      - [1.3.1.1. Using carry](#1311-using-carry)
      - [1.3.1.2. Reading directories](#1312-reading-directories)
      - [1.3.1.3. Reading files](#1313-reading-files)
    - [1.3.2. Concatenation](#132-concatenation)
      - [1.3.2.1. Two-list concatenation](#1321-two-list-concatenation)
    - [1.3.3. Saving data to NAS](#133-saving-data-to-nas)
    - [1.3.4. Schedulling](#134-schedulling)
    - [](#)

## 1.2. High-level description 

DAS Concat is a program for concatenation and unification of the data provided by several DAS companies (for now supported FEBUS and Prisma). 

DAS Concat can read original uncompressed data and down-sample it both temporally and spatially for further analysis and long-term storage. It is able read `SEGY` (Prisma) and `HDF5` (FEBUS) files and convert them to the `HDF5` with the standardized data-tables and attributes (see [HUJI HDF5 Format](#huji-hdf5-format)).

This program can be used in the near real-time down-sampling/concatenation scenarios. In our tests, the main limitation for the performance of the program is bandwidth of the connection between PC and storage device and not the math operations.

## 1.3. Technical overview

This project is fully written in Python and uses several external libraries to operate: `h5py` for `HDF5` manipulations and `numpy` for math operations.

![Flow diagram](./das-data-concat.png)
*Flow of the program*

### 1.3.1. Concatenation

The concatenation is performed in the following way:

#### 1.3.1.1. Using carry

Program searches for two files stored at the location `NASPATH_final` (from `config.ini` file): `carry.npy` and `last`. If they are present, program will start with data stored at `carry.npy` at the timestamp stored in the `last` and the starting point for the concatenation. Otherwise, starting timestamp will be set by the first file in the concatenation main loop.

#### 1.3.1.2. Reading directories

Program scans for sub-directories in the path specified in configuration file. The directories are sorted by date. All directories are checked if they were already concatenated. If the diretory was already concatenated, the concatenator skips it.

#### 1.3.1.3. Reading files

On the first iteration over the files in the directory, concatenator reads attributes from the JSON file to get the information about the data. The attributes are defined in the section [Saving Data](HUJI-Reciever/#saving-data). 

The concatenator scans selected directory for files which end with `.h5`. Finds last concatenated file and starts concatenation from the nearest in the list of files. 

### 1.3.2. Concatenation

The concatenator concatenates the data to the file until the file size is equal to the defined chunk size. If the file size is larger than the defined chunk size, the concatenator closes the file and starts concatenation to the new file.

If data contains the gaps, the concatenator concatenates the data until the gap. The concatenator closes the file and starts concatenation to the new file. 

If the concatenator reaches the end of the day, the concatenator closes the file and starts concatenation to the new file. 

The concatenator concatenates the data until the end of the directory.

#### 1.3.2.1. Two-list concatenation

The concatenator concatenates the data in two lists: `major` and `minor`. The `major` and `minor` lists contain even and odd packets respectively. The concatenator concatenates the data in the following way:
- If previously concatenated packet has the timestamp that smaller than the timestamp of the next file in `major` list by unit size of the packet, the concatenator concatenates data with the packet from the `major` list.
- If previously concatenated packet has the timestamp that is larger than the timestamp of the next file in `major` list by unit size of the packet, the concatenator tries concatenate data with the packet from the `minor` list.
- If the concatenator cannot concatenate data with the packet from the `minor` list, the data has a gap. The concatenator closes the file and starts concatenation to the new file.

This approach allows to eliminate unnecessary resizes of the numpy arrays (which wold be necessary if the concatenator would concatenate data in one list, due to 2 seconds parity).

### 1.3.3. Saving data to NAS

The concatenator saves the data to the NAS in the following format: `YYYY/YYYYMMDD/YYYYMMDD_{chunk timestamp}.h5`. The path is defined in the configuration file. The concatenator saves the data to the NAS mounted to the HUJI receiver and concatenator.

---

### 1.3.4. Schedulling

As target system is Linux, the receiver is scheduled using `systemd service`. The service is defined in the `FebusConcatDaily.service` file. The service is started at the specified time.


###