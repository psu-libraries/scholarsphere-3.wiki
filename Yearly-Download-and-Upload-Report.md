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
1. ssh into web production server
2. `cd scholarsphere/current/`
3. `bundle exec rails c production`
4. run query using date range

```
FileDownloadStat.where(date: DateTime.parse('2016-07-01')..DateTime.parse('2017-07-01')).reduce(0){|sum, fds| sum+ fds.downloads}
```
OR

```
FileDownloadStat.where(date: DateTime.parse('2018-05-01')..DateTime.parse('2019-04-30')).sum(&:downloads)
```

To get the top 10 downloaded objects 
```
downloads_per_object = {}
downloads = FileDownloadStat.where(date: DateTime.parse('2017-07-01')..DateTime.parse('2018-07-01')).each {|a| downloads_per_object[a.file_id] = downloads_per_object.fetch(a.file_id,0)+a.downloads}
# getting more than 10 incase some objects have been deleted
top20 = downloads_per_object.to_a.sort{|a,b| a[1] <=> b[1]}.last(20)
top10_file_sets = top20.map{|item| ActiveFedora::Base.find(item[0]) rescue item[0]}.reject {|item| item.is_a? String}.last(10)
top_10_file_sets.each {|fs| puts fs.parent.url.to_s}
```

To get the total size of uploads:

    > results = ActiveFedora::SolrService.query("date_uploaded_dtsi:[2017-07-01T00:00:00Z TO 2018-06-30T23:59:59Z]", fq: "has_model_ssim:FileSet", fl:["file_size_lts"], rows: 10000)
    > results.map { |hit| hit["file_size_lts"] }.compact.inject(0){|sum,x| sum + x }

To get the uploads by resource type
**Note: the resource type gets a bit weird becuase we are querying on tesim**

For this list just eliminate the dups and reset the label
  * Research Paper
  * Software or Program Code
  * Map or Cartographic Material
  * Masters Thesis
  * Conference Proceeding

For this list you need to look at the results and subtract the multi word results from the single word results
  * Capstone Project & Project
  * Part of Book & Book
```
https://<server name>/<solr endpoint>/collection1/select?facet.field=resource_type_tesim&facet=on&q=date_uploaded_dtsi:[2015-07-01T00:00:00Z%20TO%202016-07-01T23:59:59Z]&facet.limit=100&fl=id
```
