#  Based on https://github.com/NOAA-EDAB/neus-atlantis/wiki/Cloud-setup
## Create a snapshot

* A snapshot results in a running container that is used to spin up your resource. By including code in the snapshot it saves you having to install software on the resource when it is up an running.

* Click on yourName->account->cloud snapshots

* Create a new snapshot

* Select Microsoft Azure

* Name = give the snapshot a name

Add the following code in Build script field

        #install libraries
        sudo yum -y install git;
        sudo yum -y install netcdf-devel;
        sudo dnf -y install nco;`

        # repo is cloned on contrib
        # can not do this in snapshot since /contrib isn't available at this time in boot
        # sudo git clone -b dev_branch --single-branch https://github.com/NOAA-EDAB/neus-atlantis.git /usr/local/neus-atlantis;

        sudo yum-config-manager --add-repo https://developer.download.nvidia.com/compute/cuda/repos/rhel7/x86_64/cuda-rhel7.repo;
        sudo -n yum install tigervnc-server -y;
        sudo -n yum install python3 -y;
        sudo -n yum groupinstall "Server with GUI" -y;
        sudo -n yum install epel-release -y;

        # install custom R and symlink where RPM package would go
        export R_VERSION=4.2.2;
        # download and install R packages
        curl -O https://cdn.rstudio.com/r/centos-7/pkgs/R-${R_VERSION}-1-1.x86_64.rpm;
        yum -y install R-${R_VERSION}-1-1.x86_64.rpm;
        ln -s /opt/R/${R_VERSION}/bin/R /usr/local/bin/R;
        ln -s /opt/R/${R_VERSION}/bin/Rscript   /usr/local/bin/Rscript;

        # required for some other R packages
        sudo yum -y install fontconfig-devel
        # install package manager for gdal, geos, proj4
        sudo yum -y install https://download.postgresql.org/pub/repos/yum/reporpms/EL-7-x86_64/pgdg-redhat-repo-latest.noarch.rpm
        sudo yum -y install proj-devel
        sudo yum -y install gdal34-devel geos311-devel proj81-developer
        sudo yum -y install harfbuzz-devel
        sudo yum -y install fribidi-devel
        sudo yum -y install libjpeg-devel

        # install packages ahead of time
        # used in atlantistools
        sudo /usr/local/bin/Rscript -e "install.packages('remotes', repos='http://cran.rstudio.com/')";
        sudo /usr/local/bin/Rscript -e "remotes::install_github('NOAA-EDAB/atlantisprocessing')";
        sudo /usr/local/bin/Rscript -e "remotes::install_github('NOAA-EDAB/atlantisdiagnostics')";

        # old Rstudio version
        wget https://download1.rstudio.org/desktop/centos7/x86_64/rstudio-2022.07.2-576-x86_64.rpm;
        sudo -n yum install rstudio-2022.07.2-576-x86_64.rpm -y;
        # new rstudio has issues with centos7
        #wget https://download1.rstudio.org/electron/centos7/x86_64/rstudio-2023.03.0-386-x86_64.rpm;
        #sudo -n yum install rstudio-2023.03.0-386-x86_64.rpm -y;
        
        #Add azcopy
        wget -O azcopy_linux_amd64_10.18.1.tar https://aka.ms/downloadazcopy-v10-linux
        tar -xzf azcopy_linux_amd64_10.18.1.tar
        sudo cp ./azcopy_linux_amd64_*/azcopy /usr/bin/

       

## Create a resource
Click on the Resource tab
Click "+Add Resource"
Give your Resource a name and select "Azure Slurm V2"

Alternatively you can duplicate a resource already listed and then change the configurations (recommended)

### User bootstrap

This will copy a startup Rprofile script (this allows R to use underlying spatial linux libraries, proj, geos, gdal from RStduio) from \contrib (permanent storage location) to your user profile. You can also copy any other content you like.
You will need to create the .Rprofile file and save it into your \contrib folder

      `# For gdal, geos and proj to work we prefix PKG_CONFIG_PATH and PATH 
       # https://support.posit.co/hc/en-us/articles/10784536440855? _gl=1*2zieqw*_ga*MTkyNDQzNDM0LjE2NTU0ODMyMTk.*_ga_2C0WZ1JHG0*MTY4NTU1OTEwMi4zLjEuMTY4NTU1OTExNS4wLjAuMA..*_ga_8PLL5FXR9M*MTY4NTU1OTEwMi4zLjEuMTY4NTU1OTExNS4wLjAuMA..
       temp_pkg_path<-Sys.getenv("PKG_CONFIG_PATH")
       new_pkg_path<-"/usr/gdal34/lib/pkgconfig:/usr/geos311/lib64/pkgconfig:/usr/proj81/lib/pkgconfig"

       if (is.na(temp_pkg_path) || temp_pkg_path != '') {
       Sys.setenv(PKG_CONFIG_PATH=paste0(new_pkg_path,":",temp_pkg_path))
       } else {
       Sys.setenv(PKG_CONFIG_PATH=new_pkg_path)
       }
       temp_path<-Sys.getenv("PATH")
       new_path<-"/usr/gdal34/bin:/usr/geos311/bin:/usr/proj81/bin"

       if (is.na(temp_path) || temp_path != '') {
       Sys.setenv(PATH=paste0(new_path,":",temp_path))
       } else {
       Sys.setenv(PATH=new_path)
       }`


## Build a container using Singularity

Run in the directory where Atlantis files are stored, make sure to erase any old files
`sudo chmod -R 775 *`

Atlantis cannot be run on Linux Centos7 and requires a container

Singularity is the preferred container creation option on Linux Centos7. This is also supported on NOAAs HPC and cloud-mounted volumes. Singularity has a recipe file from which an image is built. A singularity image has an *.sif extension and can be stored and shared like any other file.

Below are the contents of the Singularity recipe file. This will need to be built. Note:the path to the source code under the %files section. You will need to have the source code (version 6681) residing in this location if you want to build the image yourself.
Includes Rstudio-server from https://github.com/nickjer/singularity-rstudio/blob/master/Singularity
Save the contents in a file called Singularity.
Note the svn is a hidden folder

       Bootstrap: docker
       From: ubuntu:18.04

       %help
       Atlantis v6681 model

       %labels
       Author hmorzarialuna@gmail.com, modified from Andrew Beet

       %apprun rserver
       exec rserver "${@}"

       %runscript
       exec rserver "${@}"

       %environment
       TZ=UTC
       DEBIAN_FRONTEND=noninteractive
       export PATH=/usr/lib/rstudio-server/bin:${PATH}
   
       %files
       /contrib/atlantisCode/trunk-6681/trunk-6681/trunk/atlantis /app/atlantis
       /contrib/atlantisCode/trunk-6681/trunk-6681/trunk/.svn /app/.svn

       %setup
       install -Dv \
       rstudio_auth.sh \
       ${SINGULARITY_ROOTFS}/usr/lib/rstudio-server/bin/rstudio_auth
       install -Dv \
       ldap_auth.py \
       ${SINGULARITY_ROOTFS}/usr/lib/rstudio-server/bin/ldap_auth
       
       %post
       ln -snf /usr/share/zoneinfo/$TZ /etc/localtime && echo $TZ > /etc/timezone
       apt-get update && apt-get install -yq build-essential autoconf libnetcdf-dev libxml2-dev libproj-dev subversion valgrind dos2unix nano r-base
       cd /app/atlantis
       aclocal && autoheader && autoconf && automake -a && ./configure --enable-rassesslink && make && make install
       mkdir /app/model
  
       # Software versions
       export RSTUDIO_VERSION=1.2.5033

       # Install RStudio Server
       apt-get update
       apt-get install -y --no-install-recommends \
         ca-certificates \
         wget \
         gdebi-core
      wget \
        --no-verbose \
        -O rstudio-server.deb \
        "https://download2.rstudio.org/server/trusty/amd64/rstudio-server-${RSTUDIO_VERSION}-amd64.deb"
      gdebi -n rstudio-server.deb
      rm -f rstudio-server.deb

       %runscript
       cd /app/model 
       ./amps_cal.sh
  
       %startscript
       cd /app/model
       ./amps_cal.sh`

To build the container from the Singularity file run

`sudo singularity build atlantis6681n.sif Singularity`

## To run a SLURM job

1. Single job: Save this line of code as file job.sh

       `#!/bin/bash
    
       sudo singularity exec --bind /contrib/atlantis_amps/amps-param6681:/app/model,/contrib/atlantis_outputs:/app/model/output 
       /contrib/atlantisCode/atlantis6681n.sif` 
      
3.  Run in the directory where job.sh is saved

`sbatch -N 1 job.sh`

Singularity can also be run directly without Slurm

     `sudo singularity exec --bind /contrib/atlantis_amps/amps-param6681:/app/model,/contrib/atlantis_outputs:/app/model/output /contrib/atlantisCode/atlantis6681.sif /app/model/amps_cal.sh`

to check job is running
     `squeue
      sinfo`

the output will look like this

      `JOBID PARTITION     NAME     USER ST       TIME  NODES NODELIST(REASON) 
                 2   compute   job.sh Hemnalin CF       6:34      1 hemnalinimorzarialuna-czatlantisnwfsc-00014-1-0001`

     ` PARTITION AVAIL  TIMELIMIT  NODES  STATE NODELIST 
     compute*     up   infinite      1   mix# hemnalinimorzarialuna-czatlantisnwfsc-00014-1-0001 
     compute*     up   infinite     99  idle~ hemnalinimorzarialuna-czatlantisnwfsc-00014-1-[0002-0100]`

After job is done a slurm.out run would be created which is equivalent to what you would see in the console when doing a run