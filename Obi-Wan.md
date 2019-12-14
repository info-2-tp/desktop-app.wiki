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
*Estos 3 son los eventos que van a llegar a qml desde la app, son para el dibujito del cubo, en el codigo c++ se ejecuta escribiendo `this->newCubePrepare(300);` por ejemplo para mandar el evento de que hay un nuevo cubo de 300mm*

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

# main.qml
Es la vista de la app, acá se define (declarativamente) como se va a dibujar todo, ademas puede ejecutar funciones en codigo qml (parecido a javascript).
  
```qml
function prepareCube(cubeSize) {
        if (mainWindow.r2d2) mainWindow.r2d2.destroy();
        mainWindow.r2d2 = Qt.createQmlObject('R2d2 {
        id: r2d2
        anchors.centerIn: parent
        title: "R2D2"
        modal: true
        closePolicy: "CloseOnEscape"
        }', mainWindow, 'lastObject');
        mainWindow.r2d2.open();
        mainWindow.r2d2.cube_size = cubeSize;
    }

    function showNewCut(cutSize) {
        mainWindow.r2d2.newCut(cutSize);
    }

    function ack() {
        mainWindow.r2d2.ack();
        setTimeout(destroyR2d2, 3000);
    }

    function destroyR2d2() {
        mainWindow.r2d2.destroy();
        mainWindow.r2d2 = null;
    }
```
*Son funciones de qml, en este caso son dunciones relacionadas con el cubo*

```qml
Connections {
        target: app
        onNewCubePrepare: {
            prepareCube(cubeSize)
        }
    }

    Connections {
        target: app
        onNewCut: {
            showNewCut(cutSize)
        }
    }

    Connections {
        target: app
        onNewAck: {
            ack()
        }
    }
```
*Acá se declaran los eventos que estaban en el codigo c++.
* **target:** Es quien lanza (o de donde viene) el evento, en este caso viene de app (app es lo que le pasamos en el main.cpp, es **ObiWanApplication**)
* **onNewxxx:** es el evento, esto se relaciona con con c++ por convención, o sea se sabe que evento es por el nombre, con "on" como prefijo, por ejemplo, onNewAck es el evento newAck que está definido en signals: del obiwanapplication.h*.

Por ultimo lo que está entre {} es el codigo que se va a ejecutar en ese evento, en el ejemplo de onNewAck se va a llamar a la funcion "ack()" declarada mas arriba.

# El resto de los QML
Nada, fijense, jajaja son mas triviales y el nombre dice que son.

# JobPresenter
Bueno, ya lo habia explicado anteriormente, es el enlace entre el modelo y la vista, este se comunica con la capa del modelo para hacer las tareas y con la capa de la vista para avisar de cambios.
Tiene varios colaboradores, para la comunicación con la base de datos se comunica con **JobRepository**, para la comunicación con R2D2 se comunica con **JobDeliveryManager** y para la comunicación con la vista se comunica con **JobManager** (ObiWanApplication).

```c++
void JobPresenter::r2d2Working(unsigned int cube_size) {
    this->manager->r2d2IsCutting(cube_size);
}

void JobPresenter::cut(uint16_t cut_size) {
    this->manager->newCut(cut_size);
}
```
*Estos metodos los ejecuta **JobDeliveryManager** y lo que hacen es decirle a **JobManager**(ObiWanApplication) que r2d2 mando el mensaje de nuevo cubo o nuevo corte (esto es para el dibujito del cubo).*

```c++
void JobPresenter::adjustJobs(uint32_t height, uint32_t remainder, QList<Job> &jobs) {
    for (int i = 0; i < jobs.length(); i++) {
        Job job = jobs.at(i);
        if (job.getHeightInMillis() == height && job.getRemaining_quantity() >= remainder) {
            updateJobWithNewReserved(job, job.getReserved() + remainder, jobs);
            return;
        }
    }
}

void JobPresenter::updateJobWithNewReserved(Job &job, uint32_t reserved, QList<Job> &jobs) {
    Job newJob = Job(job.getId(), job.getName(), job.getHeight(), job.getQuantity(), job.getDate(), job.getRemaining_quantity(), reserved, job.getMeasure(), IN_PROGRESS, job.getPriority());
    if (newJob.getReserved() == newJob.getRemaining_quantity()) {
        jobs.pop_front();
    } else {
        jobs.replace(jobs.indexOf(job), newJob);
    }

    repo.update(newJob);
}
```
*Estos metodos se ejecutan una vez que se envían a r2d2 los cortes que tiene que hacer, los jobs se ponen en un estado de reserva, porque se supone que se está haciendo el corte, pero todavia r2d2 no mandó el ack.*

```c++
bool JobPresenter::buildRoutine(routine_source_t source, QList<Job> &jobs, routine_source_t *remaining, routine_t *routine) {
    if (jobs.isEmpty()) {
        return false;
    }
    Job job = jobs.first();
    unsigned int cuts = min(job.getAvailable_quantity(), getCuts(source, job.getHeightInMillis()));
    if (cuts == 0) {
        jobs.pop_front();
        return buildRoutine(source, jobs, remaining, routine);
    }
    updateJobWithNewReserved(job, job.getReserved() + cuts, jobs);

    routine->cant = routineCants(cuts, source.block_count);
    routine->height = job.getHeightInMillis();

    uint32_t remainder = routine->cant*source.block_count - cuts;

    if (remainder) {
        adjustJobs(routine->height, remainder, jobs);
    }
    remaining->block_height-= routine->cant*routine->height;
    if (remaining->block_height == 0) routine->cant--;
    return true;
}
```
*Este metodo es el que calcula las rutinas (los cortes) en base a los cubos y tamaños, es el que hace toda la logica de seleccionar los cortes.*

```c++
Job* JobPresenter::createJob(string name,unsigned int quantity,unsigned int size, Measure measure, State state, Priority priority, time_t date) {
    Job* job = new Job(name, size, quantity, date, measure, state, priority);
    *job = repo.save(*job);
    manager->refreshJobs();
    return job;
}
```
*Este metodo crea un nuevo Job y lo guarda en la base de datos, en este caso usa **JobRepository** para persistir en la db. Tambien le dice a **JobManager** que refresque la pantalla porque hubo un cambio en el modelo*

```c++
void JobPresenter::revertOldRoutines() {
    repo.revertInProgress();
    manager->refreshJobs();
}
```
*Este metodo vuelve a poner en listos los jobs que estaban reservados porque se estában cortando, esto pasa cuando se manda un nuevo cubo, pero todavia no se recibio el ack del anterior, se supone que nunca se realizaron los cortes.*

```c++
QList<routine_t> JobPresenter::getRoutine(routine_source_t source) {
    QList<routine_t> routines = QList<routine_t>();
    routine_source_t remaining;
    remaining.block_count = source.block_count;
    remaining.block_height = source.block_height;
    cout << "get routine for " << +source.block_count << " bloques, de " << source.block_height << " milimetros" << endl;
    QList<Job> jobs = repo.findPriorizedWithState(READY);
    bool shouldContinue = true;
    while(shouldContinue && !jobs.isEmpty()) {
        routine_t routine;
        shouldContinue = buildRoutine(remaining, jobs, &remaining, &routine);
        if (shouldContinue) {
            routines.append(routine);
            cout << "routine: " << +routine.cant << " vueltas de tamaño " << routine.height << " milimetros" << endl;
        }
    }
    manager->refreshJobs();
    return routines;
}
```
*Este metodo se ejecuta cuando r2d2 pide cortes, busca en la base de datos priorizando por prioridad y fecha y ejecuta el metodo **buildRoutine** para que arme las rutinas*

```c++
void JobPresenter::successInProgressJobs() {
    QList<Job> jobs = repo.getInProgressJobs();
    while(!jobs.isEmpty()) {
        Job job = jobs.takeFirst();
        uint32_t remaining = job.getRemaining_quantity() - job.getReserved();
        State state = remaining ? READY : COMPLETED;
        Job newJob = Job(job.getId(), job.getName(), job.getHeight(), job.getQuantity(), job.getDate(), remaining, 0, job.getMeasure(), state, job.getPriority());
        repo.update(newJob);
    }
    manager->refreshJobs();
    manager->ack();
}
```
*Este metodo se ejecuta cuando r2d2 manda el ack, actualiza los jobs que se ejecutaron y manda el ack a **JobManager** para que el dibujo del cubo se actualice.*

# JobDeliveryManager
Este objeto es el que se encarga de informarle al **JobPresenter** todo lo que está pasando con R2D2.
Lo hace comunicandose con el Thread que está escuchando en el puerto serial.
Lo que hace es recibir eventos del Thread y comunicarle a **JobPresenter** Ademas se encarga de la orquestación de los mensajes de R2D2, o sea cuando recibe un header, sabe que viene despues y prepara los listeners para que escuchen determinado evento.

```c++
routine_t* buildRoutines(QList<routine_t> routineList) {
    routine_t* routines = static_cast<routine_t*>(calloc(routineList.length(), sizeof (routine_t)));
    for (int i = 0; i < routineList.size(); i++) {
        routines[i] = routineList.at(i);
    }
    return routines;
}
```
*Este metodo lo unico que hace es recibir la lista de rutinas y transformarla en la estructura de datos que conoce r2d2 `routine_t`.*

```c++
JobsDeliveryManager::JobsDeliveryManager(JobPresenter* jobPresenter)
{
    this->jobPresenter = jobPresenter;
    this->usbListener = new UsbHandler();
    this->waitMessageHeader();
}
```
*Es el constructor, recibe el **JobPResenter** e instancia el **UsbHandler** (es el Thread que está escuchando en el puerto serial). Por último se queda escuchando eventos que lanza **UsbHandler** cuando hay un nuevo header*

```c++
void JobsDeliveryManager::waitMessageHeader() {
    this->currentConnection = QObject::connect(this->usbListener, SIGNAL(newMessage()), this, SLOT(newMessageHeader()), Qt::QueuedConnection);
    this->usbListener->listen(&header, sizeof (message_header_t));
}

void JobsDeliveryManager::waitRoutineSource() {
    this->currentConnection = QObject::connect(this->usbListener, SIGNAL(newMessage()), this, SLOT(newRoutineRequest()), Qt::QueuedConnection);
    this->usbListener->listen(&routine_source, sizeof (routine_source_t));
}

void JobsDeliveryManager::waitCut() {
    this->currentConnection = QObject::connect(this->usbListener, SIGNAL(newMessage()), this, SLOT(newCut()), Qt::QueuedConnection);
    this->usbListener->listen(&cut_size, sizeof (cut_size));
}
```
*Los métodos waitxxx se quedan escuchando los mensajes que vienen de r2d2 gracias al **UsbHandler**, el metodo connect dice que cuando se ejecute el metodo **newMessage** de **UsbHandler** que se ejecute tambien el metodo **newRoutineRequest** (o el que sea) de "this", finalmente con `this->usbListener->listen` le dice al **UsbHandler** que lo que escuche lo ponga en variable que le pasamos.*

```c++
void JobsDeliveryManager::newMessageHeader() {
    QObject::disconnect(this->currentConnection);
    cout << "Header -> tipo: " << +header.type << " tamaño: " << header.size << endl;
    if (ROUTINE_SOURCE_MESSAGE == header.type) this->waitRoutineSource();
    if (ACK == header.type) this->ack();
    if (PING == header.type) this->pong();
    if (CUT_MESSAGE == header.type) this->waitCut();
}
```
*Este método es el que se ejecuta cuando llega el header, evalua el tipo y ejecuta lo que tenga que hacer, en los casos en los que seguido del header llegan datos, se ejecuta el waitxxx, en los caso en los que no se espera nada, como son los casos de ping y ack solo ejecuta el metodo correspondiente.*

```c++
void JobsDeliveryManager::newRoutineRequest() {
    QObject::disconnect(this->currentConnection);
    cout << "Bloques: " << +routine_source.block_count << " tamaño: " << routine_source.block_height << endl;
    this->jobPresenter->r2d2Working(routine_source.block_height);
    revertOldRoutines();
    QList<routine_t> routineList = this->jobPresenter->getRoutine(routine_source);
    routine_t* routines = buildRoutines(routineList);
    message_header_t header;
    header.type = ROUTINE_MESSAGE;
    header.size = sizeof(routine_t)*static_cast<uint16_t>(routineList.length());
    this->usbListener->send(&header, sizeof (header));
    this->usbListener->send(routines, header.size);
    free(routines);
    this->waitMessageHeader();
}
```
*Es el que le dice a **JobPresenter** que arme las rutinas para mandar a r2d2, tambien le dice que tiene que actualizar el cubo, por ultimo manda la rutina a r2d2 en `    this->usbListener->send(&header, sizeof (header));
    this->usbListener->send(routines, header.size);` y luego se queda esperando el siguiente header con `    this->waitMessageHeader();`*

```c++
oid JobsDeliveryManager::newCut() {
    QObject::disconnect(this->currentConnection);
    this->jobPresenter->cut(cut_size);
    this->waitMessageHeader();
}

void JobsDeliveryManager::ack() {
    cout << "Recibiendo ACK" << endl;
    this->jobPresenter->successInProgressJobs();
    this->waitMessageHeader();
}

void JobsDeliveryManager::pong() {
    cout << "Recibiendo PING" << endl;
    message_header_t header;
    header.type = PONG;
    header.size = 0;
    this->usbListener->send(&header, sizeof (header));
    this->waitMessageHeader();
}
```
*Son los que atienden los correspondientes mensajes*

# UsbHandler
Es un Thread que se queda escuchando en el puerto serial usando **QSerialPort**

```c++
signals:
    void newMessage();
```
*Esa es la señal (evento) que se envía cuando se llena el buffer que le pasan en "listen"*

```c++
void UsbHandler::configure() {
    QSettings settings(CONFIG_FILE, QSettings::IniFormat);
    serialPort.setPortName(settings.value(SERIAL_PORT_NAME).toString());
    serialPort.setBaudRate(settings.value(BAUD_RATE_NAME).toInt());
    if (!serialPort.open(QIODevice::ReadWrite)) {
            cout << QObject::tr("Failed to open, error: %1").arg(serialPort.error()).toStdString() << endl;
    }
}
```
*Es el que lee el archivo de configuración y configura el **QSerialPort***

```g++
void UsbHandler::listen(void *buffer, uint16_t size) {
    this->buffer = buffer;
    this->size = size;
    this->loading = true;
}
```
*Al llamar a este metodo se settean las variables para que empiece a leer del Serial*

```c++
void UsbHandler::send(void *buffer, uint16_t size) {
    serialPort.write(static_cast<char*>(buffer), size);
}
```
*Envía el mensaje a r2d2*

```c++
void UsbHandler::run() {
    while(ALLWAYS) {
        if (loading) read();
    }
}
```
*Basicamente es el while infinito que está constantemente leyendo el siguiente byte del Serial.*

```c++
void UsbHandler::read() {
    qint64 readedBytes = serialPort.read(static_cast<char*>(buffer), size);
    while (readedBytes < size) {
        serialPort.waitForReadyRead();
        readedBytes+= serialPort.read(static_cast<char*>(buffer) + readedBytes, size - readedBytes);
    }
    loading = false;
    newMessage();
}
```
*Lee el siguiente byte y lo va guardando en el buffer, si termina de leer lanza el evento **newMessage**.*

```c++
UsbHandler::~UsbHandler() {
    if (this->isRunning()) {
        this->quit();
        this->wait();
    }
}
```
*En el destructor stopea el thread y lo apaga.*

# JobRepository
Ble, los nombres de los metodos lo dicen, insert, update, etc...
Cada uno hace un insert, update, etc en la base de datos.

# sqliteconnection
Tiene un metodo solo, se ejecuta para crear la base de datos.

```c++
db->setDatabaseName(QCoreApplication::applicationDirPath() + "/obi-wan-sqlite_v0_3.db");
``` 
*Instancia la base de datos, pasandole el nombre del archivo.*

```c++
QSqlQuery query;
    query.exec("create table job (id integer primary key,"
               "name text,"
               "height integer,"
               "measure integer,"
               "quantity integer,"
               "state integer,"
               "remaining_quantity integer,"
               "reserved_quantity integer,"
               "date integer,"
               "priority integer)");
```
*Si no existe la tabla, la crea.*
