<h1>Databases</h1>

<h5>MySQL</h5>

We use MySQL to store the data on our server that is inherently relational. The major relationships we're modeling are user *has permission on* projects, user *owns* projects, and project *contains* files.

![MySQL Schema][mysql]

***

<h5>CouchBase</h5>

We use CouchBase to store current version of a file and the incremental changes to that file as changes are added by the client. The couchbase's sub-document api allows us to do this without needed to mutate the entire document, which allows us to add changes with significantly less overhead.

A our CouchBase documents are stored with the FileID (from MySQL) as the key in the *documents* bucket. They look like:

//FIXME: edit the *change1* entry so it actually has a valid change
```
file1 = {
  "version": 3,
  "changes": [
    "change1",
    "change2",
    "change3"
  ]
}
```
where 'file1' is this FileID of this file.


[mysql]: https://raw.githubusercontent.com/wiki/CodeCollaborate/Server/Documentation/Images/MySQL Diagram.png "MySQL Schema"