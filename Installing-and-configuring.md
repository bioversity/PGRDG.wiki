In order to install this interface you need before to install [MongoDB](http://www.mongodb.org/), the [Ontology Wrapper](https://github.com/milko/OntologyWrapper) and all the php5 packages listed below:
* **Required dependancies**
 * [Service definitions](https://github.com/bioversity/PGRDG-definitions) repository<br />
   Clone the repo in your root folder, then edit the [`site.js`](https://github.com/bioversity/PGRDG/blob/master/common/include/conf/interface/site.js) file and insert the full path `definitions_dir` section (default value is `/Service/Library/definitions`)
 * PHP5+
    * php5-curl
    * php5-json
    * php5-mongo


If you want to manage your own database, you need also other packages listed below:

* **Other dependancies**
 * [MongoDB](http://www.mongodb.org/) - http://www.mongodb.org/
 * [Ontology Wrapper](https://github.com/milko/OntologyWrapper) - https://github.com/milko/OntologyWrapper
