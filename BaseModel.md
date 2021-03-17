# Model details
You've seen the idea of base model before, here its a list of functions it has already, so if you want to implement something new or even give an idea just check this section to see if it already has.
* ` fun addData(data: T, forcedID: String? = null)`_adds data to firestore, forcedID is used when you want to have a document with a specific ID._
* ` fun editData(data:T)` _update current data on firestore_
* ` fun deleteData(id: String)` _delete data on firestore_
* `fun query(query: String, field: String)` _query data on collection searching by its field_
* `fun getAllData()` _retrieve all data on firestore path_
* `fun getSingleData(id: String)` _retrieve a single document from collection_
## Obrigatory functions that has to be implemented in any class that extends BaseModel
* >  `val path: String` _this val is the collection name on your firestore(yes it can be dinamically created, but I don't recommend it)_
* >  ` fun deserializeDataSnapshot(dataSnapshot: DocumentSnapshot): T` _this is like a mapper firestore DocumentSnapshots, it's easy to do, you can see an example below_
* >  `fun deserializeDataSnapshot(dataSnapshot: QueryDocumentSnapshot): T` _this is like a mapper firestore QueryDocumentSnapshots, it's easy to do, you can see an example below_

### Deserialize snapshot example
`  override fun deserializeDataSnapshot(dataSnapshot: DocumentSnapshot): Quote {
        return dataSnapshot.toObject(Quote::class.java)!!.apply {
            id = dataSnapshot.id
        }
    }`