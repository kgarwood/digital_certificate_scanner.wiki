# Digital Certificate Scanner

## What is it
The x509 Certificate Scanner is a Python-based application that attempts to find all x509 certificates within a target directory and identify when they are expiring, what types they are and what files contain them.  The application examines all certificates that may expire within a year of the time it runs.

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

## Licence
The application is open source according to the terms of the 
[MIT License]: https://opensource.org/licenses/MIT.