Based on https://github.com/NOAA-EDAB/neus-atlantis/wiki/Cloud-setup

* A snapshot results in a running container that is used to spin up your resource. By including code in the snapshot it saves you having to install software on the resource when it is up an running.

* Click on yourName->account->cloud snapshots

* Create a new snapshot

* Select Microsoft Azure

* Name = give the snapshot a name

Add following code in Build script field

`       sudo yum -y install git;
        sudo yum -y install netcdf-devel;
        sudo dnf -y install nco;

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
        #sudo -n yum install rstudio-2023.03.0-386-x86_64.rpm -y;`

When creating or modifying a resource in the User bootstrap text field (found in the resource properties), add this code to specify the location to add Linux command line operations that will get executed after the cluster is booted up.

#echo "Install R packages .... Moved to snapshot";
        # Rprofile contains Rstudio start up  instructions to add path to spatial libraries
        cp /contrib/.Rprofile /home/Andrew.Beet/.Rprofile