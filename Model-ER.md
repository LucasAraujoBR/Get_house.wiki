```plantuml

entity "clients" as clients {
    *id : uuid <<PK>>
    --
    *name : varchar(255)
    *type: varchar(255)
    *key: varchar(255)
    *secret: varchar(255)
    *email: varchar(255)
    *whatsapp: varchar(255)
    --
    *created_at : timestamp
    *updated_at : timestamp
    *deleted_at : timestamp
}

entity "interests" as interests{
    *id : uuid <<PK>>
    --
    *client_id : uuid <<FK>>
    *place: varchar(255)
    size: varchar(255)
    *value: varchar(255)
    *type: varchar(255)
    furnished: bool <<defalut=False>>
    pets: bool <<defalut=False>>
    pool: bool <<defalut=False>>
    morning_sun: bool <<defalut=False>>
    guarantor: bool <<defalut=False>>
    file: <<form.data>> #Only one
    --
    *created_at : timestamp
    *updated_at : timestamp
    *deleted_at : timestamp
}

```