The usage of ffmap is as follows:

```bash
usage: gmx_ffconv ffmap [-h] -itp1 ITP1 -itp2 ITP2 -name NAME [--duplicate]
                        [--all_mappings] [--validate]
                        [--consistent_naming CONSISTENT_NAMING]

optional arguments:
  -h, --help            show this help message and exit
  -itp1 ITP1            First ITP file (path), corresponding to force field
                        used in .gro file
  -itp2 ITP2            Second ITP file (path)
  -name NAME            Name of the molecule, does not need to match itp files
  --duplicate           Skip graph matching, create a mapping where everything
                        is kept in same order. Only useful when part of the
                        coordinate file needs reordering.
  --all_mappings        Obtain all mappings, not recommended
  --validate            Carry out conversion in both directions
  --consistent_naming CONSISTENT_NAMING
                        CSV file containing atom name equivalencies in both
                        force fields
```


The usage of ffmap has been designed to be user-friendly, for example to find the mapping of DPPC between AMBER and CHARMM can be  obtained via the following command. 

It should be noted here that ffmap does not require the file ending to be .itp, a .top file that contains the connectivity for a single molecule is also supported. 
```bash
gmx_ffconv ffmap -itp1 DPPC_AMBER.itp -itp2 DPPC_CHARMM.itp -name DPPC
```

The --consistent_naming flag requires a CSV file with a header containing 2 columns, the first column must be the atom names of interest in the first force field and the 2nd column should contain the equivalent names in the new force field.