There are a few scenerios in which you may need to remove linked tables from the database, such as if the back-end has been moved or if there is a mistake in a release of the front-end where linked tables on the development machine have not been removed before a version release. In order to do this, open the front-end database in MS Access, and follow the following steps:

1. Click on the 'Linked Table Manager' button in the 'External Data' tab 

![Linked Table Manger button in the External Data tab](https://i.ibb.co/CzV8Hjp/Annotation-2020-08-18-223047.png)

2. In the Linked Table Manager window, tick the box next to the data source name with a path you don't recognise, then click Delete. 

![The Linked Table Manager window](https://i.ibb.co/mNh8qz7/Annotation-2020-08-18-223602.png)

3. Click Refresh, and then close the Linked Table Manager. If you have already linked your local back-end, close and reopen the database. If you haven't linked the back-end, click [here](https://github.com/bamiesking/st-margaret/wiki/Getting-started#linking-front-end-to-back-end).