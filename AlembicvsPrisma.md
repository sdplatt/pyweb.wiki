Example of a new col to table migration

````py

from alembic import op
import sqlalchemy as sa

def upgrade():
    op.add_column("users", sa.Column("phone_number"), sa.String))

def downgrade():
    op.drop_column("users", "phoneP_number")

```
# You will also need to have a .ini configuration file and a env.py script,

```sh
alembic upgrade head
alembic downgrade base
````
