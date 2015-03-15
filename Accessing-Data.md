Introduction

The data layer offers clean, flexible, object-oriented access to the database that allows developers to avoid writing messy queries straight into the code.

This page covers the PHP side of things. For access via Javascript, check out the AJAX DB Interface.
Database Objects

Database objects (DBObjects) are PHP classes that mirror tables in the database. They provide an object-oriented representation of the data and can be created, read, updated, and deleted.
Getting a Database Connection

The DB class, located at lib/classes/DataLayers/DB.php, is a singleton class that handles all interaction with the database. No more than one connection is maintained with the database per client request.

DB class instances can be retrieved by calling the getInstance method and passing the name of the database as a parameter:

// Get a connection to the database
$db = DB::getInstance('MySql');

To support multiple databases, the input string 'MySql' specifies which connection parameters to use from the configuration file:

// From config.php
$config['MySql_Host'] = 'xxxxx';
$config['MySql_Username'] = 'xxxxx';
$config['MySql_Password'] = 'xxxxx';
$config['MySql_Database'] = 'xxxxx';

Queries can then be performed using the DB instance.
Querying the Database

All methods take as a parameter an instance of a DBObject. Each of them use this object differently.
Get

The get method returns exactly one DBObject, and is generally used to find objects with a specified primary key.

// Get the Album with AlbumID = 123
$album = $db->get(new Album(array('AlbumID' => 123)));

Insert

The insert method inserts data from the given DBObject into the database. If the query is successful, it returns the primary key of the newly created object. If the query fails, it returns false. The query will fail if any required fields are missing or if any fields contain invalid values.

// Create a new album
$album = new Album(array(
  'Title' => 'Rubber Soul',
  'Artist' => 'The Beatles',
  'Label' => 'Parlophone',
  'GenreID' => 24
));

// Insert the album into the database
$pk = $db->insert($album);

Update

The update method updates the attributes of the given DBObject with the given primary key. If the query is successful, it returns the primary key of the updated object. If the query fails, it returns false.

// Get the Album with AlbumID = 123
$album = $db->get(new Album(array('AlbumID' => 123)));

// Change the Title attribute
$album->Title = 'Rubber Mole';

// Send a request to the database to commit the changes to this Album
$db->update($album);

Delete

The delete method deletes the given DBObject from the database, and is generally used to delete DBObjects with a specified primary key. If the query is successful, it returns true. If the query fails, it returns false.

// Delete the Album with AlbumID = 123
$db->delete(new Album(array('AlbumID' => 123)));

Find

The find method returns an array of all results matching the attributes of the given DBObject.

It also takes two additional parameters:

    count: A variable passed by reference that is set by the find method to contain the number of results returned by the query.
    options: An array of options to be passed to the find method. Possible options include:
        limit: The maximum number of results to be returned. If set to NULL, find will return all results. Defaults to 100.
        offset: The number of results to skip. Defaults to 0.
        sortcolumn: The column on which to sort. If false, results will be sorted by primary key. Defaults to false.
        ascending: Boolean value that determines whether sorting should be done in ascending order (true) or descending order (false). Defaults to ascending (true).
        fuzzytextsearch: Boolean value that determines whether the query should perform substring matching. For example, searching for an album with the artist set to 'eat' would return albums by 'The Beatles' and other artists whose names contain the substring 'eat'. Defaults to false. 

        (The rest of these are old and unused, they may not work anymore) 

        rangecolumn: Limits results to only those with the value of this column within a range specified by rangemin and rangemax. If false, results will not be limited. Defaults to false.
        rangemin: The minimum value of rangecolumn that objects may have to be considered. If false, a minimum will not be enforced. Defaults to false.
        rangemax: The maximum value of rangecolumn that objects may have to be considered. If false, a maximum will not be enforced. Defaults to false.
        rangeinclusivemin: Determines if objects with the rangecolumn equal to rangemin should be included. Defaults to false.
        rangeinclusivemax: Determines if objects with the rangecolumn equal to rangemax should be included. Defaults to false. 

// Set up the search parameters
$searchAlbum = new Album(array(
  'Artist' => 'eat'
));

// Set up the query options
$options = array(
  'limit' => 10, // Only return 10 results
  'offset' => 20, // Skip the first 20 results
  'sortcolumn' => 'Title', // Sort the results by Title
  'fuzzytextsearch' => true // Search by substring
);

// Execute the query
$albums = $db->find($searchAlbum, $count, $options);

echo('Query found '.$count.' results...');
foreach ($albums as $album) {
  echo('Album #'.$album->AlbumID.': '.$album->Title.' by '.$album->Artist);
}