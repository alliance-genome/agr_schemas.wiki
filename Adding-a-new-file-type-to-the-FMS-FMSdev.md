### Add the following Headers to each command:
`` -H "accept: application/json" -H "Content-Type: application/json" -H "Authorization: Bearer ..."
​

### Create new Release
``curl -X POST "https://fms.alliancegenome.org/api/releaseversion" -d "{\"releaseVersion\":\"2.4.0\"}"
​
### Create new Schema Version
``curl -X POST "https://fms.alliancegenome.org/api/schemaversion" -d "{\"schema\":\"1.0.1.0\"}"
​
### Add schema to release
``curl -X GET "https://fms.alliancegenome.org/api/releaseversion/2.4.0/addschema/1.0.1.0" 
​
### Add DataType
``curl -X POST "https://fms.alliancegenome.org/api/datatype" -d {\"dataSubTypeRequired\":true,\"description\":\"Affected Genomic Model\",\"fileExtension\":\"json\",\"name\":\"AGM\",\"validationRequired\":true}"
​
### Add Data SubType
``curl -X POST "https://fms.alliancegenome.org/api/datasubtype" -d "{\"description\":\"Mouse Genome Database\",\"name\":\"MGI\"}"
​
### Add Data SubType to DataType
``curl -X POST "https://fms.alliancegenome.org/api/datatype/AGM/addsubtype" -d "{\"dataSubType\":\"MGI\"}"
​
### Add Schema File to dataType
``curl -X POST "https://fms.alliancegenome.org/api/datatype/AGM/addschemafile" -d "{\"filePath\":\"/path/to/my/file/in/schemas/repo.json\",\"schema\":\"1.0.1.0\"}"