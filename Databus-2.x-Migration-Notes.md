# POM configuration changes 1.x-> 2.0.x

### In group or artifact POM 
* change plugin version snapshot number to 2.0

### in settings.xml or in group or artifact POM 

* provide API key
* add `<databus.deployRepoURL>https://dev.databus.dbpedia.org/api/publish</databus.deployRepoURL>`
* change publisher name to Databus account URI (need to discuss)

this can be done on global user level by configuring `settings.xml`
```
<activeProfiles>
        <activeProfile>dev-deploy</activeProfile>
    </activeProfiles>


    <profiles>
        <profile>
            <id>dev-deploy</id>
            <properties>
                <databus.apiKey>
                    [your api key]
                </databus.apiKey>
                <databus.deployRepoURL>
                    https://dev.databus.dbpedia.org/api/publish
                </databus.deployRepoURL>
                <databus.publisher>https://dev.databus.dbpedia.org/[<<<<<<<<<<youruser>>>>>>>>>>]#this</databus.publisher>
            </properties>
        </profile>
    </profiles>
```

* rename `<downloadUrlPath>` to `<absoluteDCATDownloadUrlPath>` and add `<databus.downloadUrlPath>` to have the Dataset ID not in decentralized form (i.e. download URL - e.g. https://vmdbpedia.informatik.uni-leipzig.de/repo/dnkg/raw-exports/dnb/2022.10.13#Dataset ) correct form  with Databus version prefix.

```
-    <databus.downloadUrlPath>https://vdbpedia.informatik.uni-leipzig.de/repo/${databus.publisher.name}/${project.groupId}/${project.artifactId}/${project.version}/</databus.downloadUrlPath>
+    <databus.downloadUrlPath>https://dev.databus.dbpedia.org/${databus.publisher.name}/${project.groupId}/${project.artifactId}/${project.version}/</databus.downloadUrlPath>
+    <databus.absoluteDCATDownloadUrlPath>https://vdbpedia.informatik.uni-leipzig.de/${databus.publisher.name}/${project.groupId}/${project.artifactId}/${project.version}/</databus.absoluteDCATDownloadUrlPath>

```