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
```c++
ObiWanApplication::ObiWanApplication(int argc, char* argv[]): QGuiApplication (argc, argv), jobPresenter(*this) {
    this->deliveryManager = new JobsDeliveryManager(&jobPresenter);
}
```
*Es el constructor, crea una instancia de **JobPresenter** y una de **JobsDeliveryManager**, y a este último le pasa el **JobPresenter**. El **JobsDeliveryManager** no interactua directamente con **ObiWanApplication** sino a travez del **JobPresenter** ahi es donde se ve la separación de capas.*

```c++
void ObiWanApplication::new_cube(unsigned int cube_size) {
    this->setNewCubeSize(cube_size);
    this->newCubePrepare(cube_size);
}

void ObiWanApplication::new_cut(uint16_t cut_size) {
    this->setCutSize(cut_size);
    this->newCut(cut_size);
}

void ObiWanApplication::new_ack() {
    this->newAck();
}
```
*Estos metodos son los que se ejecutan para lanzar el evento a qml, los setxxx son simplemente setters de variable, de hecho ni hacen falta y los newxxx son los metodos que van a hacer el "emit" del evento correspondiente para que le llegue a qml.*
  
```c++
void JobManager::refreshJobs() {
    static_cast<ObiWanApplication*>(this)->getModel().select();
}
```
*Este metodo es el que hace el refresh de los datos de la planilla, cada vez que el **JobPresenter** sabe que cambío algo en los jobs, ejecuta este metodo para que la app refresque la planilla.*
**Nota:** Notar que este metodo es de **JobManager** o sea, es un metodo de **ObiWanApplication** que entiende **JobPresenter**.*

```c++
void JobManager::r2d2IsCutting(unsigned int cube_size) {
    cout << "Cortando cubo de " << cube_size << " milimetros" << endl;
    static_cast<ObiWanApplication*>(this)->new_cube(cube_size);
}

void JobManager::newCut(uint16_t cut_size){
    cout << "Nuevo Corte de " << cut_size << " milimetros" << endl;
    static_cast<ObiWanApplication*>(this)->new_cut(cut_size);
}

void JobManager::ack(){
    static_cast<ObiWanApplication*>(this)->new_ack();
}
```
*Son los metodos que ejecuta **JobPresenter** cuando se entera que **R2D2** mando los mensajes newCube, newCut y ack, son para el dibujito del cubo. Estos metodos solo llaman a otros metodos pero de **ObiWanApplication**, por eso se hace el casteo.*

```c++
void ObiWanApplication::newJob(QString name, unsigned int quantity, unsigned int size, int measure, int state, int priority, QDateTime date) {
    this->jobPresenter.createJob(name.toStdString(), quantity, size, Measure(measure), State(state), Priority(priority), date.toTime_t());
}
``` 
*Este metodo es el que se ejecuta desde **QML**, es el que se ejecuta cuando creas un nuevo Job desde el popup de creacion de jobs, fijense que lo unico que hace es agarrar los datos del formulario y los pasa a variables en C y se las pasa al **JobPresenter**, acá se ve como las acciones de la vista van a **ObiWanApplication** y esta se la pasa a **JobPresenter** para que modifique el model, en este caso agregar un nuevo Job a la base de datos.*