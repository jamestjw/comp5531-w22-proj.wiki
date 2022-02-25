# Models

Models should extend the `Record` class (each model should correspond to a table in the database). Each column of the table should be defined as a public attribute within the class. For example: 

``` php
class User extends Record {
    static protected $table_name = "users";

    public $id;
    public $student_id;
    public $first_name;
    public $last_name;
    public $email;
    public $is_admin;
    public $password_digest;
    public $created_at;
    public $updated_at;
}
```

## Convenience methods
Extension of the `Record` class comes with many benefits, notably many methods and class methods to make life simpler.

### Querying
#### Record::getAll() -> Array<Record>
Returns array of all records in the table

#### Record::where(array('column_name'=>'column_value')) -> Array<Record>
Returns array of records that match the condition

#### Record::find_by(array('column_name'=>'column_value')) -> Record ?? null
Returns the first record that matches the condition

#### Record::find_by_column_name('column_value') -> Record ?? null
This does the same as Record::find_by(array('column_name'=>'column_value'))

#### $record.save() 
For now, this method saves a new record.
TODO: Make this method update a record

## Associations
``` php
class Discussion extends Record {
    static protected $table_name = "discussions";
    static protected $has_many = array(
        "discussion_messages" => array(
            "class_name" => "DiscussionMessage",
            "foreign_key" => "discussion_id",
        )
    );

    public $id;
    public $user_id;
    public $title;
    public $created_at;
    public $updated_at;
}
```

### has_many

#### getter
Defining `has_many` associations in this manner provides convenient methods to access these associations from instances of records, e.g.
``` php
$discussion = Discussion::getAll()[0];
$discussion->discussion_messages # This would return Array<DiscussionMessage>
```

#### setter
Associations can be assigned really easily like so, 

``` php
$discussion = Discussion::getAll()[0];
$discussion->discussion_messages = array(new DiscussionMessage());
$discussion->save() // This saves the discussion and the associated DiscussionMessage while attaching the relevant foreign key
```