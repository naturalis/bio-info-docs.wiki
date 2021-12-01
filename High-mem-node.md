# Special COVID-19 policy measures

**In light of the unusual situation at time of writing, the following immediate measures are taken to ensure continuity of operation of the high mem node:**

- **Compute capacity overruns (degraded performance, crashes, other incidents) will be minimized technologically by a strict SLURM configuration policy of serial jobs, on a first-in-first-out basis.**
- **The provisional admin team (Rutger Vos, Dick Groenenberg, Jan Macher) jointly manage the resource by performing software installs, managing user accounts, and addressing incidents. This may include killing processes that risk overloading the infrastructure.**
- **Incidents resulting from inappropriate usage may result in the termination of user accounts at the discretion of the provisional admin team.**
- **New user accounts are only added in connection with projects from [the bioinformatics projects list](https://docs.google.com/spreadsheets/d/19zcrP2D3ZrUUULI1-ZiBup0k0Z9j74iwJyQnbKf8e68/edit#gid=1493230267).**

These immediate measures will be followed, as the developing situation permits, by the upgrade plans that are elaborated upon in the remainder of this document.

# Summary of upgrade plans

This document summarizes the lessons learned from running a 1.0 implementation of a multi-user, high-performance compute cluster built around O&O's investment in working memory (i.e. 1TB RAM). The issues that were encountered are fixable, but require a migration to a reconfigured system. The recommendations for this migration are as follows:

- Hardware resources are no longer allocated and managed by OpenStack but made available as 'bare metal'.
- The equivalent in real hardware as was assigned to the OpenStack project should be sufficient, provided that the research data management dossier progresses, both in terms of policy and infrastructure for archival storage.
- The basic multi-user system is maintained but becomes more restrictive in user data storage quota and number of jobs to launch concurrently.
- Administration of this system is handled by an admin team from O&O, who operate with a ticketing system for tracking progress on tasks and incidents.
- This migration should be enacted late in the summer (e.g. August), when student projects are at a low.

# Background

## HPC hardware requirements

The Research and Education sector has invested in extra working memory (RAM) by acquiring a unit of 1TB. This is a precious resource that can be leveraged for high-performance computing (HPC), provided all other components required for a working system are also sufficiently provisioned and configured. In terms of hardware, these components are the following:

- **CPU** - this is the hamster wheel that does the actual computing, so this also needs to be both fast but also somehow parallelized (i.e. multiple hamster wheels, spinning side by side, very quickly). Although relatively many _virtual_ CPUs have been allocated to high mem system version 1.0, performance is suboptimal for reasons outlined below.
- **Storage** - our research generates more and more raw input data, and analysis workflows also generate intermediate data that requires yet more storage. Within this context, it is useful to make a distinction between _archival_ storage on the one hand, e.g. for immutable, raw input data, and _working_ storage for data that is actively being processed on the other. The former can be cheaper and slower (but bigger), the latter should be faster but consequently will be smaller and more expensive. At the onset of high mem 1.0, only limited fast storage was assigned. Some network storage has since been added but both are a haphazard mix of _archival_ and _working_ storage.

## Putting components together

The approach so far has been to provision the 1TB RAM unit out of the pool of existing hardware (CPU and storage) from the server racks of Naturalis co-located at an off-site data center. This hardware is administered using [OpenStack](https://en.wikipedia.org/wiki/OpenStack). Integrated into this system, the 1TB RAM unit is part of an OpenStack _project_ where quota for other hardware components (CPU, Storage) are determined at project start in order to allow putting together high mem instances however researchers see fit. As actual needs arise, real CPU resources are then allocated in the overall OpenStack pool. In terms of performance, this has some important consequences. The 64 CPUs that OpenStack allocates to the project are _virtual_: there is not a specific rack that has this number of real CPUs dedicated to the 1TB RAM unit, rather, these resources are scavenged in chunks out of the rest of the OpenStack pool. This incurs some performance overhead that manifests especially when multiple computationally intensive jobs are launched in parallel, causing extreme system degradation.

The amount of storage that was allocated to the 1.0 project was 2TB. This was allocated based on the initial use case that was put forward to justify the RAM purchase, i.e. joint genotyping, a procedure that requires two orders of magnitude less storage space than genomics starting from raw data. The latter turned out to be the more common usage, in practice. This means that storage space was used up very quickly to the point that it became a bottleneck for further work. Subsequently, additional storage was added, but in the form of a 10TB network volume assigned to the lab and mounted separately inside the instance, i.e. falling outside of the OpenStack management of these resources (it is apparently not very straightforward to resize the quota of an existing project). This is slow, more or less defeats the point of OpenStack, and is an amount of space that is likely to fill up completely the coming year.

## Managing the system for user access

Different strategies exist for integrating a fully operational system into our work processes. Pursuant to the IaaS model favored by the ICT department, an approach that has been considered is to simply administer the 1TB RAM + components just like any other OpenStack resources: a single user claims the project, launches an instance, installs their operating system and tools as they see fit, and then releases the resources when they are done. Our experiences with OpenStack usage for research so far suggest that this might be wasteful. Overruns in projected timelines for the release of OpenStack instances and projects are the norm. Not because these resources are being used intensively all the time, but because research projects are unpredictable (i.e. experiments might need redoing, researchers might have to deal with long review cycles, etc.). Under this model, the 1TB RAM would be chronically underutilized.

An alternative is to provide access to the system under a multi-user model. Researchers get an account with which they can log in, but this account is limited in user rights. This is because they are now all working within the same running operating system, which unlike the OpenStack system as a whole can crash and take everybody else's processes with it. The system should, therefore, be protected from files ending up everywhere and from too many processes being launched at the same time. The former is done by limiting user rights, the latter is done by implementing a queueing system ([SLURM](https://en.wikipedia.org/wiki/Slurm_Workload_Manager)) for job processing. 

This multi-user model, more or less the standard in academic computing, was chosen. Under this model, resources are used more efficiently but sharing the resources raises its own challenges. The system now needs an administrator - or better, an admin team - to create accounts and install software. Users need to be careful to not exceed CPU capacity of the system (which is hard to guess given the _virtual_ CPUs, but somewhat configurable by changing SLURM settings). Users also need to be careful not to exceed storage capacity. The initial approach was to assume that the honor system will work and everybody stays within reasonable bounds of disk space usage. It turns out that this failed to work and that both imposed disk quota and perhaps a mechanism for rotating stale data away from the working storage should be enacted.

# Lessons learned, moving forward

The experiences with the high mem node so far show that the hybrid approach of running a multi-user, cluster-like HPC system under OpenStack is suboptimal. The allocation of virtual CPU makes it difficult to plan multiple, concurrent, intensive jobs. Storage can not easily be reallocated and has become a patchwork. The main advantage of OpenStack, that instances and users are insulated from one another and can do what they want, is not realized. Nevertheless, the hardware allocated (albeit in part virtually) should make for a very powerful system. It just needs a rethink.

For the next version of the high mem node, the following changes would need to be made:

- Instead of through OpenStack, the 1TB RAM, as well as sufficient CPU cores and storage are made available as 'bare metal'. 64 _actual_ dedicated CPU cores would allow on the order of four jobs with 16 cores each concurrently, which should meet current needs. 10 TB storage would be comfortable **provided this is treated as _working_ storage, backed by a larger research data management system (i.e. both policy and infrastructure).**
- The multi-user system is maintained, and existing user accounts are migrated. However, fixed storage quota are imposed and old user data are rotated away from the node and onto cheaper storage.
- Allowances for concurrent batch processing are incremented conservatively to better learn the limits of the system and avoid overruns.
- A team of power users / admins (from O&O) is formed to manage maintenance (software installs, user account creation) and address incidents. That team can be contacted as a team, and uses a ticketing system for tracking tasks and requests.
- This migration should be enacted late in the summer (e.g. August), when student projects are at a low.

# Slurm - submitting jobs

Since this page was actually [introduced](https://github.com/naturalis/bio-info-docs/wiki/Bioinformatics-at-Naturalis) as "getting accounts, access, submitting jobs" it should probably mention how to submit jobs using Slurm. In [this video](https://www.youtube.com/watch?v=dudl8b1eINo) Rutger explains among other things sbatch, squeue, sinfo and scancel. Once you have a registered account, [example.sh](https://github.com/naturalis/bio-info-docs/blob/master/docs/example.sh) will be present in your home folder. Jobs can be put in the queue like this:

`sbatch example.sh`