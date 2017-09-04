# Overview of Sonar Plug-in Frama-C architecture

# Packages
## fr.cnes.sonarqube.plugins.framac
Defined all plug-in elements. These elements extends Sonar and add to it:
* languages: Specific Plug-in language
* measures: Metrics and computed measures definitions
* report: Parse a Frama-C output report
* rules: Frama-C rules definition
* sensor: Sensor executed by sonar-scanner into Frama-C projects
* settings: Plug-in preferences

## fr.cnes.sonarqube.plugins.framac.languages
Define a new specific language used to:
* Aggregate Frama-C Metrics and Rules
* Allow Sonar administrator to edit the plug-in preferences
Define a default Quality Profile.

## fr.cnes.sonarqube.plugins.framac.measures
Define Metrics and computed measures.

## fr.cnes.sonarqube.plugins.framac.report
Frama-C output report parser and Frama-C sensor interfaces.

## fr.cnes.sonarqube.plugins.framac.rules
Define all Frama-C rules.

## fr.cnes.sonarqube.plugins.framac.sensor
Define how to read Frama-C output report and produce measures and issues.

## fr.cnes.sonarqube.plugins.framac.settings
Define plugin preferences.