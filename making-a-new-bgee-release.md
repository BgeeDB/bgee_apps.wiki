Todo at each Bgee release.

## Webapp 

## Files available

## Server

* create a new alias for versioning queries made by the R package to the server, e.g.: `http://r13_2.bgee.org/	`

## FTP

* Update the TSV file `version.tsv`, at the root of the FTP directory: this file contains the list of Bgee versions available, and the URLs to access them, in descending order of release (newest release first). This file is notably used by the R package. Example:  

```
    version	release date	FTP URL	TopAnat URL
    14.0	xxx	ftp://ftp.bgee.org/bgee_v14_0/	http://r14_0.bgee.org/	
    13.2	2016-07-06	ftp://ftp.bgee.org/bgee_v13_2/	http://r13_2.bgee.org/	
```

## R Package