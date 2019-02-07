** The manual is currently being written **

Version 1.3 is the first stable version of the Maven Databus Plugin usable to publish your datasets in the same way as DBpedia. 

# Overview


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

## 3. Create a DBpedia Databus Account
https://github.com/dbpedia/accounts

# Security setup

# Directory setup


## Documentation build process



# Parameters
Example snippet from `pom.xml` from [Generic](https://github.com/dbpedia/databus-maven-plugin/blob/master/dbpedia/generic/pom.xml), showing the common-metadata properties, you will need to describe your data.
```
 <databus.tryVersionAsIssuedDate>true</databus.tryVersionAsIssuedDate>
        <databus.packageDirectory>
            /media/bigone/25TB/www/downloads.dbpedia.org/repo/lts/${project.groupId}/${project.artifactId}
        </databus.packageDirectory>
        <databus.downloadUrlPath>
            https://downloads.dbpedia.org/repo/lts/${project.groupId}/${project.artifactId}/${project.version}/
        </databus.downloadUrlPath>
        <databus.publisher>https://webid.dbpedia.org/webid.ttl#this</databus.publisher>
        <!-- moved to settings.xml
         databus.pkcs12File>${user.home}/.m2/certificate_generic.pfx</databus.pkcs12File-->
        <databus.maintainer>https://termilion.github.io/webid.ttl#this</databus.maintainer>
        <databus.license>http://purl.oclc.org/NET/rdflicense/cc-by3.0</databus.license>
        <databus.documentation><![CDATA[
left out, quite long
     ]]></databus.documentation>
    </properties>

```

