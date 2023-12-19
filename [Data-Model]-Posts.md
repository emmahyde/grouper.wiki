# Models 

## `Post`
```ruby
belongs_to :user, dependent: :destroy
```

## `User`
```ruby
has_many :posts
```

# Table

## `Migrations`

| `Name`    | `Comment`                                  |
| --------- |:------------------------------------------ |
| **posts** | The statuses/posts belonging to the users. |

## `Indexes`
| `Columns` | `Ref Table` |
| --------- |:----------- |
| :user_id  | **users**   |

## `Foreign Keys`

| `Columns` | `Ref Table` |
| --------- |:----------- |
| :user_id  | **users**   |

## `Columns`

| `Name`      | `Type`   | `Nullable` |
| ----------- |:-------- |:---------- |
| :id         | integer  | `No`       |
| :user_id    | integer  | `No`       |
| :body       | string   | `No`       |
| :created_at | datetime | `No`       |
| :updated_at | datetime | `No`       |
