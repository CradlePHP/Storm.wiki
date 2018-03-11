- [API](#api)
    - [bind](#bind)
    - [collection](#collection)
    - [delete](#delete)
    - [deleteRows](#deleteRows)
    - [getBinds](#getBinds)
    - [getConnection](#getConnection)
    - [getLastInsertedId](#getLastInsertedId)
    - [getModel](#getModel)
    - [getQueries](#getQueries)
    - [getRow](#getRow)
    - [insert](#insert)
    - [insertRow](#insertRow)
    - [insertRows](#insertRows)
    - [model](#model)
    - [query](#query)
    - [search](#search)
    - [select](#select)
    - [setBinds](#setBinds)
    - [setCollection](#setCollection)
    - [setModel](#setModel)
    - [setRow](#setRow)
    - [update](#update)
    - [updateRows](#updateRows)

<a name="api"></a>
## API

----

<a name="bind"></a>

### bind

Binds a value and returns the bound key 

#### Usage

```
$database->bind(*string|array|number|null $value);
```

#### Parameters

 - `*string|array|number|null $value` - What to bind

Returns `string`

#### Example

```
$database->bind('foo');
```

----

<a name="collection"></a>

### collection

Returns collection 

#### Usage

```
$database->collection(array $data);
```

#### Parameters

 - `array $data` - Initial collection data

Returns `Eden\Sql\Collection`

#### Example

```
$database->collection();
```

----

<a name="delete"></a>

### delete

Returns the delete query builder 

#### Usage

```
$database->delete(*string|null $table);
```

#### Parameters

 - `*string|null $table` - The table name

Returns `Eden\Sql\Delete`

#### Example

```
$database->delete('foo');
```

----

<a name="deleteRows"></a>

### deleteRows

Removes rows that match a filter 

#### Usage

```
$database->deleteRows(*string|null $table, array|string $filters);
```

#### Parameters

 - `*string|null $table` - The table name
 - `array|string $filters` - Filters to test against

Returns `Eden\Sql\Collection`

#### Example

```
$database->deleteRows('foo');
```

----

<a name="getBinds"></a>

### getBinds

Returns all the bound values of this query 

#### Usage

```
$database->getBinds();
```

#### Parameters

Returns `array`

----

<a name="getConnection"></a>

### getConnection

Returns the connection object if no connection has been made it will attempt to make it 

#### Usage

```
$database->getConnection();
```

#### Parameters

Returns `resource` - PDO connection resource

----

<a name="getLastInsertedId"></a>

### getLastInsertedId

Returns the last inserted id 

#### Usage

```
$database->getLastInsertedId(string|null $column);
```

#### Parameters

 - `string|null $column` - A particular column name

Returns `int` - the id

#### Example

```
$database->getLastInsertedId();
```

----

<a name="getModel"></a>

### getModel

Returns a model given the column name and the value 

#### Usage

```
$database->getModel(*string $table, *string $name, *scalar|null $value);
```

#### Parameters

 - `*string $table` - Table name
 - `*string $name` - Column name
 - `*scalar|null $value` - Column value

Returns `Eden\Sql\Model|null`

#### Example

```
$database->getModel('foo', 'foo', $value);
```

----

<a name="getQueries"></a>

### getQueries

Returns the history of queries made still in memory 

#### Usage

```
$database->getQueries(int|string|null $index);
```

#### Parameters

 - `int|string|null $index` - A particular index to return

Returns `array|null` - the queries

#### Example

```
$database->getQueries();
```

----

<a name="getRow"></a>

### getRow

Returns a 1 row result given the column name and the value 

#### Usage

```
$database->getRow(*string $table, *string $name, *scalar|null $value);
```

#### Parameters

 - `*string $table` - Table name
 - `*string $name` - Column name
 - `*scalar|null $value` - Column value

Returns `array|null`

#### Example

```
$database->getRow('foo', 'foo', $value);
```

----

<a name="insert"></a>

### insert

Returns the insert query builder 

#### Usage

```
$database->insert(string|null $table);
```

#### Parameters

 - `string|null $table` - Name of table

Returns `Eden\Sql\Insert`

#### Example

```
$database->insert();
```

----

<a name="insertRow"></a>

### insertRow

Inserts data into a table and returns the ID 

#### Usage

```
$database->insertRow(*string $table, *array $setting, bool|array $bind);
```

#### Parameters

 - `*string $table` - Table name
 - `*array $setting` - Key/value array matching table columns
 - `bool|array $bind` - Whether to compute with binded variables

Returns `Eden\Sql\Index`

#### Example

```
$database->insertRow('foo', array('foo' => 'bar'));
```

----

<a name="insertRows"></a>

### insertRows

Inserts multiple rows into a table 

#### Usage

```
$database->insertRows(*string $table, array $setting, bool|array $bind);
```

#### Parameters

 - `*string $table` - Table name
 - `array $setting` - Key/value 2D array matching table columns
 - `bool|array $bind` - Whether to compute with binded variables

Returns `Eden\Sql\Index`

#### Example

```
$database->insertRows('foo');
```

----

<a name="model"></a>

### model

Returns model 

#### Usage

```
$database->model(array $data);
```

#### Parameters

 - `array $data` - The initial data to set

Returns `Eden\Sql\Model`

#### Example

```
$database->model();
```

----

<a name="query"></a>

### query

Queries the database 

#### Usage

```
$database->query(*string $query, array $binds);
```

#### Parameters

 - `*string $query` - The query to ran
 - `array $binds` - List of binded values

Returns `array`

#### Example

```
$database->query('foo');
```

----

<a name="search"></a>

### search

Returns search 

#### Usage

```
$database->search(string|null $table);
```

#### Parameters

 - `string|null $table` - Table name

Returns `Eden\Sql\Search`

#### Example

```
$database->search();
```

----

<a name="select"></a>

### select

Returns the select query builder 

#### Usage

```
$database->select(string|array $select);
```

#### Parameters

 - `string|array $select` - Column list

Returns `Eden\Sql\Select`

#### Example

```
$database->select();
```

----

<a name="setBinds"></a>

### setBinds

Sets all the bound values of this query 

#### Usage

```
$database->setBinds(*array $binds);
```

#### Parameters

 - `*array $binds` - key/values to bind

Returns `Eden\Sql\Index`

#### Example

```
$database->setBinds(array('foo' => 'bar'));
```

----

<a name="setCollection"></a>

### setCollection

Sets default collection 

#### Usage

```
$database->setCollection(*string $collection);
```

#### Parameters

 - `*string $collection` - Collection class name

Returns `Eden\Sql\Index`

#### Example

```
$database->setCollection('foo');
```

----

<a name="setModel"></a>

### setModel

Sets the default model 

#### Usage

```
$database->setModel(*string Model);
```

#### Parameters

 - `*string Model` - class name

Returns `Eden\Sql\Index`

#### Example

```
$database->setModel('foo');
```

----

<a name="setRow"></a>

### setRow

Sets only 1 row given the column name and the value 

#### Usage

```
$database->setRow(*string $table, *string $name, *scalar|null $value, *array $setting);
```

#### Parameters

 - `*string $table` - Table name
 - `*string $name` - Column name
 - `*scalar|null $value` - Column value
 - `*array $setting` - Key/value array matching table columns

Returns `Eden\Sql\Index`

#### Example

```
$database->setRow('foo', 'foo', $value, array('foo' => 'bar'));
```

----

<a name="update"></a>

### update

Returns the update query builder 

#### Usage

```
$database->update(string|null $table);
```

#### Parameters

 - `string|null $table` - Name of table

Returns `Eden\Sql\Update`

#### Example

```
$database->update();
```

----

<a name="updateRows"></a>

### updateRows

Updates rows that match a filter given the update settings 

#### Usage

```
$database->updateRows(*string $table, *array $setting, array|string $filters, bool|array $bind);
```

#### Parameters

 - `*string $table` - Table name
 - `*array $setting` - Key/value array matching table columns
 - `array|string $filters` - Filters to test against
 - `bool|array $bind` - Whether to compute with binded variables

Returns `Eden\Sql\Index`

#### Example

```
$database->updateRows('foo', array('foo' => 'bar'));
```
