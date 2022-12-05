## POM changes
* change plugin version snapshot number to 2.0
* provide API key (needs to go in settings.xml)
* add <databus.deployRepoURL>https://dev.databus.dbpedia.org/api/publish</databus.deployRepoURL>
* change publisher name to Databus account URI (need to discuss)
* rename `<downloadUrlPath>` to `<absoluteDCATDownloadUrlPath>` and add `<databus.downloadUrlPath>` to have the Dataset ID not in decentralized form (i.e. download URL - e.g. https://vmdbpedia.informatik.uni-leipzig.de/repo/dnkg/raw-exports/dnb/2022.10.13#Dataset ) correct form  with Databus version prefix.

```
-    <databus.downloadUrlPath>https://vdbpedia.informatik.uni-leipzig.de/repo/${databus.publisher.name}/${project.groupId}/${project.artifactId}/${project.version}/</databus.downloadUrlPath>
+    <databus.downloadUrlPath>https://dev.databus.dbpedia.org/${databus.publisher.name}/${project.groupId}/${project.artifactId}/${project.version}/</databus.downloadUrlPath>
+    <databus.absoluteDCATDownloadUrlPath>https://vdbpedia.informatik.uni-leipzig.de/${databus.publisher.name}/${project.groupId}/${project.artifactId}/${project.version}/</databus.absoluteDCATDownloadUrlPath>

```