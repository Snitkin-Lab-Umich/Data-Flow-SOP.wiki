# Welcome to the Data-Flow-SOP wiki

Data flow SOP generally follows the path from sequencing to data availability in turbo `Raw_sequencing_folder`folder 

The overall directory structure looks like this:

```
Data-Flow-SOP
├── create_directories.py
├── create_higher_level_dirs.py
├── illumina
│   ├── move_files_to_directories_illumina.py
│   └── rename_samples_illumina.sh
├── nanopore
│   ├── move_files_to_dirs_nanopore.py
│   └── rename_samples_nanopore.sh
├── pics
│   ├── globus-raw-fastq-nanopore.png
│   ├── globus_raw_fastq.png
│   ├── transfer-nanoQC-results.png
│   └── transfer-qcd-results.png
├── processing-hybrid-samples.md
├── processing-illumina-samples.md
├── processing-nanopore-samples.md
└── README.md

```

The following scripts perform this function:
- `create_directories.py`: python script to create directories in the project folder
- `create_higher_level_dirs.py`: python script to create higher level directories in
- `illumina/move_files_to_directories_illumina.py`:
- `illumina/rename_samples_illumina.sh`:
- `nanopore/move_files_to_dirs_nanopore.py`:
- `nanopore/rename_samples_nanopore.sh`: bash script that renames long read samples based on 
- `processing-hybrid-samples.md`: contains instructions 
- `processing-illumina-samples.md`: contains instructions 
- `processing-nanopore-samples.md`: contains instructions 
- `README.md`: the read

The following folders perform this function:
- `illumina/`:
- `nanopore/`:
- `pics/`:

