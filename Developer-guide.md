# Phases

The sqltyped macro is a minicompiler which takes SQL string as an input and outputs Scala AST.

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

In analysis phase types are refined. For instance by analyzing the query we can infer that a following query always returns exactly one row: ```select count(1) from person where age > ?```. Thus, its type can be refined from the initial type ```Int => List[Long]``` to be more exact ```Int => Long```.

```scala
    Analyzer.refine(stmt: TypedStatement): ?[TypedStatement]
```

## Phase 5: code generation


# Dialects
