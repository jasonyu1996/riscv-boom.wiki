BOOM notes

# Structure

## Pipeline

<img src="Boom.images/image-20191210172905918.png" alt="image-20191210172905918" style="zoom:50%;" />

<img src="https://docs.boom-core.org/en/latest/_images/boom-pipeline-detailed.png" alt="Detailed BOOM Pipeline" style="zoom:30%;" />

### Stages

```
// BOOM has the following (conceptual) stages:
//   if0 - Instruction Fetch 0 (next-pc select)
//   if1 - Instruction Fetch 1 (I$ access)
//   if2 - Instruction Fetch 2 (instruction return)
//   if3 - Instruction Fetch 3 (enqueue to fetch buffer)
//   if4 - Instruction Fetch 4 (redirect from bpd)
//   dec - Decode
//   ren - Rename1
//   dis - Rename2/Dispatch
//   iss - Issue
//   rrd - Register Read
//   exe - Execute
//   mem - Memory
//   sxt - Sign-extend
//   wb  - Writeback
//   com - Commit
```

#### Front-end (Instruction fetch + branch prediction)

<img src="Boom.images/image-20191210173638211.png" alt="image-20191210173638211" style="zoom:50%;" />

* I$: virtually indexed, instantiated from Rocket
* BHR hashing:
* Fetch buffer: holds fetch packets which are sets of consecutive instructions along with meta-data that are sent to the backend (which basically are basically the major input to the backend)
* 

## Directory

### BPU: branch predictor unit

<img src="Boom.images/image-20191210163827864.png" alt="image-20191210163827864" style="zoom:50%;" />

### Common

<img src="Boom.images/image-20191210163856768.png" alt="image-20191210163856768" style="zoom:50%;" />

### EXU: execution and core

<img src="Boom.images/image-20191210163926835.png" alt="image-20191210163926835" style="zoom:50%;" />

* **core**: boom processor core

  * BoomCore

* decode: instruction decoder

* dispatch: instruction dispatcher

* fp-pipeline: floating point datapath pipeline

* rob: reorder buffer

* execution-units

* issue-units

* register-read

  * Func-unit-decode: UOP opcode decoder (to get functional unit control signals)

* rename

  

### IFU: Instruction Fetch Unit

<img src="Boom.images/image-20191210164001946.png" alt="image-20191210164001946" style="zoom:50%;" />

* ?branch-checker
* fetch-buffer
  * FetchBufferResp
  * FetchBuffer
* fetch-control-unit
  * FetchBundle: signal bundle stored in FetchBuffer
* fetch-monitor: verifies UOPS and their PCs
* ?fetch-target-queue: a queue of fetch addresses and corresponding branch prediction snapshots
* ?frontend
* icache: instruction cache

### LSU: Load-Store Unit

<img src="Boom.images/image-20191210164103117.png" alt="image-20191210164103117" style="zoom:50%;" />

* dcache: data cache
* lsu: load-store unit
* ?mshrs:
* prefetchers: data prefetchers
  * DataPrefetcher: base class for data prefetchers
  * **NLPrefetcher**: next-line prefetcher
  * NullPrefetcher: does not prefetch
* tlb:
  * NBDTLB: non-blocking TLB

### Util

<img src="Boom.images/image-20191210164124427.png" alt="image-20191210164124427" style="zoom:50%;" />

* ?elastic-reg
* ?elastic-sram
* ?seqmem-transformable: Transformable SeqReadMem

# Load-Store Unit

* Load-address queue
* Store-address queue
* Store-data queue