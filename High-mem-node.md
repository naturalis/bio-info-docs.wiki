# Background

## Requirements for doing computational research with 1TB RAM

**Hardware and software must come together to get the most out of high mem investment**

The Research and Education sector has invested in extra working memory ([RAM](https://nl.wikipedia.org/wiki/Random-access_memory)) by acquiring a unit of 1TB. This is a precious resource that can be leveraged to do computational research, provided all other components required for a working system are also sufficiently provisioned and configured. In terms of hardware, these components are the following:

- **[CPU](https://nl.wikipedia.org/wiki/Processor_(computer))** - this is the hamster wheel that does the actual computing, so this also needs to be both fast but also somehow parallelized (i.e. multiple hamster wheels, spinning side by side, very quickly).
- **Storage** - our research generates more and more raw input data, and analysis workflows also generate intermediate data that requires yet more storage. Within this context, it is useful to make a distinction between _archival_ storage on the one hand, e.g. for immutable, raw input data, and _working_ storage for data that is actively being processed on the other. The former can be cheaper and slower (but bigger), the latter should be faster but consequently will be smaller and more expensive.

In terms of software, computational research more or less requires a [Linux](https://nl.wikipedia.org/wiki/Linux)-like operating system. Most analysis software is either targeted directly at such operating systems or is compatible with it. The operating itself is scriptable, which allows for the development of more complex workflows. It is free, both in terms of user rights and cost. And it has advanced features for facilitating multiple users on the same system and for queueing and batch processing the jobs of these users.

## Putting the components together

**Hardware and software have been integrated in OpenStack, which incurs overhead**

Hardware and software can be put together in a number of different ways. The approach so far has been to provision the 1TB RAM unit out of the pool of existing hardware (CPU and storage) from the server racks of Naturalis co-located at an off-site data center. All this hardware is administered using [OpenStack](https://en.wikipedia.org/wiki/OpenStack). The ICT department of Naturalis uses this to facilitate many kinds of computing. The OpenStack system allows virtual computers (_instances_) to be assembled using a web interface. A user of the system is assigned a _project_ within which they can select the number of _virtual_ CPUs, the amount of RAM, the amount of storage, and the operating system for an instance. Once that instance is up and running, the user logs in and can do whatever they like (including corrupting their system, by which the OpenStack as a whole is unaffected). 

ICT uses this system to run different institutional web servers, databases, and applications but also offers access to researchers to create their own instances for research. This [IaaS](https://nl.wikipedia.org/wiki/Infrastructure_as_a_service) model is convenient for ICT because they don't have to concern themselves with the maintenance of the instances that researchers create (you break it, you bought it, so to speak) and it's convenient for researchers because they have full admin rights on their instances (something that has been requested repeatedly).

Integrated into this system, the 1TB RAM unit thus is part of a project where the other hardware components (CPU, Storage) are provided by OpenStack in order to put together high mem instances however the researchers see fit. In terms of performance, this has some important consequences. The 64 CPUs that OpenStack allocates to the project are _virtual_: there is not a specific rack that has this number of real CPUs dedicated to the 1TB RAM unit, rather, these resources are scavenged in chunks out of the rest of the OpenStack pool. This incurs some performance overhead. The amount of storage that was allocated to this project was 2TB (to put this in context, that is four times the storage of a laptop that is standard at time of writing). This was allocated based on the initial use case that was put forward to justify the RAM purchase, which is joint genotyping, a procedure that requires two orders of magnitude less storage space than genomics starting from raw data. The latter turned out to be the more common usage, in practice. 

## Managing the system for user access

**The system is accessed by multiple users, which is efficient but also challenging**

Different strategies exist for integrating a fully operational system into our work processes. Pursuant to the IaaS model, an approach that has been considered is to simply administer the 1TB RAM + components just like any other OpenStack resources: a single user claims some, installs their operating system and tools as they see fit, and then releases the resources when they are done. Our experiences with OpenStack usage for research so far suggest that this might be wasteful. Overruns in projected timelines for the release of OpenStack instances and projects are the norm. Not because these resources are being used intensively all the time, but because research projects are unpredictable (i.e. experiments might need redoing, researchers might have to deal with long review cycles, etc.). Under this model, the 1TB RAM would be underutilized.

An alternative is to provide access to the system under a multi-user model. Researchers get an account with which they can log in, but this account is limited in user rights. This is because they are now all working within the same running operating system, which unlike the OpenStack system as a whole can crash and take everybody else's processes with it. The system should, therefore, be protected from files ending up everywhere and from too many processes being launched at the same time. The former is done by limiting user rights, the latter is done by implementing a queueing system ([SLURM](https://en.wikipedia.org/wiki/Slurm_Workload_Manager)) for job processing. The multi-user model, which is the standard in academic computing, was chosen. Under this model, resources are used more efficiently but sharing the resources raises its own challenges.

The OpenStack environment includes a node that has 1TB of RAM and 48 cores. This is a very convenient resource, but it has some strings attached. The following rules and procedures apply:

- Accounts are generated by Rutger Vos. They are only for Naturalis researchers, and they are of the form 
  `firstname.lastname`, just like the email accounts. The accounts full under the user group `researcher`,
  members of which do not have sudo rights. This is in the interest of keeping the system clean and stable.
- Login is done using your SSH private key, e.g. `ssh -i ~/.ssh/id_rsa firstname.lastname@145.136.243.112`,
  which means that you need to provide the admin with your public key (e.g. `~/.ssh/id_rsa.pub`). Do **NOT**
  email your private key to anyone ever as you will have to generate a new keypair to comply with security
  protocols.
- On the server, jobs are submitted using `sbatch`. Jobs that are launched outside of this system may be 
  killed at any time.
- Do not expect to use this server for genomics at this time: drive space is simply too limited. The quotum
  you can expect to use is ±30GB. 