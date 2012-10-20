# Phases

The sqltyped macro is a minicompiler which takes SQL string as an input and outputs Scala AST. Effectively it turns this:

```scala
    sql("select name, age from person where age > ?")
```

into this:

```scala
    new Query1[Int, (name.type, String) :: (age.type, Int) :: HNil] { 
      def apply(i1: Int)(implicit conn: Connection) = {
        val stmt = conn.prepareStatement("select name, age from person where age > ?")
        stmt.setInt(i1)
        withResultSet(stmt) { rs =>
          val rows = collection.mutable.ListBuffer[(name.type, String) :: (age.type, Int) :: HNil]()
          while (rs.next) {
            rows.append((name -> rs.getString(1)) :: (age -> rs.getInt(2)) :: HNil)
          }
          rows.toList
        }
      }
    }
```

It does the conversion in several phases.

![Phases](https://raw.github.com/jonifreeman/sqltyped/master/docs/phases.png)

## Phase 1: parse SQL

Compilation starts by parsing a SQL statement. Successful parsing produces ```Statement[Option[String]]```. Statement is internally used data type for SQL AST and is parameterized by type of table references in column definitions. For instance, in a statement ```SELECT name, p.age from person p``` column ```name``` has a table reference ```None```, and column ```age``` has a table reference ```Some("p")```.

```scala
    SqlParser.parse(sql: String): ?[Statement[Option[String]]
```

## Phase 2: resolve tables

Next phase resolves all table references to point to a concrete table. For instance, in a statement ```SELECT name, p.age from person p``` both columns reference a table ```Table("person")```.

```scala
    Ast.resolveTables(stmt: Statement[Option[String]]): ?[Statement[Table]]
```

## Phase 3: type AST

Typer infers input and output types of a statement by reading column types from database schema.

```scala
    Typer.infer(stmt: Statement[Table], useInputTags: Boolean): ?[TypedStatement]
```

## Phase 4: analyze AST

In analysis phase types are refined. For instance by analyzing a query we can infer that the following query always returns exactly one row: ```select count(1) from person where age > ?```. Thus, its type can be refined from the initial type ```Int => List[Long]``` to a more exact ```Int => Long```.

```scala
    Analyzer.refine(stmt: TypedStatement): ?[TypedStatement]
```

## Phase 5: code generation

Finally Scala AST is generated and embedded into compiled program. 

```scala
    SqlMacro.codeGen(stmt: TypedStatement, sql: String): Tree
```

# Dialects
