## Create a corpus

Create a new corpus;

```http request
POST /mycorpus/create
```
```
{
  "name": "tokens",
  "sets": [
    {
      "name": "tokens",
      "columns": [
        {
          "name": "token"
        }
...
}
```

insert some files;

```http request
POST /mycorpus/myfile.xml/insert
```
```tsv
token   pos sem
When	CS	Z5
it	PPH1	Z8
comes	VVZ	A4.1[i651.2.1
to	II	A4.1[i651.2.2
tropical	JJ	M7/B2-[i652.2.1
diseases	NN2	M7/B2-[i652.2.2
,	,	PUNC
future	JJ	T1.1.3
scientific	JJ	Y1
research	NN1	X2.4
...
```

finally save;

```http request
GET /mycorpus/save
```
