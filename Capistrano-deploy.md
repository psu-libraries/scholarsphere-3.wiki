Deploy command where environment is one of qa|staging|demo|production:
`cap [environment] deploy`

Other helpful deployment options
* deploy to staging environment: `cap staging deploy`
* deploy a specific branch, develop to qa environment: `cap -s branch=develop qa deploy`
* deploy a specific revision, in this case c9800f1, to staging environment: `cap -s revision=c9800f1 staging deploy`
* deploy a specific tag, my_tag, to production environment: `cap -s tag=my_tag production deploy`

