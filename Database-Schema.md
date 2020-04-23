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
* index on `brand, unique: true`
* index on `colorway, unique: true`
* index on `[:release date, :upper material, :main color, :designer, :silhouette, :technology, :category]`

###  ```listings```
| Column          | Data Type    | Details                   |
| --------------- |:------------:| -------------------------:|
| `id`             | integer      | not null, primary key     |
| `sneaker_id`      | integer      | not null, foreign key, indexed |
| `size`     | float         | not null                  |
| `price`    | integer        | not null       |
| `created_at`      | datetime     | not null                  |
| `updated_at`      | datetime     | not null                  |
* `sneaker_id` references sneakers
* index on `sneaker_id`, unique: true

###  ```shopping_cart```
| Column          | Data Type    | Details                   |
| --------------- |:------------:| -------------------------:|
| `id`             | integer      | not null, primary key     |
| `user_id`      | integer      | not null, foreign key, indexed |
| `listing_id`     | integer     | not null, foreign key, indexed |
| `created_at`      | datetime     | not null                  |
| `updated_at`      | datetime     | not null                  |
* `user_id` references users
* `sneaker_id` references sneakers
* index on `[:user_id, :listing_id], unique: true`

