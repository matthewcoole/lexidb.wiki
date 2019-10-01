# Basic schema
Each corpus in lexiDB needs a schema to define the structure of the data that will be inserted into it. A schema is defined using JSON with the most basic of schemas looking like this;

```json
{
  "name": "tokens",
  "sets": [
    {
      "name": "tokens",
      "columns": [
        {
          "name": "token"
        }
      ]
    }
  ]
}
```

This schema defines a single column set `tokens` containing a single column `token` which will be part of the `tokens` family. Using this schema you can insert data as tsv files in the following form;

```
token
The
cat
sat
on
the
mat
```

Note the tsv file contains a header name matching the column name in the schema.

# Multiple column sets
Most likely your linguistic data will contain several levels of annotation. A typical example of this would be POS (part-of-speech) tags. Additional columns should always be added as a new column set in the schema;

```json
{
  "name": "tokens",
  "sets": [
    {
      "name": "tokens",
      "columns": [
        {
          "name": "token"
        }
      ]
    },{
      "name": "pos",
      "columns": [
        {
          "name": "pos"
        }
      ]
    }
  ]
}
```

The reason for creating multiple sets is that columns within the same set are stored as a whole value so you should only have 2 columns in the same set if you expect their values to almost always be linked e.g. a speaker name and a speaker ID would be good candidates for 2 columns in the same set.

# Run-length encoded column sets
Sometimes values in columns may be the same for many entries in a row. For example, the speaker may remain the same for several tokens in a row. Many other forms of metadata may find this useful as well. To indicate this in the schema and allow lexiDB to store this data more effeciently you can use `"rle": true`;

```json
{
  "name": "speaker",
  "rle": true,
  "columns": [
    {
      "name": "name"
    },
    {
      "name": "id"
    }
  ]
}
```

# Extracting metadata from xml
Often metadata such as the speaker, source etc may be stored in xml within the source document. When this is the case it can be a pain to pre-process the xml to place an additional column alongside storing the metadata. In instances such as this, a simple xpath expression can be used in the schema to tell lexiDB to extract and save some metadata alongside the other columns;
```json
{
  "name": "speaker",
  "rle": true,
  "columns": [
    {
      "name": "name"
      "xml": "speaker/@name"
    },
    {
      "name": "id"
      "xml": "speaker/@id"
    }
  ]
}
```
```
token                                  pos
<speaker name="Joe Bloggs" id="0001"/>
The
quick
brown
fox
jumps
over
...
```

# File pointer
The value of the file being stored can also be specified (so it can be used as part of the lookup). To do the file pointer is used `$file`;
```json
{
  "name": "file",
  "rle": true,
  "columns": [
    {
      "name": "$file"
    }
  ]
}
```

