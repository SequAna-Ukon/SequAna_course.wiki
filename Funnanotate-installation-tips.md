- First thing to do after installing Funannotate through conda is setting-up the databases.
````bash
funannotate setup -b metazoa -d funannotate_DB/
````
### Install GeneMark
- Download GeneMark-ES/ET/EP+ ver 4.71_lic and key from http://topaz.gatech.edu/GeneMark/license_download.cgi  
- extract folders and copy the key as "cp -r gm_key/ ~/.gm_key/"
- locate the perl "which perl", change all script perl tag from gmes folder "perl change_path_in_perl_scripts.pl 'perl PATH'"
- set the path for GeneMark using "export GENEMARK_PATH=~/gmes/"
- making sure that "gmes_petap.pl" in the PATH using "export PATH=$PATH:~/gmes/"
- Finally, check that everything is working using "funannotate check"

### SNAP 
-It's recommended to install SNAP locally not through conda using:
git clone https://github.com/KorfLab/SNAP.git && cd SNAP/ && make &&  cp forge /opt/conda/envs/myenv/bin/

- Use "funannotate test -t predict", to ensure that all predictors are working.
