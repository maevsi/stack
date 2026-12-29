# Sqitch major upgrade

A major release of `sqitch` consolidates its migrations into a clean set of base migrations.
Its plan no longer matches the change history recorded in a database deployed by the previous major, so a plain `sqitch deploy` aborts with `Cannot find change ... in sqitch.plan`.
The database therefore goes through a dump, upgrade and restore cycle, and the stack release that pins the new `sqitch` major is a major release itself.

The procedure below keeps the data in the same database instead of round-tripping it through a file.
The old schemas are renamed out of the way, the new major deploys fresh schemas next to them, and `sqitch-major-upgrade-<major>.sql` copies the data across, currently [`sqitch-major-upgrade-15.sql`](sqitch-major-upgrade-15.sql).
Its copy is generic, while the parts marked as specific to a major fix data the new rules reject and rebuild derived data, so the next major starts from a copy of the file with those parts replaced.
The copy takes only the columns both generations share, so a column the major dropped, or one that was applied by hand and never made it into a release, is reported and left behind instead of failing the restore.

## Before you start

The new stack release has to be tagged and pin the new `sqitch`, `postgraphile` and `vibetype` versions together, as the GraphQL API changes with the schema.
Production has to run the last release of the previous `sqitch` major first, as it fixes the rows that the new major's rules reject, like events without a time zone before `sqitch` 15.
Never deploy that release the usual way before following this procedure: its `sqitch` fails on the old database, and the new `vibetype` then runs against the old schema.
Plan for downtime: the application is unavailable from the first step until the last.

Rehearse on a copy of the production data first.
[`sqitch-major-upgrade-rehearse.sh`](sqitch-major-upgrade-rehearse.sh) runs the steps below on a throwaway database and fails when a row goes missing:

```sh
docs/sqitch-major-upgrade-rehearse.sh <old sqitch version> <new sqitch version> <latest postgres-backup dump>
```

When the release also moves to a new PostgreSQL major, as stack 23 does from 18 to 19, rehearse on the new image by naming it in `POSTGRES_IMAGE`, like `POSTGRES_IMAGE=ghcr.io/maevsi/postgres:2.0.0`.

It surfaces the constraint violations and the columns left behind before production sees them, including those caused by changes that were applied to the database by hand.

All commands run on the node carrying the `vibetype.storage=true` label.
This shorthand runs `psql` inside the database container as its superuser:

```sh
psql_vibetype() {
  sudo docker exec -i "$(sudo docker ps -q -f name=vibetype_postgres.1)" \
    sh -c 'psql -v ON_ERROR_STOP=1 -U "$(cat /run/secrets/postgres-user)" -d "$(cat /run/secrets/postgres-db)" "$@"' psql "$@"
}
```

## Procedure

1. Pause the UptimeRobot monitors, so the downtime raises no alerts, then stop every service that reads or writes the database, so nothing changes while the data moves:

   ```sh
   sudo docker service scale vibetype_vibetype=0 vibetype_postgraphile=0 vibetype_reccoom=0 vibetype_reccoom-consumer=0 vibetype_grafana=0 vibetype_debezium=0 vibetype_zammad-nginx=0 vibetype_zammad-railsserver=0 vibetype_zammad-scheduler=0 vibetype_zammad-websocket=0
   ```

   Skip the services of profiles that are not deployed.
   `grafana` and `zammad` keep their databases in the same cluster, which a switch of the PostgreSQL major in step 3 moves too.

2. Take a full backup and keep it outside the container until the upgrade is verified:

   ```sh
   sudo docker exec "$(sudo docker ps -q -f name=vibetype_postgres.1)" \
     sh -c 'pg_dump -Fc -U "$(cat /run/secrets/postgres-user)" "$(cat /run/secrets/postgres-db)"' > vibetype-before-upgrade.dump
   ```

   When the release moves to a new PostgreSQL major, the new major starts with an empty cluster, so instead dump every database of the cluster, including those of `grafana` and `zammad`, and the roles, which a database dump leaves out:

   ```sh
   C=$(sudo docker ps -q -f name=vibetype_postgres.1)
   sudo docker exec "$C" sh -c 'pg_dumpall --globals-only -U "$(cat /run/secrets/postgres-user)"' > postgres-globals.sql
   for db in $(sudo docker exec "$C" sh -c 'psql -U "$(cat /run/secrets/postgres-user)" -d postgres -Atc "SELECT datname FROM pg_database WHERE NOT datistemplate AND datname <> '\''postgres'\''"'); do
     sudo docker exec "$C" sh -c "pg_dump -Fc -U \"\$(cat /run/secrets/postgres-user)\" $db" > "postgres-$db.dump"
   done
   ```

3. Only when the release moves to a new PostgreSQL major, like 18 to 19 for stack 23, switch the database to it.
   A major only reads data directories of its own version, and the image keeps its data in `/var/lib/postgresql/<major>/docker` and refuses to start next to an older one, so the old directory is renamed instead of deleted:

   ```sh
   sudo docker service scale vibetype_postgres=0
   sudo docker run --rm -v vibetype_postgres-data:/var/lib/postgresql alpine \
     mv /var/lib/postgresql/18/docker /var/lib/postgresql/18/docker-before-19
   dargstack deploy -e production --major --services postgres
   ```

   This deploy already moves production to the new release, so later deploys of it leave out `--major`.
   Passed again, the flag makes `dargstack` look for the major after the new one, which does not exist yet, and fail.

   Once the new database answers, restore the roles, where only the superuser is reported as existing already, and then every database, where the one the image created on start is restored into and the others are created:

   ```sh
   C=$(sudo docker ps -q -f name=vibetype_postgres.1)
   sudo docker exec -i "$C" sh -c 'psql -q -U "$(cat /run/secrets/postgres-user)" -d postgres' < postgres-globals.sql
   main=$(sudo docker exec "$C" cat /run/secrets/postgres-db)
   for f in postgres-*.dump; do
     db=${f#postgres-}; db=${db%.dump}
     if [ "$db" = "$main" ]; then target="-d $db"; else target="--create -d postgres"; fi
     sudo docker exec -i "$C" sh -c "pg_restore --exit-on-error -U \"\$(cat /run/secrets/postgres-user)\" $target" < "$f" && echo "restored $db"
   done
   ```

   Since stack 23.1, `reccoom` keeps its data in the `reccoom` schema of the main database, which the new image supports with pgvector, instead of in its own `reccoom-postgres`.
   With the `recommendation` profile deployed, copy that schema and the version table of its migrations over, while `reccoom-postgres` still runs:

   ```sh
   R=$(sudo docker ps -q -f name=vibetype_reccoom-postgres.1)
   sudo docker exec "$R" sh -c 'pg_dump -Fc -n reccoom -t public.alembic_version -U "$(cat /run/secrets/postgres-user)" "$(cat /run/secrets/postgres-db)"' > reccoom.dump
   psql_vibetype -c 'CREATE EXTENSION IF NOT EXISTS vector'
   C=$(sudo docker ps -q -f name=vibetype_postgres.1)
   sudo docker exec -i "$C" sh -c 'pg_restore --exit-on-error --no-owner -U "$(cat /run/secrets/postgres-user)" -d "$(cat /run/secrets/postgres-db)"' < reccoom.dump && echo restored reccoom
   ```

   The full deploy in step 7 removes the `reccoom-postgres` service, while its `vibetype_reccoom-postgres-data` volume stays until step 8.

   The steps below then run on the new major, while the old directories stay as they were for a rollback.

4. Move the old schemas and the sqitch registry out of the way:

   ```sh
   psql_vibetype <<'EOF'
   ALTER SCHEMA vibetype RENAME TO vibetype_old;
   ALTER SCHEMA vibetype_private RENAME TO vibetype_private_old;
   ALTER SCHEMA sqitch RENAME TO sqitch_old;
   EOF
   ```

   Also drop Debezium's replication slot and publication, which still point at the renamed tables:

   ```sh
   psql_vibetype -c "SELECT pg_drop_replication_slot(slot_name) FROM pg_replication_slots WHERE slot_name = 'debezium'" -c 'DROP PUBLICATION IF EXISTS dbz_publication'
   ```

   A database restored in step 3 has no replication slot, as a dump does not carry slots, but it has the publication, which the dump does carry.
   The new `sqitch` recreates the publication in step 5 and Debezium the slot on its next start.
   As its `snapshot.mode` is `when_needed`, Debezium then publishes a fresh snapshot of the captured tables, which `reccoom` processes like any other event change.

5. Deploy only the `sqitch` service of the new release, which creates the new schemas, roles and registry:

   ```sh
   dargstack deploy -e production --major --services sqitch
   sudo docker service logs --follow vibetype_sqitch
   ```

   After a switch of the PostgreSQL major in step 3, which already passed `--major`, leave the flag out here.
   Wait until it logs its last change as `ok`.
   Roles and extensions survive the rename, and the new major only creates them when absent.

6. Copy the data:

   ```sh
   psql_vibetype < docs/sqitch-major-upgrade-15.sql
   ```

   It prints one line per table with the number of rows copied and the columns left behind, and lists tables the major removed.
   Everything happens in one transaction, so an error leaves the new schemas empty.
   A row that violates a constraint the major introduced aborts the copy and names the table and value.
   Fix that row in the `_old` schema, then run the script again.

   `sqitch` 15 copies every column of `sqitch` 14 unchanged and reports nothing as left behind.
   Its new rule, that every event names a time zone, holds for every row since `sqitch` 14.4 filled the column.

7. Deploy the full release, which scales the stopped services back up against the new schema:

   ```sh
   dargstack deploy -e production
   ```

   It leaves out `--major`, as step 3 or 5 already deployed the new release with it.
   `postgraphile` reloads its GraphQL schema when the database schema changes, so it needs no restart, even when it was not stopped.
   Resume the UptimeRobot monitors once the application answers again.

8. Once the application works, drop the old generation:

   ```sh
   psql_vibetype -c 'DROP SCHEMA vibetype_old, vibetype_private_old, sqitch_old CASCADE'
   ```

   After a switch of the PostgreSQL major in step 3, also remove the old data directory:

   ```sh
   sudo docker run --rm -v vibetype_postgres-data:/var/lib/postgresql alpine rm -rf /var/lib/postgresql/18
   ```

   Once `reccoom` works on the main database, also remove the volume of its former database:

   ```sh
   sudo docker volume rm vibetype_reccoom-postgres-data
   ```

## Rolling back

Until step 8, the old data is untouched in the `_old` schemas.
Drop the new schemas and the new registry, rename the `_old` schemas back, and deploy the previous stack release:

```sh
psql_vibetype <<'EOF'
DROP SCHEMA vibetype, vibetype_private, sqitch CASCADE;
ALTER SCHEMA vibetype_old RENAME TO vibetype;
ALTER SCHEMA vibetype_private_old RENAME TO vibetype_private;
ALTER SCHEMA sqitch_old RENAME TO sqitch;
EOF
dargstack deploy -e production --tag <previous release>
```

After step 8, restore the dump from step 2 with `pg_restore --clean`.

After a switch of the PostgreSQL major in step 3, the old directory still holds the database as it was before the upgrade, with its schemas never renamed.
Until it is removed in step 8, stop the database, rename the directory back and deploy the previous stack release instead:

```sh
sudo docker service scale vibetype_postgres=0
sudo docker run --rm -v vibetype_postgres-data:/var/lib/postgresql alpine \
  mv /var/lib/postgresql/18/docker-before-19 /var/lib/postgresql/18/docker
dargstack deploy -e production --tag <previous release>
```

The previous release brings back `reccoom-postgres` with its data untouched.

## Derived data

The copy runs with triggers disabled, so metadata timestamps, audit logs and notifications are not touched.
Data that triggers derive, like the event search vectors, is rebuilt at the end of the script by firing only the trigger that writes it.
Each major's script names the triggers to fire for its own schema.
