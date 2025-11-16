# Sequelize Migration Guide (Postgres)

This guide explains how to safely update your PostgreSQL database schema using **Sequelize CLI migrations** — without losing existing data.

---

## 🧩 1. One-time setup

If not already initialized:

```bash
npm install --save-dev sequelize-cli
npx sequelize-cli init
```

That will create these folders:

```
config/
migrations/
models/
seeders/
```

### Edit `config/config.json`

Replace it with your Railway (or local Postgres) connection info:

```json
{
  "development": {
    "username": "postgres",
    "password": "YOUR_PASSWORD",
    "database": "railway",
    "host": "YOUR_HOST",
    "port": 27615,
    "dialect": "postgres"
  }
}
```

Or (recommended):

```json
{
  "development": {
    "use_env_variable": "DATABASE_URL",
    "dialect": "postgres"
  }
}
```

Then export your env variable:

```bash
export DATABASE_URL="postgresql://user:pass@host:port/dbname"
```

---

## ⚙️ 2. Create a migration

To add a new field or table, generate a migration file:

```bash
npx sequelize-cli migration:generate --name add-email-to-user
```

This creates something like:

```
migrations/20251116123456-add-email-to-user.js
```

---

## 🧠 3. Edit the migration file

Example for adding a column:

```js
'use strict';

module.exports = {
  async up (queryInterface, Sequelize) {
    await queryInterface.addColumn('User', 'email', {
      type: Sequelize.STRING,
      allowNull: true
    });
  },

  async down (queryInterface, Sequelize) {
    await queryInterface.removeColumn('User', 'email');
  }
};
```

`up()` → runs when you apply the migration.
`down()` → runs when you undo it.

---

## 🚀 4. Run the migration

Apply it to the database:

```bash
npx sequelize-cli db:migrate
```

If you want to undo it:

```bash
npx sequelize-cli db:migrate:undo
```

To see which migrations ran:

```bash
npx sequelize-cli db:migrate:status
```

---

## 🧩 5. Update your model

After migrating, reflect the change in your model file, e.g.:

```js
email: {
  type: DataTypes.STRING,
  allowNull: true
}
```

Do **not** use `sequelize.sync()` anymore — migrations handle schema changes.

---

## 🔁 6. If something goes wrong

If a migration says it ran but didn’t actually change the DB:

1. Connect to your DB and check the tracking table:

   ```sql
   SELECT * FROM "SequelizeMeta";
   ```
2. Delete the record for the broken migration:

   ```sql
   DELETE FROM "SequelizeMeta" WHERE name = 'YOUR_MIGRATION_FILE.js';
   ```
3. Re-run it:

   ```bash
   npx sequelize-cli db:migrate
   ```

---

## ✅ Done

You’ve now:

* Applied DB schema changes safely
* Preserved existing data
* Stopped relying on `sync({ force/alter })`

Use this flow every time you modify models or database structure.
