###  ```users```

| Column           | Data Type    | Details                   |
| ---------------- |:------------:| -------------------------:|
| `id`             | integer      | not null, primary key     |
| `username`       | string       | not null, indexed, unique |
| `email`          | string       | not null, indexed, unique |
| `password_digest`| string       | not null                  |
| `session_token`  | string       | not null, indexed, unique |
| `created_at`     | datetime     | not null                  |
| `updated_at`     | datetime     | not null                  |
* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`


###  ```sneakers```
| Column          | Data Type    | Details                   |
| --------------- |:------------:| -------------------------:|
| `id`             | integer      | not null, primary key     |
| `name`            | string       | not null, indexed, unique |
| `description`     | text         | not null                  |
| `release date`    | date         | not null, indexed         |
| `sku`             | string       | not null, indexed, unique |
| `brand`           | string       | not null, indexed, unique |
| `upper material`  | string       | not null, indexed         |
| `main color`      | string       | not null, indexed         |
| `colorway`        | string       | not null, indexed, unique |
| `designer`        | string       | not null, indexed         |
| `silhouette`      | string       | not null, indexed         |
| `technology`      | string       | not null, indexed         |
| `category`        | string       | not null, indexed         |
| `created_at`      | datetime     | not null                  |
| `updated_at`      | datetime     | not null                  |
* index on `name, unique: true`
* index on `sku, unique: true`
* index on `sku, unique: true`

