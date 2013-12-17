Start up a Rails console (on a prod box, as the right user, from the right directory): `RAILS_ENV=production rails c`

Use this to spit out CSV for user registrations over time:

```ruby
File.open('registrations.csv', 'w') do |f|
  registration_map = Hash.new(0)
  User.all.map { |u| registration_map[u.created_at.strftime('%m/%d/%Y')] += 1 }
  registration_map.each_entry { |date,count| f.write("#{date},#{count}\n") }
end
```

Use this to spit out CSV for file deposits over time:

```ruby
File.open('deposits.csv', 'w') do |f|
  created_map = Hash.new(0)
  created_key = Solrizer.solr_name('system_create', :stored_sortable, :type => :date)
  created_url = "#{ActiveFedora.solr_config[:url]}/terms?terms.fl=#{created_key}&terms.sort=index&terms.limit=-1&wt=json&omitHeader=true"
  created_json = open(created_url).read
  created_tuples = JSON.parse(created_json)['terms'][created_key]
  created_hash = Hash[*created_tuples]
  created_hash.map { |date,count| created_map[Date.parse(date).strftime('%m/%d/%Y')] += 1 }
  created_map.each_entry { |date,count| f.write("#{date},#{count}\n") }
end
```

(This should probably be a rake task, eh?)

Then import these CSV files into a spreadsheet of your choice. I use Google Drive, which lets me generate and publish zoomable charts.  Done!