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
## adding the pfx file to maven settings:
```
<server>
      <id>databus.defaultkey</id>
      <privateKey>${user.home}/.m2/certificate_generic.pfx</privateKey>
      <passphrase>this is my password</passphrase>
</server>
```
## using the parameter
```
<databus.pkcs12File>${user.home}/.m2/certificate_generic.pfx</databus.pkcs12File>
```
Note: either you remove the password from the file or the plugin will ask you to enter it




# Directory setup

## Files & folders
Per default 
```
${groupId}/ 
+-- pom.xml (parent pom with commoon metadata and ${version}, all artifactids are listed as `<modules>` )
+-- ${artifactid1}/ (module with artifactid as datasetname)
|   +-- pom.xml (dataset metadata)
|   +-- src/main/databus/${version}/
|   |   *-- ${artifactid1}_cvar1.nt (distribution, content variance 1, formatvariance nt, compressionvariant none)
|   |   *-- ${artifactid1}_cvar1.csv (distribution, content variance 1, formatvariance csv, compressionvariant none)
|   |   *-- ${artifactid1}_cvar1.csv.bz2 (distribution, content variance 1, formatvariance csv, compressionvariant bzip)
|   |   *-- ${artifactid1}_cvar2.ttl (distribution, content variance 2, formatvariance ttl, compressionvariant none)
|   |   *-- ${artifactid1}_cvar2.csv (distribution, content variance 2, formatvariance csv, compressionvariant none)
|   |   *-- ${artifactid1}.csv (distribution, no content variant, formatvariance csv, compressionvariant none)
```

## Naming Scheme for File to be Published

To ensure that metadata for files to be published can be determined correctly, the names of
these files have to fulfil a specific schema. This schema can be described by the following 
[EBNF](https://www.w3.org/TR/REC-xml/#sec-notation):

```
inputFileName ::= fileNamePrefix contentVariant* formatExtension+? compressionExtension*

fileNamePrefix ::= [^_]+? /* a non-empty string consisting of any chars except '_' */

contentVariant ::= '_' [A-Za-z0-9]+

formatExtension ::= '.' [A-Za-z] [A-Za-z0-9]*

compressionExtension ::=  '.' ( 'bz2' | 'gz' | 'tar' | 'xz' | 'zip' )
```

**Hint:** `+?` in the grammar above denotes a reluctant one-or-more quantifier such that, for example, 
  the production rule for the `artifactName` will not 'parse into' the `formatExtensions` when `contentVariants`
  are absent.

Here are some examples of valid filenames from the `animals` example:

```
mammals.nt - `nt` as format variant
mammals_carnivore_cat.nt.patch - `carnivore` and `cat` as content variants, `nt` and `patch` as content variants
mammals_monkey.nt.bz2 - `monkey` as content variant; `nt` as format variant; `bz2` as compression variant
mammals-2018.08.17_cat.nt - `cat` as content variant; `nt` as format variant; `fileNamePrefix` contains a date
```

In contrast follows a short list of invalid (counter-)examples:

```mammals.zip.nt, mammals_monkey.nt.001.bz2, mammals_2018.08.17_cat.nt```

As mentioned above, filenames are not only required to conform to the  aforementioned schema, but the `fileNamePrefix`
also has to start with the name of the artifact. (Files with names starting differently will be ignored.)


## Documentation build process
`${artifactId}.md` first line will be used as rdfs:label, second line as `rdfs:comment`, rest as `dct:description`

`<databus.documentation>` will be appended at the end of the `${artifactId}.md` file and then

# Parameters

## Version
It is highly recommended that you use the pattern `YYYY.MM.DD` as version
If you deviate from this, please make sure that version numbers are aplhabetically sortable, i.e. 
`1.10` is smaller than `1.2`, so you need to use `01.10` and `01.02` 


Setting the version programatically (will change version in all pom.xmls):
`mvn versions:set -DnewVersion=2018.08.15`


## 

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
documentation footer to be added at the end of dataset descriptions, left out here, quite long
     ]]></databus.documentation>
    </properties>

```

# Usage 

## How to make a release 

Once the project is configured properly releases are easy to generate and update by typing: 

```
mvn deploy 
```

Deploy is the last phase in the maven lifecycle and is the same as running:
```
mvn validate test prepare-package package deploy 
```

## Running individuals goals

```
# deleting any previously generated metadata
mvn clean 

# validate setup of private key/webid
mvn databus:validate

# validate syntax of rdf data, generated parselogs in target/databus/parselogs
# Note: this is a resource intensive step. It can be skipped (-DskipTests=true)
mvn databus:test-data

# generate metadata in target/databus/dataid
mvn databus:metadata

# export the release to a local directory as given in <databus.packageDirectory>
# copies data from src, metadata and parselogs from data
mvn databus:package-export

# submit/upload the generated metadata to the databus metadata repository
mvn databus:deploy
```
## Change version of the whole bundle
`mvn versions:set -DnewVersion=2018.08.15`





## Run the example
There are working examples in the example folder, which you can copy and adapt

```
# clone the repository
git clone https://github.com/dbpedia/databus-maven-plugin.git
cd databus-maven-plugin
cd example/animals

# validate, test, generate metadata and package
mvn package
# or
mvn databus:validate databus:test-data databus:metadata databus:package-export

```




