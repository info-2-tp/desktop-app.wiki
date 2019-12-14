# main.cpp
Es el main de la app, Instancia la app y la base de datos, le pasa esta ultima a la app y bindea la app con la interface grafica (los qml).

```c++
ObiWanApplication app(argc, argv);
```
*Instancia la app*

```c++
QSqlDatabase db = QSqlDatabase::addDatabase("QSQLITE");
    if (!createConnection(&db)) return 1;
    QSqlTableModel model(&app, db);
    model.setTable("job");
```
*Crea la base de datos Sqlite y la inicializa, la funcion createConnection(&db) es nuestra, la explico en otro apartado, pero basicamente levanta la base de datos de un archivo y si no existe ejecuta las sentencias SQL para crear las tablas (en nuestro caso es una sola* 

```c++
QQmlApplicationEngine engine;
    const QUrl url(QStringLiteral("qrc:/main.qml"));
    QObject::connect(&engine, &QQmlApplicationEngine::objectCreated,
                     &app, [url](QObject *obj, const QUrl &objUrl) {
        if (!obj && url == objUrl)
            QCoreApplication::exit(-1);
    }, Qt::QueuedConnection);
```
*Esta magia es de libro, basicamente lo que te dice es que asocia tu app "ObiWanApplication" con la vista "qml"*

```c++
engine.rootContext()->setContextProperty("app", &app);
engine.rootContext()->setContextProperty("jobs_model", &model);
```
*Esta parte son atributos que se le pasa a la vista, en nuestro caso la app (para que pueda comunicarse con el codigo c++ y el model, que es la lista de jobs*

```c++
engine.load(url);
```
*Levanta la vista, tambien es de libro*

```c++
app.exec();
app.terminate();
```
*Ejecuta el while principal (basicamente le da run a la app) y la ultima es nuestra seria el destructor*

# ObiWanApplication
Es la aplicación en si (main.cpp es solo para inicializarla).
Esta tiene un colaborador (se le dice colaborador a los objetos que recibe con los que va a trabajar).
* **ObiWanApplication:** se para del lado de la vista, todo evento en la vista lo captura **ObiWanApplication** y se lo pasa al **JobPresenter** para que haga lo que tenga que hacer.
A su vez, modifica la vesta dependiendo de lo que le diga el **JobPresenter**.

* **JobPresenter:** Se para del lado del modelo, todo cambio en el modelo lo agarra el presenter y se lo envía a **ObiWanApplication** para que haga los cambio de la vista.
A su vez, modifica el modelo dependiendo de lo que le diga **ObiWanApplication**.
