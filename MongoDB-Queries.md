MONGODB COMMANDS
----------------
Db client(Mongo Shell or compass) <------->DB server(MongoDb community server)

C:// data/db

1. Create Database
        > use database-name
2. Check all databases
        > show databases (or) show dbs

3. Create collections in database
        > db.createCollection("name-of-collection")

4. To get all collections of cy=uuerent database
        > show collections

MONGODB CRUD
------------
3. Insert Documents in collection
        > db.collection-name.insertOne(document)
        > db.collection-name.insertMany([doc,doc,....])

4. Read document
        > db.collection-name.findOne()
        > db.collection-name.find()

        $and      {$and:[cond1,cond2]}
        $or       {$or: [cond1,cond2]}

5. Update document
        >d.coll.updateOne(condition,update)
        >db.coll.updateMany(condition,update)

6. Delete document(s)
        >deleteOne(condition)
        >deleteMany(condition)