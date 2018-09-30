
## # Download and Set up
Download and set up the application environment like this:
```
git clone https://github.com/kgarwood/digital_certificate_scanner.git
cd digital_certificate_scanner
virtualenv digital-certificate-scanner-env
source digital-certificate-scanner-env/bin/activate
pip3 install -r requirements.txt
```
## Run the Demo Version
When you run the demo version, the scanner generates a bunch of fake x509 certificates that are
maintained in memory.  It pretends it read it from a target directory and then generates 
reports in the directory ```digital_certificate_scanner/report_results```.  To run the demo:

```
PYTHONPATH=. python3 ./digital_certificate_scanner/scanner.py --demo
```

## Run your Production Version
```
PYTHONPATH=. python3 ./cert_scanner/scanner.py --configuration-path [path]
```

