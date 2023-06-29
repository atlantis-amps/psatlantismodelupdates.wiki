# Based on https://github.com/NOAA-EDAB/neus-atlantis/wiki/Cloud-setup
## Create a snapshot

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
        #sudo -n yum install rstudio-2023.03.0-386-x86_64.rpm -y;


## Create a resource
Click on the Resource tab
Click "+Add Resource"
Give your Resource a name and select "Azure Slurm V2"

Alternatively you can duplicate a resource already listed and then change the configurations (recommended)

### User bootstrap
`  # For gdal, geos and proj to work we prefix PKG_CONFIG_PATH and PATH 
    # https://support.posit.co/hc/en-us/articles/10784536440855?_gl=1*2zieqw*_ga*MTkyNDQzNDM0LjE2NTU0ODMyMTk.*_ga_2C0WZ1JHG0*MTY4NTU1OTEwMi4zLjEuMTY4NTU1OTExNS4wLjAuMA..*_ga_8PLL5FXR9M*MTY4NTU1OTEwMi4zLjEuMTY4NTU1OTExNS4wLjAuMA..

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