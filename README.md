tool to setting backlight level of A4TECH wired mouse

it is fork of **[maxmati/a4tech-bloody-linux-driver](https://github.com/maxmati/a4tech-bloody-linux-driver)**. purposes are more simple using(migration to unix-like utility) and installation(less dependencies), more supported mouses and more clear code base.

differences by original repository in using:
1. compiling with only make(without CMake)
2. add support of Bloody A60

planned improves:
1. migration to unix-like style of utility
2. add install script and using without sudo

settings are working only in current session

## Ubuntu 24.04 requirements

```
sudo apt install g++ make libusb-1.0-0-dev
git clone https://github.com/lettersmatter/bldlight
cd ./bldlight
make
```

## Some commands for debug

Get USB PID of device:
```
lsusb -d 09da: | cut -d ' ' -f6 | cut -d ':' -f2
```

## Edits to add another mouse

Add PID to mouselist.hpp:
  add line with PID and add name to COMPATIBLE_PIDS variable as all the other mouses.
  add 3 lines: case, name and break; as all the other mouses.

## Run example

```
sudo ./bldlight

Available devices:
36:Bloody V7
Enter device address: 36

Current backlight level: 3
Select backlight level(0-3):0
```
