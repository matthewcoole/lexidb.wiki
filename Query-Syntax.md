# Query Syntax

## Basics and QBE expressions

The query syntax in lexiDB is based around QBE (Query by example). An example of a simple QBE object would be;
```json
{"token":"test"}
```
This would query for the string `test` in the `token` column.

Regular expressions can be used instead of string values;
```json
{"token":"test.*"}
```
This query would return results for all tokens that match the regex `test.*` i.e. test, tested, testing etc.

Additional columns can be queried within a QBE object, expressed as a comma-separated list of key-value pairs. For example, part of speech (POS) can be included ;
```json
{"token":"test.*","pos":"V.*"}
```
The above query would find all instances of tokens starting with `test` that are tagged with a POS beginning `V` (a verb form). All columns can be queried using regular expressions.

Note in a single QBE object all key-value pairs specified will be matched against in the query. LexiDB's QBE syntax is essentially javascript object notation (JSON).

## Sequences and token stream regular expressions

Sequences of tokens can be queries for by expressing a series of QBE objects;
```json
{"token":"test"}{"token":"for"}{"token":"a"}
```
This query would search for the sequence `test for a`. 

Within a series of QBE objects regular expression special characters may be used;
```json
{"token":"test"}{"token":"for"}?{"token":"a"}
```
Above the `?` after the second QBE object specifies that this token is optional and so the query would return results for `test for a` and `test a`.

## Regular expressions

LexiDB makes use of [dk.brics](https://www.brics.dk/automaton/doc/index.html) automata engine for regular expression matching both on string values within columns and token values on sequences. Any special regular expression characters not supported by this engine are not currently supported by lexiDB.

## Advanced usages

QBE objects can be back-referenced within a query. For example, the following query searches for the term `run` followed by a verb or a verb followed by the term `run`
```json
{"token":"run"}{"pos":"V.*"}|ba
```
In this case the first QBE object `{"token":"run"}` can be back-referenced using `a` and the second object `{"pos":"V.*"}` can be back-referecned using `b`. The same query could be written more verbosely as;
```json
{"token":"run"}{"pos":"V.*"}|{"pos":"V.*"}{"token":"run"}
```
_For effeciency it is always recommended using back-references to prevent additional index lookups._

## Examples
Search for the term `war` within 5 tokens of a word semantically tagged as emotion `E.*`;
```json
{"token":"war"}.{0,5}{"sem":"E.*"}|b.{0,5}a
```
_Here as `.{0,5}` is out of the context of a QBE object it means any token up to 5 times rather than any character._