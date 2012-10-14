# Configure

## Compile time configuration

The macro needs a connection to the database at compile time to read schema metadata. The connection is configured with following system properties:

* sqltyped.url
* sqltyped.driver
* sqltyped.username
* sqltyped.password

In addition, the macro needs an instance of Configuration which can be passed as an implicit parameter.

```scala
    object Tables { trait person; trait job_history }
    object Columns { object name; object age; object salary; object count; object avg }
    implicit val c = Configuration(Tables, Columns)
```

In object ```Tables``` you need to create a type for each table. These types will be used when tagging PK and FK columns.

In object ```Columns``` you need to create a type for each column accessed with record syntax. See [Working with records](#records).

Note, future versions will automatically create these types by using macro types (not available in Scala yet).

## Runtime configuration



# Connection & transaction management

TBD

<a id="records"></a>
# Working with records

TBD
