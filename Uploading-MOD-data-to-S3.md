## Getting desired schema version

### Clone repo

```bash
git clone https://github.com/alliance-genome/agr_schemas
cd agr_schemas
```

## Select version of schema you will be creating for your data

```bash
git fetch
git tags
git checkout <tag-version>
```

When you say "git status" it should say that you are on the tag you checked out. 

You will now be on the exact version of the schema that you will be conforming to with your MODs data

## JSON validation

See main README.md file for command to validate your data with regards to the schema. 

## Create tarball of data files

```bash
tar -czvf name-of-archive.tar.gz /path/to/directory-or-file
```

### Naming of tarball file

\<mod-name\>\_\<AGR-schema-version\>\_\<upload-version\>.tar.gz

"mod-name" is the name of the mod according to GO's naming convention (i.e. one of WB, FB, MGI, RGD, SGD and ZFIN). 

"ARG-version" is the version of AGR that the upload is for (e.g. 0.3)

"upload-version" is version number of the upload, starting from 1. If other uploads are required for the same AGR release (e.g. to correct a bug), the upload-version should be incremented. This will allow the development team to detect when a new upload has been deposited. 

Example:

WB_1.0.0.0_1.tar.gz

### Naming of files in tarball

\<mod-name\>\_\<AGR-schema-version\>\_\<data-type\>.\<suffix\>

"data-type" is one of the following:

basicgeneinformation - JSON file for Basic Gene Information
disease.daf - Disease Annotation Format file for human disease associations

"suffix" is user-defined. It will often simply be the file type (e.g. "json"), but can also be used to disambiguate between multiple files of the same data type from the same provider (e.g. by taxon id). 

Examples:

WB_1.0.0.0_1_basicGeneInformation.json

RGD_1.0.0.0_1_basicGeneInformation.9606.json

RGD_1.0.0.0_1_basicGeneInformation.10116.json

WB_1.0.0.0_1_disease.daf.txt

WB_1.0.0.0_1_gff3.gff3

RGD_1.0.0.0_1_gff3.9606.gff3

RGD_1.0.0.0_1_gff3.10116.gff3

## Upload to S3

### Install AWS CLI tool

[AWS docs](http://docs.aws.amazon.com/cli/latest/userguide/installing.html)

### S3 commands

[S3 doc](http://docs.aws.amazon.com/cli/latest/reference/s3/cp.html)

```bash
aws s3 cp archive-file.tar.gz s3://mod-datadumps/
```
You will need to have your AWS credentials sources so that the the AWS cli can authenticate your user [AWS Doc](http://docs.aws.amazon.com/sdk-for-java/v1/developer-guide/credentials.html)

*If you need a AWS user for your MOD to upload feel free to contact (Adam Wright or people from the AWS WG)

#### If getting CreatMultipartUpload error permission issue

Add the following line to ~/.aws/credentials file:

s3 = multipart_threshold = 64GB

## Other files

If you would like to pass other files to the AGR developers (e.g. non-production sample data for development), please use the "testing" sub-folder. There are no restrictions or conventions on the files in that folder, but you might want to drop the developers a line giving them details. 

#Downloading data

You can either use the AWS CLI or use curl

e.g. command
```bash
curl -O https://s3.amazonaws.com/mod-datadumps/WB_1.0.0.0_1.tar.gz
```