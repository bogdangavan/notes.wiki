-large scale SQL that offers many of the features of a relational database with many of the scaling properties of a non relational database
- strongly consistent queries
- dynamic resizing and shuffling of data chunks -> prepared for all type of disasters
- cloud spanner instance(CSI) = infrastructural container that holds a bunch of databases

CSI has two aspects:
1. data-oriented aspect
2. infrastructural aspect - instances are automatically replicated

For accessing a table from database: getInstance().getDatabase().getTable().