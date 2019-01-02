Version 1.3 is the first stable version of the Maven Databus Plugin usable to publish your datasets in the same way as DBpedia. 

# FAQ
1. Do I need to learn Maven? - No, we wrote a plugin that should automate most of the things, Maven is an automation build tool with very good CLI and Config Options. You will need to define properties in an XML file and run `mvn` with options on CLI
2. I encountered a problem / I am stuck - There is a troubleshooting guide at the end of the [README](https://github.com/dbpedia/databus-maven-plugin#troubleshooting), if you think it is a technical problem, please use the [issue tracker](https://github.com/dbpedia/databus-maven-plugin/issues). 
3. How do I join the development team? - The [README](https://github.com/dbpedia/databus-maven-plugin contains a slack channel and tons of technical information.

# Prerequisites
## 1. Install Maven higher than 3.3.9
* Note that any version higher than 3.0 should work, but we tested it with 3.3.9
* Ubuntu `sudo apt-get install maven`
* [Windows installation](https://www.google.com/search?q=maven+windows+install)

Check with `mvn --version`

## 2. Create a WebID and a PKCS12 (`.pfx`) file 
The WebID tutorial is here: https://github.com/dbpedia/webid#webid

## 3. (Recommended) Create a DBpedia Account
https://github.com/dbpedia/accounts



# Parameters
Example snippet from `pom.xml` from [Generic](https://github.com/dbpedia/databus-maven-plugin/blob/master/dbpedia/generic/pom.xml), showing the common-metadata properties, you will need to describe your data.
```
<properties>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
        <databus.dataInputDirectory>src/main/databus/${project.version}</databus.dataInputDirectory>
        <databus.packageDirectory>/media/bigone/25TB/www/downloads.dbpedia.org/repo/lts/${project.groupId}
        </databus.packageDirectory>
        <databus.downloadUrlPath>
            https://downloads.dbpedia.org/repo/lts/${project.groupId}/${project.artifactId}/${project.version}/
        </databus.downloadUrlPath>
        <databus.publisher>https://webid.dbpedia.org/webid.ttl#this</databus.publisher>
        <databus.pkcs12File>${user.home}/.m2/certificate_generic.pfx</databus.pkcs12File>
        <databus.license>http://purl.org/NET/rdflicense/cc-by3.0</databus.license>
        <databus.maintainer>https://termilion.github.io/webid.ttl#this</databus.maintainer>
</properties>
```

## dataInputDirectory
DEFAULT: `src/main/databus/${project.version}`
* input folder for data
* copy/move all your datafiles in the respective modules
* all files have to start with the $artifactId of the module, i.e. src/main/databus/input/$artifactId_en.nt.bz2

## pkcs12File
* File ending on `.pfx` or `.p12`
* Background information: https://github.com/dbpedia/webid#webid
The PKCS12 bundle providing the cryptographic identity information to the WebID of the agent operating the databus plugin. This bundle should combine the .X509 certificate and the private RSA key for the corresponding WebID.
We recommend putting the file in ~/.m2 next to the settings.xml (Maven user dir):
`<databus.pkcs12File>${user.home}/.m2/webid_bundle.p12</databus.pkcs12File>`

SECURITY NOTICE:
* Protect your private key file, do not loose it, do not send it over (unencrypted) network
* Limit access to this file to your own user: `chmod 700 $HOME/.m2/webid_bundle.p12`
* The data channel you are about to create requires it to republish new versions there.

## modifiedDate
For modification date, use the value provided in the build property databus.modifiedDate if defined, else use the last the last modified time according to the filesystem.
For issued date, use the value provided in the build property databus.issuedDate if defined, else use the invocation time of the mvn-build.