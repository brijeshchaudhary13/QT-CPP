Complete Qt & QML Interview Questions and Answers

This is a comprehensive Qt / Qt C++ / Qt Quick / QML interview preparation guide, covering beginner, intermediate, advanced, and experienced-developer topics.

It is useful for:

- Qt C++ Developer interviews
- QML Developer interviews
- Qt Quick / UI Developer interviews
- Embedded Linux Qt Developer interviews
- Automotive Qt/QML Developer interviews
- Senior Qt Software Engineer interviews

The questions are organized by topic, with answers and code examples so you can prepare for technical rounds.

1. Qt fundamentals – Basic interview questions

1. What is Qt?

Qt is a cross-platform application development framework used to develop desktop, embedded, mobile, and industrial applications.

It provides:

- GUI development
- Signal and slot communication
- Event handling
- Multithreading
- Networking
- File handling
- Database connectivity
- Multimedia
- QML and Qt Quick

2. What is the difference between Qt and C++?

- C++ is a general-purpose programming language.
- Qt is a framework built primarily using C++.
- Qt provides additional classes, libraries, tools, and features.
- Qt uses the Meta-Object Compiler (MOC) to provide additional runtime functionality.

3. What is QObject?

QObject is the base class for most Qt objects.

It provides:

- Signals and slots
- Object ownership
- Event handling
- Dynamic properties
- Runtime type information
- Object hierarchies

4. What is Q_OBJECT?

Q_OBJECT is a macro placed inside a QObject-derived class.

It enables:

- Signals and slots
- Meta-object information
- Runtime introspection
- Properties
- Dynamic invocation

Example:

cpp

class MyClass : public QObject
{
    Q_OBJECT

public:
    explicit MyClass(QObject *parent = nullptr);

signals:
    void dataChanged();

public slots:
    void updateData();
};

5. What is MOC in Qt?

MOC stands for Meta-Object Compiler.

It processes classes containing Qt meta-object declarations, such as Q_OBJECT, and generates additional C++ code required for Qt's meta-object system.

6. What are signals and slots?

Signals and slots are Qt's communication mechanism between objects.

- Signal: Notifies that something has happened.
- Slot: A function that responds to a signal.

Example:

cpp

connect(button, &QPushButton::clicked,
        this, &MyClass::handleClick);

7. What is the difference between signals and slots?

Signal | Slot
Sends notification | Receives notification
Declared under signals: | Can be a normal member function
Usually emitted when an event occurs | Executes in response to a connection
Implemented by Qt's meta-object system | Can contain application logic

8. What are the types of connections in Qt?

- Qt::AutoConnection
- Qt::DirectConnection
- Qt::QueuedConnection
- Qt::BlockingQueuedConnection
- Qt::UniqueConnection

9. What is the difference between DirectConnection and QueuedConnection?

- DirectConnection: Executes the slot immediately in the thread emitting the signal.
- QueuedConnection: Places the invocation in the receiver thread's event queue.

10. What is QObject parent-child ownership?

Qt uses parent-child relationships to manage object lifetimes.

When a parent QObject is destroyed, its child QObjects are automatically destroyed.

Example:

cpp

QObject *parent = new QObject();
QObject *child = new QObject(parent);

delete parent; // child is also deleted

2. QML fundamentals – Interview questions

11. What is QML?

QML stands for Qt Modeling Language (originally introduced as Qt Meta-Object Language).

It is a declarative language used to design user interfaces and application behavior.

Example:

qml

import QtQuick
import QtQuick.Controls

ApplicationWindow {
    width: 400
    height: 300
    visible: true

    Button {
        text: "Click Me"

        onClicked: {
            console.log("Button clicked")
        }
    }
}

12. What is Qt Quick?

Qt Quick is a UI framework that provides visual elements, animations, layouts, models, and controls for developing modern interfaces using QML.

13. What is the difference between QML and Qt Quick?

QML | Qt Quick
Declarative language | UI framework
Defines objects and properties | Provides visual UI types
Supports JavaScript | Provides animations and controls
Describes application structure | Provides UI functionality

14. What is the difference between Qt Widgets and Qt Quick?

Qt Widgets | Qt Quick
Primarily C++ based | Primarily QML based
Traditional desktop applications | Modern and fluid interfaces
QWidget-based | QQuickItem-based
Conventional layouts | Declarative layouts
Good for traditional desktop UI | Good for embedded and touch UI

15. What is an Item in QML?

Item is the basic visual building block of Qt Quick.

It provides:

- Position
- Width and height
- Visibility
- Opacity
- Children management
- Coordinate system

Example:

qml

Item {
    width: 200
    height: 100

    Rectangle {
        width: 100
        height: 50
        color: "red"
    }
}

16. What is Rectangle?

Rectangle is a visual QML type used to draw rectangular areas.

qml

Rectangle {
    width: 200
    height: 100
    color: "blue"
    radius: 10
    border.color: "black"
    border.width: 2
}

17. What is the difference between Item and Rectangle?

- Item does not draw a visible shape by itself.
- Rectangle draws a rectangular visual area.
- Rectangle inherits from Item.

18. What are imports in QML?

Imports make QML modules, JavaScript files, or other QML modules available.

Example:

qml

import QtQuick
import QtQuick.Controls
import QtQuick.Layouts

19. What is an id in QML?

An id is a unique identifier within a QML component scope.

Example:

qml

Rectangle {
    id: myRectangle

    width: 200
    height: 100
    color: "red"

    Text {
        text: myRectangle.width
    }
}

20. What is a property in QML?

A property stores an object's value or state.

Example:

qml

Item {
    property int age: 25
    property string username: "John"
    property bool isActive: true
    property real temperature: 25.5
}

21. What are property types in QML?

Common types include:

- int
- real
- double
- bool
- string
- color
- url
- var
- variant (legacy; prefer var in modern QML)
- alias
- list

22. What is property binding in QML?

Property binding automatically updates a property when its dependencies change.

Example:

qml

Rectangle {
    width: 200
    height: width / 2

    color: "red"
}

If width changes, height updates automatically.

23. What is the difference between property binding and property assignment?

Property binding establishes a dynamic relationship.

qml

height: width / 2

Assignment sets a value imperatively.

qml

Component.onCompleted: {
    height = 100
}

An imperative assignment can replace an existing binding. To preserve a dynamic relationship after imperative changes, use Qt.binding() when appropriate.

24. What is property alias?

A property alias exposes an existing property of another object.

Example:

qml

Item {
    id: root

    property alias buttonText: myButton.text

    Button {
        id: myButton
        text: "Submit"
    }
}

25. What is readonly property?

A readonly property can be initialized but cannot be modified through normal QML assignments afterward.

qml

Item {
    readonly property int appVersion: 10
}

26. What is a custom property?

A custom property is a property declared by the developer.

qml

Rectangle {
    property color customColor: "green"

    color: customColor
}

27. What is a signal in QML?

A signal is used to notify other objects that an event has occurred.

qml

Item {
    signal messageReceived(string message)

    Component.onCompleted: {
        messageReceived("Hello")
    }

    onMessageReceived: function(message) {
        console.log(message)
    }
}

28. What is a signal handler?

A signal handler executes when a corresponding signal is emitted.

Example:

qml

Button {
    onClicked: {
        console.log("Clicked")
    }
}

29. How do you create a custom signal?

qml

Item {
    signal loginCompleted(string username)

    Button {
        text: "Login"

        onClicked: {
            loginCompleted("Admin")
        }
    }

    onLoginCompleted: function(username) {
        console.log("Logged in:", username)
    }
}

30. What is a function in QML?

QML supports JavaScript functions.

qml

Item {
    function add(a, b) {
        return a + b
    }

    Component.onCompleted: {
        console.log(add(10, 20))
    }
}

31. What is the difference between signal and function in QML?

Signal | Function
Announces an event | Performs an operation
Can have multiple connected handlers | Called explicitly
Does not return a value | Can return a value
Uses signal handlers | Uses function calls

32. What is Component in QML?

Component encapsulates a reusable QML object definition.

qml

Component {
    id: rectangleComponent

    Rectangle {
        width: 100
        height: 100
        color: "green"
    }
}

33. What is Component.onCompleted?

It is a lifecycle handler called after a component has been instantiated and its creation is complete.

qml

Component.onCompleted: {
    console.log("Component created")
}

34. What is Component.onDestruction?

It is called when a component is being destroyed.

qml

Component.onDestruction: {
    console.log("Component destroyed")
}

35. What is the difference between visible and opacity?

- visible: false makes an item invisible and excludes it from normal input handling.
- opacity: 0 makes an item transparent, but it can still receive input.

36. What is z property in QML?

The z property controls the stacking order of sibling visual items.

qml

Rectangle {
    z: 1
}

An item with a higher z value is generally drawn above an item with a lower z value.

3. Qt Quick controls and layouts

37. What is Qt Quick Controls?

It provides ready-made UI components such as:

- Button
- TextField
- Label
- CheckBox
- RadioButton
- ComboBox
- Slider
- Switch
- Dialog
- Menu
- ToolBar

38. What is the difference between Row, Column, and Grid?

- Row: Arranges children horizontally.
- Column: Arranges children vertically.
- Grid: Arranges children in rows and columns.

39. What is RowLayout?

RowLayout arranges children horizontally and supports flexible sizing.

qml

RowLayout {
    anchors.fill: parent

    Button {
        text: "OK"
        Layout.fillWidth: true
    }

    Button {
        text: "Cancel"
        Layout.fillWidth: true
    }
}

40. What is the difference between Row and RowLayout?

Row | RowLayout
Positions children sequentially | Uses layout constraints
Uses spacing | Supports fill width and height
Simple positioning | Flexible sizing
No Layout attached properties | Supports Layout attached properties

41. What are anchors in QML?

Anchors position an item relative to its parent or another item.

qml

Rectangle {
    width: 100
    height: 100

    anchors.centerIn: parent
}

Common anchors:

- anchors.left
- anchors.right
- anchors.top
- anchors.bottom
- anchors.centerIn
- anchors.fill
- anchors.horizontalCenter
- anchors.verticalCenter

42. What is the difference between anchors and layouts?

Anchors position items relative to other items. Layouts manage the size and positioning of multiple child items according to layout rules.

Avoid assigning anchors to an item whose geometry is managed by a layout.

43. What is Flickable?

Flickable provides scrolling and flicking behavior.

qml

Flickable {
    width: 300
    height: 300
    contentWidth: 300
    contentHeight: 1000
    clip: true

    Rectangle {
        width: 300
        height: 1000
        color: "lightblue"
    }
}

44. What is ScrollView?

ScrollView provides a scrollable viewport for content and manages scrolling behavior.

45. What is ListView?

ListView displays a collection of data using delegates.

qml

ListView {
    width: 200
    height: 300

    model: ["Apple", "Orange", "Mango"]

    delegate: Text {
        text: modelData
    }
}

46. What is GridView?

GridView displays model data in a grid arrangement.

47. What is Repeater?

Repeater creates multiple instances of a delegate for model entries.

qml

Row {
    Repeater {
        model: 5

        Rectangle {
            width: 50
            height: 50
            color: "red"
        }
    }
}

48. What is the difference between ListView and Repeater?

- ListView supports scrolling and efficient delegate management.
- Repeater creates delegates for its model entries and does not provide scrolling.
- ListView is generally better for large collections.

49. What is a delegate in QML?

A delegate defines how each model entry is displayed.

50. What is a model in QML?

A model provides data to views such as ListView, GridView, and Repeater.

Common models:

- ListModel
- QStringList
- QStringListModel
- QAbstractListModel
- QAbstractItemModel

51. What is ListModel?

ListModel is a built-in QML model for storing list data.

qml

ListModel {
    id: employeeModel

    ListElement {
        name: "John"
        age: 25
    }

    ListElement {
        name: "David"
        age: 30
    }
}

52. What are append(), remove(), clear(), and insert()?

These are ListModel methods used to modify model entries.

qml

employeeModel.append({
    name: "Sam",
    age: 28
})

employeeModel.remove(0)

employeeModel.insert(0, {
    name: "Alex",
    age: 22
})

employeeModel.clear()

4. QML animations and states

53. What is animation in QML?

Animation provides smooth transitions between property values.

54. What is NumberAnimation?

It animates numeric properties.

qml

Rectangle {
    id: rect

    width: 100
    height: 100
    color: "red"

    NumberAnimation on x {
        from: 0
        to: 200
        duration: 1000
    }
}

55. What are the types of animations in QML?

- NumberAnimation
- ColorAnimation
- RotationAnimation
- PropertyAnimation
- SequentialAnimation
- ParallelAnimation
- PauseAnimation
- SmoothedAnimation
- SpringAnimation

56. What is SequentialAnimation?

Executes animations one after another.

qml

SequentialAnimation {
    NumberAnimation {
        target: rect
        property: "x"
        to: 100
        duration: 500
    }

    NumberAnimation {
        target: rect
        property: "y"
        to: 100
        duration: 500
    }
}

57. What is ParallelAnimation?

Executes multiple animations simultaneously.

58. What is Behavior in QML?

Behavior defines an animation that automatically runs when a particular property changes.

qml

Rectangle {
    id: rect

    width: 100
    height: 100

    Behavior on x {
        NumberAnimation {
            duration: 500
        }
    }
}

59. What is State in QML?

State defines a collection of property changes representing a particular UI condition.

60. What is State and Transition?

- State defines the desired property values.
- Transition defines how the UI animates between states.

Example:

qml

Rectangle {
    id: rect

    width: 100
    height: 100
    color: "red"

    states: [
        State {
            name: "expanded"

            PropertyChanges {
                rect.width: 200
                rect.color: "blue"
            }
        }
    ]

    transitions: [
        Transition {
            from: "*"
            to: "expanded"

            ColorAnimation {
                duration: 500
            }

            NumberAnimation {
                properties: "width"
                duration: 500
            }
        }
    ]

    MouseArea {
        anchors.fill: parent

        onClicked: {
            rect.state = "expanded"
        }
    }
}

5. Qt and QML integration – Very important interview questions

This is one of the most important sections for Qt/QML developer interviews.

61. How can you communicate between C++ and QML?

Common approaches include:

1. Q_PROPERTY
2. Signals and slots
3. Q_INVOKABLE
4. QML type registration
5. Singleton objects
6. Context properties
7. C++ models

62. How do you expose a C++ class to QML?

Example:

C++:

cpp

class Backend : public QObject
{
    Q_OBJECT

public:
    Q_INVOKABLE void sayHello()
    {
        qDebug() << "Hello from C++";
    }
};

main.cpp:

cpp

Backend backend;

QQmlApplicationEngine engine;

engine.rootContext()->setContextProperty(
    "backend", &backend);

engine.load(QUrl("qrc:/Main.qml"));

QML:

qml

Button {
    text: "Call C++"

    onClicked: {
        backend.sayHello()
    }
}

63. What is Q_INVOKABLE?

Q_INVOKABLE makes a public C++ method accessible through Qt's meta-object system.

It can be called from QML when the object is exposed appropriately.

cpp

Q_INVOKABLE int calculate(int a, int b)
{
    return a + b;
}

64. What is Q_PROPERTY?

Q_PROPERTY exposes a C++ class property through Qt's property system.

Example:

cpp

class Backend : public QObject
{
    Q_OBJECT

    Q_PROPERTY(int count
               READ count
               WRITE setCount
               NOTIFY countChanged)

public:
    int count() const
    {
        return m_count;
    }

    void setCount(int value)
    {
        if (m_count == value)
            return;

        m_count = value;
        emit countChanged();
    }

signals:
    void countChanged();

private:
    int m_count = 0;
};

QML:

qml

Text {
    text: backend.count
}

65. Why do we need NOTIFY in Q_PROPERTY?

NOTIFY informs QML when a property changes.

It allows QML bindings to update automatically.

Without an appropriate change notification, a binding may not know that the underlying C++ property has changed.

66. What is the difference between READ, WRITE, MEMBER, and NOTIFY?

- READ: Specifies the getter.
- WRITE: Specifies the setter.
- MEMBER: Exposes a member variable.
- NOTIFY: Specifies the change notification signal.

67. What is the difference between Q_INVOKABLE and public slots?

Both can make methods callable through the meta-object system.

- Q_INVOKABLE marks a method as invokable.
- A method declared under public slots: is also invokable.
- Signals and slots additionally support Qt's connection mechanism.

68. How do you call a QML function from C++?

Use QMetaObject::invokeMethod().

QML:

qml

Item {
    function showMessage(message) {
        console.log(message)
    }
}

C++:

cpp

QMetaObject::invokeMethod(
    object,
    "showMessage",
    Q_ARG(QVariant, QVariant("Hello from C++"))
);

For Qt 6, typed QMetaObject::invokeMethod() overloads are also available and are often preferable.

69. How do you receive a C++ signal in QML?

C++:

cpp

signals:
    void dataUpdated(QString message);

QML:

qml

Connections {
    target: backend

    function onDataUpdated(message) {
        console.log(message)
    }
}

70. How do you send data from QML to C++?

Call an invokable method or slot.

QML:

qml

backend.updateName("John")

C++:

cpp

public slots:
    void updateName(const QString &name)
    {
        qDebug() << name;
    }

71. What is QQmlContext?

QQmlContext provides the context in which QML objects are instantiated.

It allows C++ objects and values to be exposed to QML.

72. What is setContextProperty()?

It exposes a C++ object or value to a QML context.

cpp

engine.rootContext()->setContextProperty(
    "backend", &backend);

73. What is the difference between context property and QML type registration?

Context property | QML type registration
Exposes an existing object | Exposes a type to QML
Object instance is created in C++ | Instances can be created in QML when registered as creatable
Suitable for an existing application service | Suitable for reusable components
Depends on context setup | Depends on QML module/type registration

74. What is qmlRegisterType()?

It registers a C++ class as a creatable QML type.

Example:

cpp

qmlRegisterType<Backend>(
    "MyApp",
    1,
    0,
    "Backend"
);

QML:

qml

import MyApp 1.0

Backend {
}

75. What is qmlRegisterSingletonType()?

It registers a singleton type that provides a shared instance to QML.

Useful for:

- Application settings
- Application-wide services
- Shared configuration
- Centralized application state

76. What is the difference between qmlRegisterType and qmlRegisterSingletonType?

- qmlRegisterType: Registers a type that can have multiple instances.
- qmlRegisterSingletonType: Registers a singleton type accessed as a shared instance.

77. What is QML_ELEMENT?

QML_ELEMENT is a modern Qt type registration macro used with QML modules.

Example:

cpp

class Backend : public QObject
{
    Q_OBJECT
    QML_ELEMENT

public:
    Q_INVOKABLE void test()
    {
        qDebug() << "Testing";
    }
};

It is used with the appropriate QML module build configuration, commonly through qt_add_qml_module().

78. What is QML_SINGLETON?

It marks a C++ type as a singleton for QML module registration.

79. What is the difference between QObject and Q_GADGET?

QObject | Q_GADGET
Supports object identity | Does not provide QObject identity
Supports signals and slots | No signals and slots
Supports parent-child ownership | No QObject ownership
Supports QObject properties | Supports limited meta-object features
Suitable for interactive objects | Suitable for value-like types

80. What is Q_ENUM?

Q_ENUM exposes an enum to Qt's meta-object system.

cpp

class Backend : public QObject
{
    Q_OBJECT

public:
    enum Status {
        Idle,
        Running,
        Completed
    };

    Q_ENUM(Status)
};

81. How do you expose an enum to QML?

Expose the class through an appropriate QML registration mechanism and declare its enum using Q_ENUM.

QML can then access the registered enum values through the type.

82. Can QML access private C++ methods?

Normally, private methods are not directly available to QML.

Public slots and public Q_INVOKABLE methods are the usual way to expose functionality.

83. How can you pass a QStringList from C++ to QML?

Using a Q_PROPERTY, Q_INVOKABLE method, or exposed context object.

cpp

Q_PROPERTY(QStringList names
           READ names
           NOTIFY namesChanged)

QML:

qml

ListView {
    model: backend.names

    delegate: Text {
        text: modelData
    }
}

84. How do you pass a QVariantMap from C++ to QML?

cpp

Q_INVOKABLE QVariantMap getUser()
{
    return {
        {"name", "John"},
        {"age", 25}
    };
}

QML:

qml

Component.onCompleted: {
    let user = backend.getUser()
    console.log(user.name)
}

85. What is the difference between QVariant and QVariantMap?

- QVariant stores a value of a type supported by Qt's variant system.
- QVariantMap stores key-value pairs, where keys are strings and values are QVariants.

6. C++ models and QML ListView

86. What is QAbstractListModel?

QAbstractListModel is a base class for implementing custom list models in C++.

It allows C++ data to be displayed in QML views such as ListView.

87. Why do we use QAbstractListModel instead of QStringListModel?

QStringListModel is suitable for simple string lists.

QAbstractListModel is useful when:

- Each row has multiple fields.
- Custom roles are required.
- Data changes dynamically.
- Complex application data needs to be displayed.

88. What are roles in QAbstractListModel?

Roles identify the different data fields associated with each model entry.

Example:

- name
- age
- address
- status

