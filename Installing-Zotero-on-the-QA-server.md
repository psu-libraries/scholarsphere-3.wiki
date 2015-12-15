Follow the steps here using wget to install nvm: https://github.com/psu-stewardship/scholarsphere/wiki/Installing-Zotero-Components-On-a-Mac

Configure for redis before step 3

```
{
  "arkivo": {
    "plugins": [ "arkivo-sufia" ],
    "sufia": {
      "base": "http://scholarsphere-qa.dlt.psu.edu"
    },
    "redis": {
      "port": 6379,
      "host": "ssrepo1qa",
      "options": {
      }
    }
  }
}
```
