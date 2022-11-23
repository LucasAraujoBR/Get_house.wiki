## Get House

```plantuml
@startuml
' hide the spot
hide circle
' avoid problems with angled crows feet
skinparam linetype ortho

entity "clients" as clients {
    *id : uuid <<PK>>
    --
    *swoogo_id: varchar(100)
    *name : varchar(255)
    *type: enum()
    *is_activate: bool<<default=True>>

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

```