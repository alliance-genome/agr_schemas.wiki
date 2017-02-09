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

## JSON Data

Put all of your JSON data files into a folder. That contains only the desired files. 

## Data validation

See main README.md file for command to validate your data with regards to the schema. 

## Create tarball of data files

```bash
tar -czvf name-of-archive.tar.gz /path/to/directory-or-file
```

### Naming of tarball file

\<mod\>_\<schema-version\>_\<mod-version\>.tar.gz

"mod" is the name of the mod according to GO's naming convention. (e.g. WormBase = “WB”, FlyBase = “FB” etc..)
"schema-version" is the version of the schema as is in the github agr_schema repo.
"mod-version" would increment from one. this is in case there are errors in their upload. Will let us know that it is a new upload. (e.g. 1,2,3 etc..)

e.g. wormbase_0.3.0_1.tar.gz

*This file will contain all the json file for each part of the schema

### Naming of files in tarball

<mod>_<release-version>_<schema-file-name-with-extension>

*Release version is the version of the project that the file is meant for (eg. 3.0)

e.g. WB_0.3_1_basicGeneInformation.json

## Upload to S3

### Install AWS CLI tool

[AWS docs](http://docs.aws.amazon.com/cli/latest/userguide/installing.html)

### S3 commands

[S3 doc](http://docs.aws.amazon.com/cli/latest/reference/s3/cp.html)

```bash
aws s3 cp archive-file.tar.gz s3://mod-datadumps/
```
You will need to have your AWS credentials sources so that the the AWS cli can authenticat your user [AWS Doc](http://docs.aws.amazon.com/sdk-for-java/v1/developer-guide/credentials.html)

*If you need a AWS user for your MOD to upload feel free to contact (Adam Wright or people from the AWS WG)

## Other files

If you would like to pass files to the AGR group, outside of the specified tarball, feel free to use the "testing" sub folder.
