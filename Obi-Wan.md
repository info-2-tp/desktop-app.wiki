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

## obiwanapplication.h
Si se fijan ObiWanApplication extiende de QGuiApplication y de JobManager.
* **QGuiApplication** tiene todas las funcionalidades de QT para aplicaciones graficas a su vez hereda de QObject que es la clase mas basica integrada con QT (todo QObject puede representarse y comunicarse con el modelo QML)
* **JobManager** es la interfaz con la que se comunica el **JobPresenter**, el JobPresenter no sabe nada de QT ni de aplicacion, pero si conoce los metodos de **JobManager**

```c++
Q_OBJECT
    Q_PROPERTY(int cubeSize READ getNewCubeSize WRITE setNewCubeSize NOTIFY newCubePrepare)
    Q_PROPERTY(int cutSize READ getCutSize WRITE setCutSize NOTIFY newCut)
    Q_PROPERTY(void newAck NOTIFY newAck)
```
*Estos son metadatos de QT (no es de c++) nos sirve para comunicar el código c++ con la interface grafica en qml, se puede ver como eventos que se envían desde c++ que recibe el qml*

```c++
signals:
    void newCubePrepare(int cubeSize);
    void newCut(int cutSize);
    void newAck();
```
*Estos 3 son los eventos que van a llegar a qml desde la app, son para el dibujito del cubo, en el codigo c++ se ejecuta escribiendo `emit newCubePrepare(300);` por ejemplo para mandar el evento de que hay un nuevo cubo de 300mm*

```c++
public slots:
    void newJob(QString name, unsigned int quantity, unsigned int size, int measure, int state, int priority, QDateTime date);
    QSqlTableModel& getModel();
```
*Esto es parecido a signals pero al revez, o sea son metodos en c++ que se ejecutan desde qml*

## obiwanapplication.cpp
