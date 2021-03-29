Welcome to the Ilustris wiki!

Ilustris is based on mvp architecture, basically, it uses mvp + databind(I recommend creating a binder(class that extends from BaseView<T>) for any view that requires a specific model).

To use it you need to:
1. Have an firebase
2. Import the basic firebase libraries required to use firestore(**only use api if you're using a multi module project and require the library in all app**)
> * `api platform('com.google.firebase:firebase-bom:25.12.0')`
> * `api 'com.google.firebase:firebase-core:18.0.2'`
> * `api 'com.google.firebase:firebase-firestore-ktx'`
> * `api 'com.google.firebase:firebase-auth:20.0.3'`
3. Implement Ilustris core library
` api 'com.github.CaioProgramming.Ilustris:core:1.3.3'`
Now you're ready to go and develop.

