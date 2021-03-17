Ilustris core has 3 basic classes, `BaseModel`, `BasePresenter` and `BaseBean`, each of them have their own contracts and all of them are abstracts. In that way, you can only use them to extend on new classes

### BaseModel usage
Base model is like your main crud class, here you will have all the necessary calls you want to make to firebase(query,fetchData, editData, saveData, and deleteData. 
And of course, all calls made on BaseModel are suspended, so don't worry if you're app gonna freeze when you're querying your data.

### BasePresenter usage
Base presenter is the gate between your model and your view(just like our old MVP 🧐), it basically handles all your returns from the model and retrieves them to the main thread.

### BaseView usage
Base view is your UI, here you decide what to do with all the data presenter has given to you.

### BaseBean usage
Base bean is your data class, it's like an json mapper, you have only to abstract all the data you want and write it on the class and obsviouly never forget that you need to give and id field to your data class.

### Implementing the classes
Ok, you got the idea of the ilustris system, but how you can start, without any example of its usage? So here is a little bit of its implementation on 
[Motiv](https://github.com/CaioProgramming/Motiv)

* Bean implementation:
> ` data class Quote(
        var quote: String = "",
        var author: String = "",
        var style: String = DEFAULT_STYLE_ID,
        val data: Date = Date(),
        var userID: String = "",
        var isReport: Boolean = false,
        var likes: ArrayList<String> = ArrayList(),
        override var id: String = "") : BaseBean(id) `

* View implementation:
> `
class QuotesListBinder(override val viewBind: QuoteRecyclerBinding, useInit: Boolean = true) : BaseView<Quote>() {

    override val presenter = QuotePresenter(this)
    private var quoteRecyclerAdapter: QuoteRecyclerAdapter? = null
    var showProfile: String? = null

    init {
        if (useInit) {
            initView()
        }
    }

    override fun initView() {
        presenter.loadData()
    }

    override fun showListData(list: List<Quote>) {
        if (list.isEmpty()) {
            setupRecyclerView(listOf(Quote.noResultsQuote()))
        } else {
            setupRecyclerView(list)
            viewBind.quotesrecyclerview.visible()
        }
    }
`
* Presenter implementation:
> `class QuotePresenter(override val view: BaseView<Quote>) : BasePresenter<Quote>() {

    override val model: QuoteModel = QuoteModel(this)

    fun loadFavorites(uid: String) {
        view.onLoading()
        GlobalScope.launch {
            model.getFavorites(uid)
        }
    }`
* Model implementation
 > ` class QuoteModel(presenter: BasePresenter<Quote>, override val path: String = "Quotes") : BaseModel<Quote>(presenter) {

    fun getFavorites(uid: String) {
        this.reference.whereArrayContains("likes", uid).addSnapshotListener(this)
    } `
