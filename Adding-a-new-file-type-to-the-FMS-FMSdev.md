This doc helps explain the recipe used when adding a new dataType or dataSubType to the FMS.  Of note, the example commands use fmsdev.alliancegenome.org (the development server for the FMS). These commands must be duplicated on the production server before files can be uploaded and validated.  


1. Add the following Headers to each command (replacing ... with your authorization token):

 `-H "accept: application/json" -H "Content-Type: application/json" -H "Authorization: Bearer ..."`
​

2. Create new Release

`curl -X POST "https://fmsdev.alliancegenome.org/api/releaseversion" -d "{\"releaseVersion\":\"2.4.0\"}"`
​

3. Create new Schema Version

`curl -X POST "https://fmsdev.alliancegenome.org/api/schemaversion" -d "{\"schema\":\"1.0.1.0\"}"`
​

4. Add schema to release

`curl -X GET "https://fms.alliancegenome.org/api/releaseversion/3.1.1/setschema/1.0.1.2"`

​

5. Add DataType

`curl -X POST "https://fmsdev.alliancegenome.org/api/datatype" -H "accept: application/json" -H "content-type: application/json" --data '{"dataSubTypeRequired":"true", "description":"MODEL BAM files used to correct transcripts submitted by the MODs via GFF3", "fileExtension":"bam", "name":"MOD-GFF-BAM-MODEL", "validationRequired":"false"}'`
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