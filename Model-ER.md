```plantuml
entity "clients" as clients {
    *id : uuid <<PK>>
    --
    interest_id : uuid <<FK>>
    *name : varchar(255)
    *type: varchar(255)
    --
    *created_at : timestamp
    *updated_at : timestamp
    *deleted_at : timestamp
}

entity "credentials" as credentials{
    *id : uuid <<PK>>
    --
    *key: varchar(255)
    *secret: varchar(255)
    --
    *created_at : timestamp
    *updated_at : timestamp
    *deleted_at : timestamp
}
entity "interests" as interests{
    *id : uuid <<PK>>
    --
    client_id : uuid <<FK>>
    *bedroom: int
    *living room: int
    *price: int
    --
    *created_at : timestamp
    *updated_at : timestamp
    *deleted_at : timestamp
}
entity "property" as property{
    *id : uuid <<PK>>
    --
    *bedroom: int
    *living room: int
    *price: int
    --
    *created_at : timestamp
    *updated_at : timestamp
    *deleted_at : timestamp
}

```