#### Where can I edit site parameters?
In common/include/conf/interface/ you can find 3 json objects contained in javascript files.
* [site.js](https://github.com/bioversity/PGRDG/blob/master/common/include/conf/interface/site.js)<br />Here you can manage site preferences and Service's tracking
* [maintenance.js](https://github.com/bioversity/PGRDG/blob/master/common/include/conf/interface/maintenance.js)<br />If the `status` is set to `true` a waiting alert will be displayed to all connected users. In the `check_time` object you can set the refreshing times in which scripts controls its own state.
* [i18n.js](https://github.com/bioversity/PGRDG/blob/master/common/include/conf/interface/i18n.js)<br />Here you can add some translations