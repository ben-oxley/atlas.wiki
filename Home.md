Welcome to the atlas wiki!

```mermaid
graph TB
    pc(planetary computer) --> ip(image search)
    ip --> tile(tiling pipeline)
    tile --> objdet(object detection)
    objdet --> datastore(postgis datastore)
    datastore --> querying(graphing and querying)
```