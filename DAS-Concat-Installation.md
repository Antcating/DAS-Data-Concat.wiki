# 1. DAS Concat Installation

## 1.1. Table of Contents
- [1. DAS Concat Installation](#1-das-concat-installation)
  - [1.1. Table of Contents](#11-table-of-contents)
  - [1.2. Installation](#12-installation)
    - [1.2.1. Prerequisites](#121-prerequisites)
    - [1.2.2. Clone DAS Concat repo](#122-clone-das-concat-repo)
    - [1.2.3. Virtual environment and dependencies](#123-virtual-environment-and-dependencies)
    - [1.2.4. Configuration](#124-configuration)
  - [1.3. Usage ](#13-usage-)
    - [1.3.1. Manual use](#131-manual-use)
      - [1.3.1.1. Using Python](#1311-using-python)
      - [1.3.1.2. Using bash](#1312-using-bash)
    - [1.3.2. Scheduling](#132-scheduling)
      - [1.3.2.1. Configure systemd service](#1321-configure-systemd-service)
      - [1.3.2.2. Configure systemd timer](#1322-configure-systemd-timer)
      - [1.3.2.3. Activating timer](#1323-activating-timer)

## 1.2. Installation

### 1.2.1. Prerequisites  

To install the DAS Concat you will have to use Python version `>=3.10`

### 1.2.2. Clone DAS Concat repo

Using git:

```bash
git clone https://github.com/Antcating/DAS-Data-Concat.git
cd DAS-Data-Concat
```

### 1.2.3. Virtual environment and dependencies

Create virtual environment for Packet Concatenation:

```bash
python3 -m venv .venv_concat
```

Activate virtual environment (bash):
```bash
source .venv_concat/bin/activate
```

Install required modules
```bash
pip install -r requirements_concat.txt
```

### 1.2.4. Configuration

Before running the program, you have to edit the config file `config.ini`. The file contains self-descriptive comments, but if some settings seems unclear, I advice you to read the [Documentation](./DAS-Concat-Documentation) for more details on the config file.

## 1.3. Usage <a name = "usage"></a>

Program will scan `LOCALPATH` directory (provided in `config.ini`) for sub-directories and store them for further processing.

### 1.3.1. Manual use

#### 1.3.1.1. Using Python 

If you want to run concatenation once, you can do this using Python directly:

Activated virtual environment

```bash
source .venv_concat/bin/activate
```
Run Packet Concatenation
```bash
python3 src/concat.py
```

#### 1.3.1.2. Using bash 

In the root of the project I provide `bash` wrapper around Python project, which sets up PATH, virtual environment by itself and launched the program by itself.  

To use `bash` script, you will have to setup it: 
In the `concat.sh` in root directory of the project change `PROJECT_PATH` to **absolute PATH of root directory of this project**.

> Example:
```
# Changing directory to main project directory
pushd /home/earthquake_lover/Projects/DAS-Data-Concat
```

Change `concat.sh` permissions to include execute permission (700):
```
> chmod 700 concat.sh
``` 

Run the project
```
> bash concat.sh
```

### 1.3.2. Scheduling

You can setup scheduling using cron or any other scheduling software. This repository provide plug-and-play `systemd` service and timer.

If you want to use `systemd-timer` Ensure that your system uses systemd:
```
Input:
> systemd --version

Output: 
< systemd 252 (252.17-1~deb12u1)
```

If your system uses you can proceed with scheduling:

**Make sure to complete [Using Bash](#using-bash)**. We will use `concat.sh` in your scheduling script.

In the `systemd` directory you can find every `systemd` service and timer we will use.

#### 1.3.2.1. Configure systemd service

You have to edit `DasConcatDaily.service` by changing `PROJECT_PATH` to create **absolute PATH to `concat.sh`** (by default it would be the same PATH you provided in `concat.sh`).

> Example:
```
[Service]
ExecStart=/bin/bash /home/earthquake_lover/Projects/DAS-Data-Concat/concat.sh
```

#### 1.3.2.2. Configure systemd timer

By default systemd timer will run Packet Concatenation once per day at 3am local time. If you want to change frequency or starting time, you can change `DasConcatDaily.timer`

> Example:
> 
```
[Timer]
OnCalendar=*-*-* 3:00:00    # This setup runs concat.sh once per day at 3am.
Persistent=true
```
> Note: By default timer has property `Persistent=true` to enable the timer to start the scheduled concatenation even after complete lost power on the machine during the expected time period

#### 1.3.2.3. Activating timer

Now you can proceed with providing `systemd` with new service and timer:

Copy service and timer to `/etc/systemd/system` directory:
```
sudo cp systemd/DasConcatDaily.service /etc/systemd/system
sudo cp systemd/DasConcatDaily.timer /etc/systemd/system
```

Activate timer using `systemctl`:
```
sudo systemctl enable DasConcatDaily.timer
sudo systemctl daemon-reload
sudo systemctl start DasConcatDaily.timer
```

Hooray! Timer is set up and will automatically run concatenation once a day. To check that timer was successfully activated we can run: 

```
systemctl list-timers
```

Among listed timers you would be able to see `DasConcatDaily.timer`, which activates `DasConcatDaily.service`
