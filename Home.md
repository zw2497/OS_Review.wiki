# Operating System Final Review



## 1. Disk Scheduling

### Algorithm

#### FCFS - First come, first-served

fair but slow.

#### SSF - shortest-seek-fist

optimize fcfs but **starvation** 

for a small, fixed number of cylinders

#### Scan

- going up and down, like elevator

C-Scan

- after reaching the end, reset to first.

#### Look

- reach the furthest request, reverse immediately

C-Look

- after reaching the furthest request, reset to first

#### Hot spot

* middle of disk
* sstf (prevent starvation)
* idle then reset to hot spot

## 2. RAID

protect from single failure

### RAID1

duplicate disks

### RAID3

parity disk

### RAID5

spread parity bit

## 3. Block and Character Devices

### Character Devices

- keyboard

  Sequential access

  Arbitrary data size

### Block

- disk

  Random access

  fixed size

## 4. Blocking and Non_blocking I/O

### Blocking

Block itself

### Non-blocking

- a user interface that receives keyboard and mouse input

- a video application that reads frames from a file on disk while simultaneously decompressing and
  displaying the output on the display.

### improving performance

- Reduce data copies

- Reduce context switches
- Reduce interrupt (network card designed for a buffer)













 