# DAS Concat Wiki

## About the repo

Due to storage and bandwidth limitations it is unreasonable to store DAS data in the original spatial and temporal resolutions. This repo provides the unified codebase for reading and concatenating data from FEBUS and Prisma DAS systems. 

## Brief overview

This repo provides means of reading the uncompressed DAS data and perform lossy compression and concatenation. The rate of the temporal and spatial compression could be adjusted in the config file. Program deals by itself with overlaps or gaps in the data (although overlaps are not actively used to check the consistency of the data).

Program could be deployed for autonomous operations on the Linux (using systemd scripts in the repo) or Windows (using built-in Scheduler).

## Documentation 

> Documentation and specifics of the implementation could be found in the [DAS Concat Documentation](./DAS-Concat-Documentation) file.

## Installation and configuration 

> Installation process is described in the [DAS Installation](./DAS-Concat-Installation) file.
