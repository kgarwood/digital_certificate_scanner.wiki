# Concepts of Certificates, Releases and Locations
A lot of the reports describe counts of certificates, releases and locations, broken down by week or month.
It's important to understand how they relate to one another so that you know that counts for releases and locations represent a kind of upper limit for estimating maintenance work.

A **certificate** is an x509 record, which may appear in files at multiple **locations** and may require one or multiple **releases** to publish the changes made to those files.  The same x509 record can appear in multiple file locations, but a file may also contain multiple x509 certificates.  For example, your application may have a single file that specifies multiple x509 certificate records.  If certificate A and B both appear in a file X, that file X will be counted twice rather than once in the results.  

The number of releases will also represent an upper limit.  A project could decide to update five certificates and do one release rather than individual ones for each certificate. It could also decide to do one release for each certificate in order to better isolate work needed to be done to fix each expiring certificate.

Only the weekly or monthly counts for certificates are exact; the other two are estimates.  Improving their accuracy is a future area of work.


# Reports Produced by the Application
## Certificate Spreadsheet Report
![Certificate spreadsheet report](https://github.com/kgarwood/digital_certificate_scanner/blob/master/doc/certificate_spreadsheet_report.png)

See the entire generated
[spreadsheet](https://github.com/kgarwood/digital_certificate_scanner/blob/master/doc/cert_expirations_range_2018-10-01_2019-10-01.csv).

## Dead Certificate Report
This report lists all the file names that contain certificates which have already expired as of the day before
the application is run.

![Dead certificate report](https://github.com/kgarwood/digital_certificate_scanner/blob/master/doc/dead_certificate_report.png)

See the entire example 
[report](https://github.com/kgarwood/digital_certificate_scanner/blob/master/doc/dead_cert_report-30-Sep-2018.txt)

## Detailed Certificate Report
This is probably the most useful report and it may later be used to automatically e-mail your support team work tickets.  For each digital certificate, it indicates when it is going to expire, what files it appears in and what work would be needed to do a release that publishes the file changes that need to be made.  It lists other
It lists detailed information about each certificate and where it is located. 


![Detailed certificate report](https://github.com/kgarwood/digital_certificate_scanner/blob/master/doc/detailed_certificate_report.png)

See the entire example 
[report](https://github.com/kgarwood/digital_certificate_scanner/blob/master/doc/detailed_expired_certs_range_2018-10-01_2019-10-01.txt).

## Monthly Certificates Spreadsheet
The total number of certificates, files and releases are broken down by month.

![Monthly certificates spreadsheet report](https://github.com/kgarwood/digital_certificate_scanner/blob/master/doc/monthly_results_spreadsheet_report.png)


See the entire sample 
[spreadsheet](https://github.com/kgarwood/digital_certificate_scanner/blob/master/doc/monthly_results_range_2018-10-01_2019-10-01.csv)

## Monthly Certificates Graph
The graph forecasts the number of digital certificates that will expire within a year of running the application.  Results are broken down by month.

![Monthly certificate graph](https://github.com/kgarwood/digital_certificate_scanner/blob/master/doc/monthly_certificates_graph.png)


## Monthly Locations Graph
The graph forecasts the number of files that will need to be altered when certificates expire within a year of running the application.  Results are broken down by month.  Note this value could count the same file multiple times if it references multiple certificates that will expire within the time frame.

![Monthly locations graph](https://github.com/kgarwood/digital_certificate_scanner/blob/master/doc/monthly_locations_graph.png)

## Monthly Releases Graph
The graph forecasts the number of releases that will be required to publish changes made to all the files that reference certificates that will expire within a year from when the application is run.  Results are broken down by calendar month.

![Monthly releases graph](https://github.com/kgarwood/digital_certificate_scanner/blob/master/doc/monthly_releases_graph.png)





## Weekly Certificates Spreadsheet
The total number of certificates, files and releases are broken down by calendar week number.

![Weekly certificates spreadsheet](https://github.com/kgarwood/digital_certificate_scanner/blob/master/doc/weekly_results_spreadsheet_report.png)

See the entire example
[spreadsheet](https://github.com/kgarwood/digital_certificate_scanner/blob/master/doc/weekly_results_range_2018-10-01_2019-10-01.csv)


## Weekly Certificates Graph
The graph forecasts the number of digital certificates that will expire within a year of running the application.  Results are broken down by week.

![Weekly certificates graph](https://github.com/kgarwood/digital_certificate_scanner/blob/master/doc/weekly_certificates_graph.png)


## Weekly Locations Graph
The graph forecasts the number of files that will need to be altered when certificates expire within a year of running the application.  Results are broken down by calendar week number.  Note this value could count the same file multiple times if it references multiple certificates that will expire within the time frame.

![Weekly locations graph](https://github.com/kgarwood/digital_certificate_scanner/blob/master/doc/weekly_locations_graph.png)

## Weekly Releases Graph
The graph forecasts the number of releases that will be required to publish changes made to all the files that reference certificates that will expire within a year from when the application is run.  Results are broken down by calendar week number.

![Weekly releases graph](https://github.com/kgarwood/digital_certificate_scanner/blob/master/doc/weekly_releases_graph.png)

