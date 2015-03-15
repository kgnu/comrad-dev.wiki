Introduction

The DB Object classes are probably the most important classes in the entire application.

They provide object oriented representations of the model data stored in comrads database.
Using DB Objects
Creating a New DB Object Instance

The constructor of a DB Object class takes an associative array of key/value parameters.

public function __construct($params = array()) { ... }

You can create a new Album object like this:

<?php
    $album = new Album(array(
        'Title' => 'Rubber Soul',
        'Artist' => 'The Beatles',
        'Label' => 'Capitol'
    ));
?>

where the keys ('Title', 'Artist', and 'Label') correspond to names of fields in the Album class.
Manipulating and Retrieving a DB Object's Properties

After a DB object has been created, you can manipulate its properties by doing the following:

<?php
    $album->Title = 'Abbey Road';
?>

You can reference the properties like so:

<?php
    echo $album->Title;
?>

Storing, Retrieving, and Deleting Persisted DB Objects

See the page on Accessing Data.
Other Useful Methods

    isNew(): Returns true if the object is new, false if it is not. It determines this by checking for a primary key value.
    hasColumn($columnName): Returns true if the supplied column exists, false if it does not.
    getColumnType($columnName): Returns the type of the supplied column.
    isRequiredField($columnName): Returns true if the supplied column is required, false if it is not.
    hasAllRequiredFields(): Returns true if the object has a value for all of its required fields, false if it does not.
    hasValidRequiredFields(): Returns true if the object has valid required fields, false if it does not.
    toArray(): Returns an associative array representation of the object, useful for encoding to JSON (see below).
    getPrimaryKey(): Returns the string name of the column used as the primary key.
    getTitleColumn(): Returns the string name of the column used as the title column.
    fetchForeignKeyItem($columnName): Executes a query to populate the specified foreign key item. 

Implementing a DB Object
An Example: The Album DB Object

The Album DB Object represents a music album such as Rubber Soul by the Beatles.

The root class from which all DB Objects inherit is the AbstractDBObject class. This abstract class provides a framework inside of which each DB Object can define itself.

<?php

    class Album extends AbstractDBObject {
        ...

Column Definition

Each DB Object overrides the constructor, and defines its columns.

These column names and types correspond to the columns in the database.

        ...
        public function __construct($params) {
            $this->columns = array(
                'AlbumID' => array(
                    'type' => 'PrimaryKey'
                ),
                'Artist' => array(
                    'type' => 'UppercaseString'
                ),
                'Label' => array(
                    'type' => 'UppercaseString',
                    'required' => true
                ),
                'Local' => array(
                    'type' => 'Boolean'
                ),
                'Compilation' => array(
                    'type' => 'Boolean'
                ),
                ...

Every column has a type attribute. This defines the type of the column. These aren't exactly mapped to SQL types or PHP types, but are instead a set of custom types defined in the AbstractDBObject class.

The required attribute specifies if the field is required. It defaults to false, not required. (The primary key is always required).

                ...
                'Title' => array(
                    'type' => 'UppercaseString',
                    'required' => true,
                    'titlecolumn' => true
                ),
                ...

The titlecolumn attribute is a way of marking which field represents the title of this object. You could just rely on the column being named 'Title', but this is a more flexible implementation, since the column may be something like 'Name'. There can only be one column with the titlecolumn attribute set.

                ...
                'AddDate' => array(
                    'type' => 'Date',
                    'required' => true,
                    'tostring' => 'Add Date'
                ),
                'AlbumArt' => array(
                    'type' => 'String',
                    'tostring' => 'Album Art'
                )
                ...

The tostring attribute provides a way of providing a human-readable label for the column. Instead of printing 'AlbumArt', for example, we would probably want to add a space, making it 'Album Art'.

                ...
                'Location' => array(
                    'type' => 'Enumeration',
                    'possiblevalues' => array(
                        'GNU Bin',
                        'Personal',
                        'Library',
                        'Digital Library'
                    )
                ),
                ...

Columns of type Enumeration require an array of possible values.

                ...
                'GenreID' => array(
                    'type' => 'ForeignKey',
                    'foreignType' => 'Genre',
                    'required' => true,
                    'tostring' => 'Genre'
                ),
                ...

Foreign Keys can be defined with the ForeignKey type. The foreignType attribute is required in this case, which specifies the type of DB Object which this foreign key references.

                ...
                'Genre' => array(
                    'type' => 'ForeignKeyItem',
                    'foreignType' => 'Genre',
                    'localcolumn' => 'GenreID',
                    'foreigncolumn' => 'GenreID'
                ),
                ...

Though they are not automatically saved to or read from the database, you can define ForeignKeyItem types which can hold DB Objects from foreign key relationships. This field can only be set to an object of the type specified by the foreignType attribute. A column of this type also requires that you specify the localcolumn (the foreign key) and the foreigncolumn (the primary key of the foreign type).

ForeignKeyItems can be fetched by calling the fetchForeignKeyItem($columnName) method. For example, $album->fetchForeignKeyItem('Genre') will fetch the Genre specified by $album->GenreID so that you can reference it as $album->Genre.

                ...
                'Tracks' => array(
                    'type' => 'ForeignKeyCollection',
                    'foreignType' => 'Track',
                    'localcolumn' => 'AlbumID',
                    'foreigncolumn' => 'AlbumID'
                ),
                ...

The ForeignKeyCollection type can be used to represent a one to many relationship. For example, an Album can contain an array of Tracks based on a foreign key relationship.

                ...
            );
        }
        ...

Other Methods

        ...
        public function getTableColumnPrefix() {
            return 'a_';
        }
        ...

The getTableColumnPrefix() method provides support for column prefixes. Columns in the Album table are prefixed with an 'a' to make the column names unique when joined with other tables.

        ...
        public function getTableName() {
            return 'Albums';
        }
        ...

The getTableName() method just specifies the name of the table containing records for this class.

        ...
        public function __toString() {
            return $this->Title;
        }
        ...

The __toString() method simply returns a value to be used when an object of the class is interpreted as a String.

        ...
    }

?>

Properties

Possible properties for each column include:

    type
        Integer
        PrimaryKey
        ForeignKey
        String
        ShortString
        UppercaseString
        Enumeration
        Date
        Boolean
        ForeignKeyItem
        ForeignKeyCollection 
    required (Defaults to false)
    titlecolumn (Only one column can have this attribute)
    tostring
    possiblevalues (An array of possible values for columns of Enumeration type)
    foreignType
    localcolumn
    foreigncolumn 

Inheritance

DB Object inheritance is currently implemented using the Single Table with Discriminator pattern. All classes in a hierarchy are stored together in a single table. Each record in the table represents an object of a certain class in the hierarchy. An extra column, the Discriminator column, specifies the class to which each object belongs to.

The Event class hierarchy is a good example of this inheritance.
Column Sets

Column Sets are a way of adding groups of columns to various classes. Each column set can be added to multiple classes, in a manner that is not dependent on inheritance.
DB Object JSON Encoding

Each DB Object is represented by a Javascript object with two top-level properties: Type and Attributes.

    Type should be a string stating the PHP class of the DB Object.
    Attributes contains an associative array with the key/value pairs representing the properties of the DB Object. 

The PHP object,

<?php

    $track = new Track(array(
        'TrackID' => 456,
        'AlbumID' => 123,
        'Title' => 'Nowhere Man',
        'TrackNumber' => 4,
        'DiskNumber' => 1,
        'Duration' => 162
    ));

?>

should be encoded to JSON as the following:

{
    "Type": "Track",
    "Attributes": {
        "TrackID": 456,
        "AlbumID": 123,
        "Title": "Nowhere Man",
        "TrackNumber": 4,
        "DiskNumber": 1,
        "Duration": 162
    }
}

Foreign Key Items and Foreign Key Collections can be encoded as well. We could include the Album and Genre information in this Track object:

<?php

    $track = new Track(array(
        'TrackID' => 456,
        'AlbumID' => 123,
        'Album' => array(
            'AlbumID' => 123,
            'Title' => 'Rubber Soul',
            'Artist' => 'The Beatles',
            'Label' => 'Capitol',
            'GenreID' => 23,
            'Genre' => array(
                'GenreID' => 23,
                'Name' => 'Rock',
                'TopLevel' => true
            ),
            'Local' => false,
            'Compilation' => false,
            'Location' => 'Library'
        ),
        'Title' => 'Nowhere Man',
        'TrackNumber' => 4,
        'DiskNumber' => 1,
        'Duration' => 162
    ));

?>

It would then be encoded to JSON as the following:

{
    "Type": "Track",
    "Attributes": {
        "TrackID": 456,
        "AlbumID": 123,
        "Album": {
            "Type": "Album",
            "Attributes": {
                "AlbumID": 123,
                "Title": "Rubber Soul",
                "Artist": "The Beatles",
                "Label": "Capitol",
                "GenreID": 23,
                "Genre": {
                    "Type": "Genre",
                    "Attributes": {
                        "GenreID": 23,
                        "Name": "Rock",
                        "TopLevel": true
                    }
                },
                "Local": false,
                "Compilation": false,
                "Location": "Library"
            }
        }
        "Title": "Nowhere Man",
        "TrackNumber": 4,
        "DiskNumber": 1,
        "Duration": 162
    }
}

Encoding

The toArray() defined in the AbstractDBObject class, which each DB Object inherits from, makes encoding simple:

<?php

    $track = new Track(array(
        'TrackID' => 456,
        'AlbumID' => 123,
        'Title' => 'Nowhere Man',
        'TrackNumber' => 4,
        'DiskNumber' => 1,
        'Duration' => 162
    ));

    // Prints out the $track object, encoded as a JSON string in the proper format.
    echo json_encode($track->toArray());

?>

Decoding

To decode a DB Object from a JSON string, you can use the json_decode() function:

<?php

    // The JSON string representing the DB Object
    $json = '{"Type":"Track","Attributes":{ ... }}';

    $decoded = json_decode($json, true); // Create an associative array from the JSON

    $track = new $decoded['Type']($decoded['Attributes']);

    // Prints out the $track DB Object
    print_r($track);

?>