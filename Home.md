# Operating System Final Review



## 1. Disk Scheduling

### Algorithm

#### 1. FCFS - First come, first-served

fair but slow.

#### 2. SSF - shortest-seek-fist

optimize fcfs but **starvation** 

for a small, fixed number of cylinders

#### 3. Scan

- going up and down, like elevator

C-Scan

- after reaching the end, reset to first.

#### 4. Look

- reach the furthest request, reverse immediately

C-Look

- after reaching the furthest request, reset to first

### Examples

#### 1. Hot spot

* middle of disk
* sstf (prevent starvation)
* idle then reset to hot spot

#### 2. Sequential Access

* prefetch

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

## 5. file sharing

* one copy

  cocurrent updates may obtaining trouble

* multiple copy

  waste storage, not consistent














 