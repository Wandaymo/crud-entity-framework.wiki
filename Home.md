# Getting started
## Installation

$ npm install -g jscpd

### Check Version
jscpd --version 

## What is JSCPD?
* Javascript copy paste detector (JSCPD): https://www.npmjs.com/package/jscpd * 
* Open sourced, under MIT license
* Works on Unix (Linux & Mac) & Windows
* Supports duplicate identification across 150+ programming languages
* Super-easy to install & run (installs in < 15mins)
* Can customize token-count, line-count, ignore-cases, strictness etc.
* Can customize the file format on which the tool can be run!
* Reports can be generated as HTML, xml, json, verbose-on-console
* Can run on developer desktop!

## Why another tool?
 Existing ones have limitations:
*  No. of tokens in TICS and other standard tools are fixed to 100!
*  Many tools (SonarQube, TICS etc.) may not detect certain types of duplicates
     Test-cases
     Configuration files!
*  Configuring token counts may be difficult
*  Configuring line duplication instead of tokens may be difficult

## Limitations of JSCPD?
* Independent command line tool
* Plugins for IDE not widely available (there are some thoughts!)
* Integration into pipeline has to be built

stage('Copy-detector') {

  steps{

      sh 'jscpd --min-tokens 100 --reporters "html" --output /home/jenkins/workspace/HIT_Nighly_Builds/jscpd-scan/backend-jscpd/backend-dev" --mode "strict" --format "javascript,java" --ignoreCase true "/home/jenkins/workspace/HIT_Nighly_Builds/jscpd-scan/backend-jscpd/backend-dev"'

    dir('backend-dev') {
                   archiveArtifacts allowEmptyArchive: true, artifacts: 'jscpd-report.html'
                   }
                }
            }
## Running JSCPD – sample command 1
* On a console or terminal, run the following command
* Note: On windows, you may have to escape the “\” while specifying a path!

jscpd --min-lines 3 --reporters "html,verbose" --output "C:\\\\Users\\\\320073125\\\\Desktop\\\\" --mode "strict" --ignoreCase true "C:\\\\Users\\\\320073125\\\\Code\\\\SampleCodeBase"

jscpd – invokes the tool
* --min-lines 3 – specifies that the no. of lines to detect instead of no. of token duplication. In these 3 lines, there may be more than 100 tokens, or less than 10 tokens. Line-to-line duplication is detected.
* --reporters “html,verbose” – identifies that the report should be generated as a HTML file, and the output of the run should be printed on the console/terminal used to run.
* --output “<path>” – specifies the path where the HTML report has to be generated! Eg: --output "C:\\\Users\\\320073125\\\Desktop\\\"
* --mode “strict” – specifies to use all types of symbols as token, skip only blocks marked as ignored. Other options available are “mild” and “weak”
* --ignoreCase true – specifies that the duplicates will be identified by ignoring lower/upper case uniqueness.
“C:\\\Users\\\320073125\\\Code\\\SampleCodeBase” – this is the actual, fully-qualified path where the source-code (including configurations & test-code) is present, on which the jscpd tool will be invoked.

## Running JSCPD – sample command 2
* On a console or terminal, run the following command
* Note: On windows, you may have to escape the “\” while specifying a path!
jscpd --min-tokens 50 --reporters "html,verbose" --output "C:\\\Users\\\320073125\\\Desktop\\\" --mode "strict" --format "java" --ignoreCase true "C:\\\Users\\\320073125\\\Code\\\SampleCodeBase"

jscpd – invokes the tool

* --min-tokens 50 – specifies that the no. of tokens to detect duplicate is 50 (instead of the default configured in many tools, which is 100)
* --reporters “html,verbose” – identifies that the report should be generated as a HTML file, and the output of the run should be printed on the console/terminal used to run.
* --output “<path>” – specifies the path where the HTML report has to be generated! Eg: --output "C:\\\Users\\\320073125\\\Desktop\\\"
* --mode “strict” – specifies to use all types of symbols as token, skip only blocks marked as ignored. Other options available are “mild” and “weak”
* --format “java” – specifies that the tool will run only on java files. Other formats can be added to the same by specifying them as comma separated values. Other supported formats are available here. Eg: --format “java,csharp,c++”. If not specified, the tool will run on “all” format of files it finds in the source-code.
* --ignoreCase true – specifies that the duplicates will be identified by ignoring lower/upper case uniqueness.
“C:\\\Users\\\320073125\\\Code\\\SampleCodeBase” – this is the actual, fully-qualified path where the source-code (including configurations & test-code) is present, on which the jscpd tool will be invoked.

Eg command:

jscpd --min-lines 3 --reporters "html" --output "C:\\\\Users\\\\320073125\\\\Desktop\\\\\\" --mode "strict" --ignoreCase true "C:\\\\HTML5\\\\TasyBackend\\\\tasy-backend\\\\CorCtb\\\\src\\\\main\\\\java\\\\com\\\\philips\\\\tasy\\\\app\\\\corctb\\\\corctbf4"
