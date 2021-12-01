Ilustris core has 3 basic classes, `BaseService`, `BaseViewModel` and `BaseBean`, each of them have their own contracts and all of them are abstracts. In that way, you can only use them to extend on new classes

## Service usage

First of all the BaseService implements a generic, so it can map the firebase data to your class, so whenever you going to extend from baseService you have to Define the Base Bean that the class will have, like:
`BaseService<T>` ➡️ IlustrisService : BaseService<AppDTO>()
Service class deals with all firebase simple functions, like save, edit, delete, query and can upload data to storage too(We're working to make possible to delete files too).
The service functions:
* ` fun addData(data: T, forcedID: String? = null)`_adds data to firestore, forcedID is used when you want to have a document with a specific ID._
* ` fun editData(data:T)` _update current data on firestore_
* ` fun deleteData(id: String)` _delete data on firestore_
* `fun query(query: String, field: String)` _query data on collection searching by its field_
* `fun getAllData()` _retrieve all data on firestore path_
* `fun getSingleData(id: String)` _retrieve a single document from collection

## Overrides to be implemented in any class that extends BaseService

* >  `val path: String` _this val is the collection name on your firestore(yes it can be dynamically created, but I don't recommend it)_
* >  ` fun deserializeDataSnapshot(dataSnapshot: DocumentSnapshot): T` _this is like a mapper firestore DocumentSnapshots, it's easy to do, you can see an example below_
* >  `fun deserializeDataSnapshot(dataSnapshot: QueryDocumentSnapshot): T` _this is like a mapper firestore QueryDocumentSnapshots, it's easy to do, you can see an example below_

### Deserialize snapshot example
`  override fun deserializeDataSnapshot(dataSnapshot: DocumentSnapshot): Quote {
        return dataSnapshot.toObject(Quote::class.java)!!.apply {
            id = dataSnapshot.id
        }
    }`

## ViewModel usage
First of all the BaseViewModel implements a generic, so it can map the firebase data to your class, so whenever you going to extend from baseViewModel you have to Define the Base Bean that the class will have, like:
`BaseViewModel<T>` ➡️ IlustrisViewModel : BaseViewModel<AppDTO>()

_important information: you will see that when you extends BaseViewModel, you will have to implement a class that extends service class(you can put it on constructor or implement directly on the class)_

The ViewModel follows the android modern patterns, uses liveData and sealed class that can be observed by any activity or fragment. To make easier to develop, the base class contains the CRUD functions to read, save, delete and update data. You can use it dispatching a view action like

`viewModel.dispatchViewAction(ViewModelBaseActions.SaveDataAction(viewModel.newAppDTO.apply {
                        this.appIcon = it.downloadUrl.toString()
                    }))`
The viewModel base actions that you can actually call are:

* object GetAllDataAction : ViewModelBaseActions()
* data class GetDataByIdAction(val id: String) : ViewModelBaseActions()
* data class UpdateDataAction(val data: BaseBean) : ViewModelBaseActions()
* data class DeleteDataAction(val id: String) : ViewModelBaseActions()
* data class UploadFileAction(val uri: String) : ViewModelBaseActions()
* data class SaveDataAction(val data: BaseBean) : ViewModelBaseActions()
* data class SavePreciseDataAction(val data: BaseBean, val forcedID: String) : ViewModelBaseActions()
* data class QueryDataAction(val field: String, val value: String) : ViewModelBaseActions()
* data class PreciseQueryDataAction(val field: String, val value: String) : ViewModelBaseActions() 

When you make any process on ViewModel, it will be processed in a coroutine functions and will update the view state after complete as you can see it:

` private fun updateViewState(viewModelBaseState: ViewModelBaseState) {
        viewModelState.postValue(viewModelBaseState)
    }`

ViewModel also handle errors and unexpected exceptions(it doesn't return detailed information but avoid you to crash your app)
`   private fun sendErrorState(dataException: DataException) {
        Log.e(javaClass.simpleName, "sendErrorState: $dataException")
        updateViewState(ViewModelBaseState.ErrorState(dataException))
    }`

## BaseBean usage
Base bean is your data class, it's like an json mapper, you have only to abstract all the data you want and write it on the class and obsviouly never forget that you need to give and id field to your data class.

### Implementing the classes
Ok, you got the idea of the ilustris system, but how you can start, without any example of its usage? So here is a little bit of its implementation on 
[Motiv](https://github.com/CaioProgramming/Ilustris/tree/master/app)

