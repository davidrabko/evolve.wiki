# Basics

We store main liquibase changelog at `src/main/resources/db/changelog/main-changelog.xml`. From it we reference the current state of the db needed. `src/main/resources/db/changelog/data` contains the basic data that might be handy for development / testing. 

> [!NOTE]
> Production changelog will not reference any data (`diffType` must not include `data`)

## Development process

1. Starting a task we use the currently latest version of database. To find one orient by folders and changelog files names names - `db/changelog/%YYYY%/%MM%/%dd%-%id%-changelog.xml`. After providing the necessary changes to the db we generate a new changelog in the appropriate folder with the appropriate name - reference the format mentioned above.

Example: I am creating a changelog on 08/02/2024, I shall generate it at `db/changelog/2024/02/08-01-changelog.xml`. The %id% is a simple increment starting from `01`.

2. After the feature development is over and the approves are received we can reference the newly generated changelog in `main-changelog.xml` 


