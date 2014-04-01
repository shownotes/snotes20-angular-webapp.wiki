* `/`
  * live list
* `/about`
* `/help`
* `/contact`
* `/archive`
  * list of all episodes for which a document has been created
  * loads of links to `/:podcast/:episode`
* `/doc/:name`
  * readonly view of an document
* `/doc/:name/edit`
  * edit view of an document
* `/:podcast`
  * list of all episodes inside the given podcast which have a document
* `/:podcast/:number`
  * a) a document exists => internal redirect to `/doc/:name`
  * b) no doucment exists => offer the user to create one
* `/admin`
  * administration interface
  * tabs
    * users
    * documents
    * podcasts
    * episodes
    * groups
    * publications
* `/admin/createDoc`
* `/admin/publicationRequests`