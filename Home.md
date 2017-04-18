# Opzetten van een SOAP-service
Deze tutorial maakt inzichtelijk hoe je een REST webservice kan opzetten. Elke stap in onderstaande tutorial kan met een `git checkout step-?` bekeken worden.

## Technologiën:
* Maven 3
* JAXRS
* JAXB
* Jackson

## Vooraf installeren:
* Maven 3 command line
* JDK Java 8
* GIT

## Stap-1 Opzetten Maven web project vanaf scratch.
Ga naar je workspace open daar een cmd venster. Ga een Maven project maken op basis van een zg. archetype. Het commando `mvn archetype:generate` maakt een nieuw Maven project aan in je workspace. Vul ook de relevante parameters in `groupId`, `artifactId` en `archetypeArtifactId`.

    mvn archetype:generate -DgroupId=nl.hu.iac.soap -DartifactId=soap_berend -DarchetypeArtifactId=maven-archetype-webapp -DinteractiveMode=false

Importeer binnen je favoriete IDE (IntelliJ, Eclipse) het project als een Maven project.

***
clone:

    git clone --branch step-1 https://github.com/tcif-v2iac1-15/soap-service.git

checkout in directory:

    git checkout step-1

## Stap-2 Dependencies
## Stap 2

## Stap 3

## Stap 6 Schrijf Postman tests
[Postman](https://www.getpostman.com/docs/writing_tests)

Interessante links:
* http://www.vinaysahni.com/best-practices-for-a-pragmatic-restful-api#restful
