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

#### Record::limit(5)->where(array('column_name'=>'column_value')) -> Record ?? null
Limit the number of results in the result set

#### Record::order(["created_at" => "desc"])->where(array('column_name'=>'column_value')) -> Record ?? null
Sorts the results (this can be used with other methods like `limit`), works with both "desc" and "asc". 

#### $record->save() 
Saves either a new record or updates an existing one.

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

## Preloading Associations
Imagine the following scenario
```php
$discussions = Discussion::getAll();
foreach($discussions as $discussion) {
   foreach($discussion->discussion_messages as $discussion_message) {
      echo $discussion_message->poll->id;
   }
}
```
Wouldn't it be nice if all the discussions, messages and polls can be fetched in one go? This is exactly what preloading renders possible.

For instance, to indicate that you intend to preload just the messages of the `Discussion` model.

```php
Discussion::include("discussion_messages")
```

You can also preload multiple associations
```php
Discussion::include(["discussion_messages", "user"])
// or alternatively
Discussion::include("discussion_messages")->include("user")
```

You can also preload nested associations
```php
Discussion::include(["discussion_messages" => "poll"])
```

The nesting can be arbitrarily deep
```php
Discussion::include(["discussion_messages" => ["poll" => "poll_options"]])
```

To actually run the query, you would need to terminate it with a `where`, `find_by` or `getAll`, e.g.
```php
Discussion::include(["discussion_messages" => "poll"])->getAll()
```

This can also be chained with `limit` or `order`
```php
Discussion::include("discussion_messages")->limit(5)->getAll()
Discussion::include("discussion_messages")->order(["updated_at" => "asc"])->getAll()
```

## Joins
Joining tables in SQL is a common operation.
```php
Record::joins("association_name")->getAll()
```

For example:
`Team::joins("team_members")->where(["user_id" => "2"])` generates the query 

```sql
SELECT teams.* from teams JOIN team_members ON team_members.team_id = teams.id WHERE user_id = 2;
```



This can also done with raw SQL (for more flexility), the following command produces the exact same query.

```php
Team::joins_raw_sql("JOIN team_members ON team_members.team_id = teams.id")->where(["user_id" => "2"])
```