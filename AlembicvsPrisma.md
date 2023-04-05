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

````sh
alembic upgrade head
alembic downgrade base
````

# Prisma
pip install prisma

>Prisma Schema file

````py
generator client{

provider = "prisma-client-py"
}

datasource db {
provider = "postgresql"
url = env("DATABASE_URL")
}

mode User {
id Int @id @default(autoincorement())
name

}

````

# COmplex Queries

[VIEW] [MATERIALIZED VIEW]hich would serve as a table that does the hard SQL work from where an ORM can query the data easily. Then select or filter on it

# Querying

````py
import aynchio
from prisma import Prisma

async def main() -> NOne:
prisma = Prisma()
await prisma.connect()

user = await prisma.user.create(
data=("name": "SSS", "email": "ssddfs"},
)
users = await db.user.find_many()
users = await db.user.find_many(where=)...})


await prisma.disconnect()

if __name__ == "__main__":
asynchio.run(main(())

````
# More 

 https://www.prisma.io/docs

For Horses:

https://www.cockroachlabs.com/docs/stable/frequently-asked-questions.html

Greeaphical DB?

