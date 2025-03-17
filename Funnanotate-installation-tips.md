© 2024 Abdoallah Sharaf

- After installing Funannotate through Conda, the first thing to do is set up the databases.
````bash
funannotate setup -b metazoa -d funannotate_DB/
````
- then export the path
````bash
export FUNANNOTATE_DB=/home/sharafa/ONT/Results/Annotation/funannotate_DB
````
### Install eggnog-mapper from Conda 

````bash
mamba install bioconda::eggnog-mapper
````

### Install GeneMark
- Download GeneMark-ES/ET/EP+ ver 4.71_lic and key from ```http://topaz.gatech.edu/GeneMark/license_download.cgi```  
- extract folders ```tar -xf``` and copy the key as ```cp -r gm_key/ ~/.gm_key/"```
- locate the perl ```which perl```, change all script perl tag from gmes folder ```perl change_path_in_perl_scripts.pl 'perl PATH'```
- set the path for GeneMark using ```export GENEMARK_PATH=gmes/```
- making sure that ```gmes_petap.pl``` in the PATH using ```export PATH=$PATH:gmes/```
- Finally, check that everything is working using ```funannotate check```

### SignalP 6.0 signal peptide prediction tool
follow the installation instructions [HERE](https://github.com/fteufel/signalp-6.0/blob/main/installation_instructions.md)

### SNAP 
-It's recommended to install SNAP locally not through conda using:
````bash
git clone https://github.com/KorfLab/SNAP.git && cd SNAP/ && make &&  cp forge /opt/conda/envs/myenv/bin/
````
- Use "funannotate test -t predict" to ensure all predictors work.
