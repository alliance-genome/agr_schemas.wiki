% git clone https://github.com/alliance-genome/agr_schemas agr_schemas

% git checkout -b release_tag_name (ie: git checkout -b 1.0.0.0) 

% cd agr_schemas

% python agr_validate.py -s gene/geneMetaData.json -d your_bgi_file.json

% python agr_validate.py -s allele/alleleMetaData.json -d your_allele_file.json

% python agr_validate.py -s disease/diseaseMetaDataDefinition.json -d your_disease_file.json


