This doc helps explain the recipe used when adding a new dataType or dataSubType to the FMS.  **Of note, the example commands use fmsdev.alliancegenome.org (the development server for the FMS). These commands must be duplicated on the production server before files can be uploaded and validated.  **


1. Add the following Headers to each command (replacing ... with your authorization token):

 `-H "accept: application/json" -H "Content-Type: application/json" -H "Authorization: Bearer ..."`
​

2. Create new Release

`curl -X POST "https://fmsdev.alliancegenome.org/api/releaseversion" -d "{\"releaseVersion\":\"2.4.0\"}"`
​
3. Create new Schema Version

`curl -X POST "https://fmsdev.alliancegenome.org/api/schemaversion" -d "{\"schema\":\"1.0.1.0\"}"`

3b. Add a releaseDate to a release (required to have the production downloads site work correctly).

`curl -X PUT "https://fmsdev.alliancegenome.org/api/releaseversion" -d "{\"id\":145138,\"releaseVersion\":\"4.1.1\", \"defaultSchemaVersion\":{\"id\":66175,\"schema\":\"1.0.1.4\"}, \"releaseDate\":\"2021-11-20T04:00:00.000+0000\"}"`​

4. Add schema to release

`curl -X GET "https://fmsdev.alliancegenome.org/api/releaseversion/3.1.1/setschema/1.0.1.2"`


5. Add DataType

`curl -X POST "https://fmsdev.alliancegenome.org/api/datatype" --data '{"dataSubTypeRequired":"true", "description":"MODEL BAM files used to correct transcripts submitted by the MODs via GFF3", "fileExtension":"bam", "name":"MOD-GFF-BAM-MODEL", "validationRequired":"false"}'`
​

6. Add Data SubType

`curl -X POST "https://fmsdev.alliancegenome.org/api/datasubtype" -d "{\"description\":\"Mouse Genome Database\",\"name\":\"MGI\"}"`
​

7. Add Data SubType to DataType

`curl -X POST "https://fmsdev.alliancegenome.org/api/datatype/AGM/addsubtype" -d "{\"dataSubType\":\"MGI\"}"`
​

8. Add Schema File to dataType

`curl -X POST "https://fmsdev.alliancegenome.org/api/datatype/AGM/addschemafile" -d "{\"filePath\":\"/path/to/my/file/in/schemas/repo.json\",\"schema\":\"1.0.1.0\"}"`


To update a schemaFilePath:

`curl -X PUT "https://fmsdev.alliancegenome.org/api/schemafile/" -H "accept: application/json" -d "{\"filePath\":\"/ingest/htp/dataset/datasetMetaDataDefinition.json\", \"id\": 35477}" `

note: the id here is found by querying the dataType endpoint and finding the identifier associated with the dataType's schemaFile.  The 'PUT' means 'update' but the id is needed to update the other variables (in this example, the filePath). 

To invalidate a file:

- first get the file ID that needs to be invalidated.
https://fmsdev.alliancegenome.org/api/snapshot/release/4.0.0 (change the release variable at the end to match the release you are working on) 

-  look for the 'id' field on the file you want to invalidate.  If you don't see the file you want to invalidate in this list, check here `https://fmsdev.alliancegenome.org/api/datafile/by/FASTA/GRCm38?latest=true` for the file (the url is file type based, so change it accordingly for the file you are interesting in). 

`curl -X PUT "https://fms.alliancegenome.org/api/datafile/73609/validateToggle" -H "accept: application/json"`