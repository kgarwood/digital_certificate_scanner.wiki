# Digital Certificate Scanner

## What is it
The x509 Certificate Scanner is a prototype application that attempts to find all x509 certificates within a target directory and identify when they are expiring, what types they are and what files contain them.  The application examines all certificates that may expire within a year of the time it runs.

It produces various kinds of reports that show:
* when a certificate is expiring, where files containing it are located and what releases may be required to fix the expiration problem in production.
* graphs and spreadsheets that project work estimates over the coming year in terms of number of certificates, number of affected files and number of releases broken down by week and month
* a list of files that are associated with certificates that have already expired

## Who is it for
The scanner is most likely to be used by software developers who maintain applications with these characteristics:
* they support public key infrastructure activities
* they are complex code bases that are managed through multiple code repositories
* they need to reference x509 certificate records

The application assumes that all the code repositories that support an application are managed within a single directory.  For example, a directory called ~/code may contain dozens of code repositories that have been cloned from Github.

## Use Case Scenario
Imagine you have some complex system that has a need to manage digital certificates.  Assume that whenever you create or receive one, you put it in some main certificate directory that represents the system's inventory of digital certificates.  For reasons which may vary from one project to another, a given digital certificate may appear or be referenced in multiple files that are managed across multiple code repositories. Also, a given file in a repository may refer to multiple digital certificates.  For example, a certificate could appear in a text file, or it may be referenced in some configuration file that references other certificates as well.

When those certificates expire, you may need to delete, replace or update various files.  Publishing these changes to update the system may require various automated release processes. You would like something to help you assess what work needs to be done to help remedy any expiring certificate. And now it's time to look at this diagram!

![System diagram](https://github.com/kgarwood/digital_certificate_scanner/blob/master/doc/system.jpg)

The Digital Certificate Scanner applies multiple ways of identifying references to x509 certificates.  It scans through every file of every directory of every repository in some target directory that contains the code base that supports your system. It may find the same certificate in multiple sweeps that try to extract certificate data stored in various file formats.  In some cases it may also find unreferenced certificates (like the green square indicated in the diagram).  These are certificates that appear in the main certificate directory but which do not appear in any of the code repositories in the target directory.

The Scanner consolidates the certificate collection and then uses various the file locations and attributes of the x509 certificates to derive more information.  For example, it may use the locations of a certificate's files to determine what automated release process is needed to publish the changes.

It then generates various types of 
[reports](https://github.com/kgarwood/digital_certificate_scanner/wiki/Application-Features)

## Licence
The application is open source according to the terms of the 
[MIT License]: https://opensource.org/licenses/MIT.