# What was accomplished at each level

## Experiment 1

- TASK 1.1 <mark>kern/pmm/MATIntro/MATIntro.c</mark> -->>  lets upper layers safely check or change any physical page's permission and allocated/unallocated status via functions

- TASK 1.2 <mark>kern/pmm/MATInit/MATInit.c</mark> -->>  after pmem_init() runs at boot, AT[] knows the exact page count (NUM_PAGES) and every real usable page is marked normal and free

- TASK 1.3 <mark>kern/pmm/MATOp/MATOp.c</mark> -->>  palloc() hands you 1 free 4 KB physical frame (or 0 if out of RAM), and pfree(i) gives it back


## Experiment 2

- TASK 2.1 <mark>kern/pmm/MContainer/MContainer.c</mark> -->>  MContainer wraps palloc()/pfree() with per-process page budgets—container_split() carves out a child's budget, and container_alloc()/container_free() hand out or return 1 frame within that limit

- TASK 2.2 <mark>kern/vmm/MPTIntro/MPTIntro.c</mark> -->>  MPTIntro lets upper layers load CR3 and read, write, or clear any PDE or PTE using raw (proc, pde, pte) numbers


## Experiment 2

- TASK 3.1 <mark>kern/vmm/MPTOp/MPTOp.c</mark> -->>  MPTOp lets upper layers read, write, or clear any PDE or PTE using a plain virtual address (*_by_va), and idptbl_init() fills the shared 4 GB identity map_split() carves out a child's budget, and container_alloc()/container_free() hand out or return 1 frame within that limit

- TASK 3.2 <mark>kern/vmm/MPTComm/MPTComm.c</mark> -->>  pdir_init() gives every process its starting kernel-only map, and alloc_ptbl() / free_ptbl() create or delete an empty user page table for any vaddr