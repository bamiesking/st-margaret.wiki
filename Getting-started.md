Welcome to the St Margaret's Centre Access Database wiki!

To start using the database, download the latest release from [the releases page](https://github.com/bamiesking/st-margaret/releases). Save it in a location of your choice, and once the download is complete double-click the file to launch the database. 

# Linking front-end to back-end

The file you have downloaded is the front-end portion of the database - this contains all the forms, queries and reports that make up the visual interface. The data is stored in a secure back-end, which you need to connect your front-end to in order to access the data. To do this, in the top ribbon click `External Data > New Data Source > From Database > Access`. This will open a new window - use the `Browse` button to navigate to and select the back-end database stored on your shared drive, and then select the `Link to the data source by creating a linked table` option. You may need to enter a password.

If you see a Microsoft Access Security Notice, click `Open` to dismiss it. In the Link Tables window, click `Select All` and then `OK`.

The front-end is now linked to the back-end, and you should be able to see all service user data. To confirm this, open the Menu window by double clicking on it in the Navigation Pane on the left (if it is not already open), and click the Service user dropdown. If it is populated with data, the link was successful.