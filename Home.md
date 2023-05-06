Welcome to the atlas wiki!

```mermaid
flowchart TB
    subgraph data
    datastore(postgis datastore)
    end

    subgraph endpoints
    querying(graphing and querying) --> datastore
    end

    subgraph external resources
    pc(planetary computer)
    end

    subgraph tile pipeline
    trig(scheduled trigger) --> ip
    ip(image search) --> pc
    ip --> tile(tiling pipeline)
    tile --> objdet(object detection)
    objdet --> datastore
    end

    
    
    
```