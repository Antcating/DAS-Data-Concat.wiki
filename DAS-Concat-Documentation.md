# 1. DAS Concat Documentation

## 1.1. Table of contents

- [1. DAS Concat Documentation](#1-das-concat-documentation)
  - [1.1. Table of contents](#11-table-of-contents)
  - [1.2. High-level description](#12-high-level-description)
  - [1.3. Technical overview](#13-technical-overview)
    - [1.3.1. Concatenation main loop](#131-concatenation-main-loop)
      - [1.3.1.1. If carry exists](#1311-if-carry-exists)
      - [1.3.1.2. Generate list of files and sort them out](#1312-generate-list-of-files-and-sort-them-out)
      - [1.3.1.3. Reading data from file and concatenation to array](#1313-reading-data-from-file-and-concatenation-to-array)
    - [1.3.2. Saving concatenation array to NAS](#132-saving-concatenation-array-to-nas)
    - [1.3.3. Internal flags](#133-internal-flags)

## 1.2. High-level description 

DAS Concat is a program for concatenation and unification of the data provided by several DAS companies (for now supported FEBUS and Prisma). 

DAS Concat can read original uncompressed data and down-sample it both temporally and spatially for further analysis and long-term storage. It is able read `SEGY` (Prisma) and `HDF5` (FEBUS) files and convert them to the `HDF5` with the standardized data-tables and attributes (see [HUJI HDF5 Format](#huji-hdf5-format)).

This program can be used in the near real-time down-sampling/concatenation scenarios. In our tests, the main limitation for the performance of the program is bandwidth of the connection between PC and storage device and not the math operations.

## 1.3. Technical overview

This project is fully written in Python and uses several external libraries to operate: `h5py` for `HDF5` manipulations and `numpy` for math and `SEGY` operations.


### 1.3.1. Concatenation main loop

The concatenation is performed in the following way:

![Flow diagram](./das-data-concat.png)
*Flow of the program*


#### 1.3.1.1. If carry exists

Program searches for two files stored at the location `NASPATH_final` (from `config.ini` file): `carry.npy` and `last`. If they are present, program will fill the concatenation array with data stored at `carry.npy` at the timestamp stored in the `last` and the starting point for the concatenation. Otherwise, starting timestamp will be set by the first file in the concatenation main loop and the concatenation array will be allocated with no data. 

#### 1.3.1.2. Generate list of files and sort them out

Program scans for sub-directories in the path specified in configuration file and creates global list of files to be processed. 

If `last` is present, files with name-timestamps before `last` are discarded as processed. 

Also, to ensure that DAS Concat only reads directories that already filled up, DAS Concat ignores all files stored in the directories that were modified at the same day when DAS concat was started.

#### 1.3.1.3. Reading data from file and concatenation to array

Program reads files from the list, that are left from the previous step. It loads data from the file, down-samples temporarily and spatially if necessary (as configured in the `config.ini`), check for overlaps with data that is already in the concatenation array and adds data to the array. This loop continues until all the files in the list are processed and data saved in separate concatenation arrays to the NAS.

### 1.3.2. Saving concatenation array to NAS

Program runs in the loop of the previous step until it reaches time-limit `CHUNK_SIZE` (defined in `config.ini`). On the last file of the array it checks if file has to be cut to fill-up the left-over space. If anything left after the cut, program writes the data to the `carry.npy` and writes last processed file to `last`.

Filled-up array is saves to the NAS in the following format: `YYYY/YYYYMMDD/YYYYMMDD_{chunk timestamp}.h5`. The path `NASPATH_final` is defined in the `config.ini`. Data table has name `data_down`. Further details on our HDF5 convention could be found in the [HUJI HDF5 Format](#huji-hdf5-format) section.

---

### 1.3.3. Internal flags

`_offset` – internal flag for FEBUS data, that indicates that time-offset was applied to the data and states the offset as a value. Added on 24/09/2024 and could be found in attributes on the FEBUS data since. **Important**: Data from 23/09/2024 doesn't have this flag, but offset is already applied. For earlier data see `_packet_time` flag.

`_packet_time` – [**LEGACY**] flag for FEBUS data, that shows that offset was retroactively applied to the data. Offset ensures that timestamp of the data is **on the beggining of the packet**. It stores the original timestamp of the data. Could be found in the data before 23/09/2024.