# Set Up

To set up and migrate the database:

`bin/rails db:drop`

`bin/rails db:create`

`bin/rails db:migrate`

`bin/rails db:migrate RAILS_ENV=test`

# Dependencies

To avoid errors when deleting a record if that record has a foreign key attached, use the following syntax to delete both the parent record and linked child record:

```
class Post < ApplicationRecord
  belongs_to :user
  has_many :comments, dependent: :destroy
end
```