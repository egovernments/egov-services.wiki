### Sql migration folder structure

1) DDL statements should be present in
db/migration/ddl folder
2) Seed data (http://www.sixarm.com/about/seed-data.html) that is environment agnostic should 
be present in db/migration/seed folder
3) Environment specific seed data should be present in the corresponding environment folder e.g
  db/migration/qa, db/migration/dev.
  