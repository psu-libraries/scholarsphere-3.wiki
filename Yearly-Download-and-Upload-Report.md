Each year we are asked to get the numbers for how many files were deposited into ScholarSphere and how many downloads occurred.

To get the uploaded Objects run
```
https://<server name>/<solr endpoint>/collection1/select?q=date_uploaded_dtsi%3A%5B2016-07-01T00%3A00%3A00Z+TO+2017-07-01T23%3A59%3A59Z%5D&fq=has_model_ssim%3AGenericWork&wt=json&indent=true
```

To get the uploaded files run
```
https://<server name>/<solr endpoint>/collection1/select?q=date_uploaded_dtsi%3A%5B2016-07-01T00%3A00%3A00Z+TO+2017-07-01T23%3A59%3A59Z%5D&fq=has_model_ssim%3AFileSet&wt=json&indent=true
```

To get the Downloads run
```
FileDownloadStat.where(date: DateTime.parse('2016-07-01')..DateTime.parse('2017-07-01')).reduce(0){|sum, fds| sum+ fds.downloads}
```

To get the total size of uploads:

    > results = ActiveFedora::SolrService.query("date_uploaded_dtsi:[2017-07-01T00:00:00Z TO 2018-06-30T23:59:59Z]", fq: "has_model_ssim:FileSet", fl:["file_size_lts"], rows: 10000)
    > results.map { |hit| hit["file_size_lts"] }.compact.inject(0){|sum,x| sum + x }

