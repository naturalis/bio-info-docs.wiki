We are in the process of making available a slightly tweaked version of the DADA2 pipeline on one of the bare metal machines. Note that this is experimental and that we are devising a mechanism for purging all stale data periodically. Don't just leave stuff on there. Steps:

1. Provide the bioinformaticians with your SSH public key. We will make an account for you that matches your naturalis email address, i.e. firstname.lastname
2. From behind EduVPN, log into the server with SSH and set a password for your account using `passwd`
3. Tunnel into the running RStudio server process following the instructions [here](https://github.com/naturalis/arise-metabarcoding-biodiversity/blob/main/doc/INFRA.md#accessing-rstudio-servers-port) under _Accessing RStudio server's port_
4. Once you are in RStudio server, you create a new project (under 'File') and configure it to get the code from https://github.com/naturalis/arise-metabarcoding-biodiversity
5. You put your data on the server using scp and place it in ~/data
6. Instructions for running the pipeline are here: https://www.youtube.com/watch?v=TJWjNpaHy2A 