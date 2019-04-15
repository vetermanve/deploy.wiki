# Overview (Problem)

Now we have a problem that only several passible release triggers available 
1. Configure ssh deploy
2. Add ci trigger for the custom branch name and use it as pack name

But sometimes it's required to support `semantic versioning` 

# Design
## Before Start

1. Now all the ways of release process we should add as Release Types.
2. Each release type has some properties to be configured
3. Now we should support some of actions to be done AFTER release, this actions - just commands, list of actions should be presented as array anywhere in code

## Release Types

1. Release through tags with version 
* Mask of name, that should support placeholders like %pack_name%, %project_name%, %project_minor_versio%, %project_major_version% and etc.
* Some of action (or actions) should be executed after successful release. (e.g. Increment minor version, increment major version, call internal event)

2. Release through release branch with version 
* the same as requirement ad for tag

3. Release through ssh
* just pack existing process to new abstraction







