![FLUTTER](http://deeziner.com/wp-content/uploads/2016/03/desert_nights_by_maria_shanina_free.png)
# FLUTTER
### [Go Footer](#footer)
*****
### FLUTTER
*****
- **[1.Setup for MacOS](#1-setup-for-macos)**
- **[2.Config for Android Studio](#2-config-for-android-studio)**
- **[3.Android studio not load device](#3-android-studio-not-load-device)**
- **[4.Widget and Assets](#4-widget-and-assets)**
- **[5.Add App icon](#5-add-app-icon)**
- **[6.Debug using DevTool](#6-debug-using-devtool)**
- **[7.Install new package](#7-install-new-package)**
- **[8.Basic element](#8-basic-element)**
     - **StatelessWidget**
     - **StatefulWidget**
     - **children: <Widget>[]**
     - **Card()**
     - **Expanded**
     - **Material appBar**
     - **Navigation Drawer**
     - **Floating action button**
     - **Material theme color**
     - **Body**
     - **TextField**
     - **Checkbox**
     - **Radio Button**
     - **Listview Items**
     - **ListView add**

- **[9.Some typs](#9-some-typs)**
     - **1. Add padding between chilren widget in column**
     - **2. Using color HEX**
     - **3. Full width parent widget**
     - **4. Add space between children element row**
     - **5. Get width of device**
     - **6. Move element of Column to left**

- **[10.Add custom font](#10-add-custom-font)**
- **[11.Banner Slider](#11-banner-slider)**
- **[12.ERRORS](#12-errors)**
     - **1. Error when install new package**
     - **2. Error XCode build fail**
- **[13.Create splash screen](#13-create-splash-screen)**
- **[14.ListView](#14-listview)**
- **[15.Dot dot dot for text](#15-dot-dot-dot-for-text)**
- **[16.Navigator change screen page route](#16-navigator-change-screen-page-route)**

*****
### DART
*****
- **[1.Class in dart](#1-class-in-dart)**
     - **1. Multiple Constructor**
     - **2. Static Function**
     - **3. Setter/Getter**
     - **4. Inherit**
     - **5. Override operator**
     - **6. Abstract Class**
     - **7. Interface**
     - **8. Mixin**
     - **9. Object Class**
     - **10. Cascade ..**
     - **11. Parameters**

***
***
## 1. Setup for MacOS
```php
INSTALL FLUTTER
```
- Download Flutter folder

- vim ~/.bash_profile 
  - export PATH="$PATH:/Users/hieu1511010/Documents/flutter/bin"
    - /Users/hieu1511010/Documents : Path to folder flutter.

- source ~/.bash_profile

- flutter --version

- **[LINK DOWNLOAD FLUTTER](https://flutter.dev/docs/get-started/install/macos)**

- **[LINK INSTRUCTION INSTALL](https://www.youtube.com/watch?v=hL7pkX1Pfko)**

```php
SETUP FOR ANDROID
``` 
- **Android studio > Configure > Preferences > Plugin > Install Flutter > Restart android studio**
- **Android studio > Start a new flutter project > Open visual device > Run build**

```php
SETUP FOR iOS
```
-  sudo xcode-select --switch /Applications/Xcode.app/Contents/Developer
-  sudo xcodebuild -runFirstLaunch

***
***

## 2 Config for Android Studio
```php
CONFIG
```
- | 1 | File-> Settings (ctrl+alt+s)
- | 2 | Languages and Frameworks -> Dart
- | 3 | Check "Enable Dart support for the project..."
- | 4 | In "Dart SDK path" click in "..." and navigate to flutter SDK directory. Under that directory you'll find "bin/cache/dart-sdk". This is the dart sdk path you should use. (LINK TO FLUTTER SOURCE : example /Users/hieu1511010/Documents/flutter not include /bin)
- | 5 | Click "Apply"
- | 6 | Close the project and open it again (sometimes you need this step, sometimes doesn't)

***
***

## 3. Android studio not load device
- Reinstall Flutter

***
***

## 4. Widget and Assets
```php
1. MAIN FILE
```
```dart
import 'package:flutter/material.dart';

void main() => runApp(
      MaterialApp(
        home: Scaffold(
          backgroundColor: Colors.orange[50],
          appBar: AppBar(
            title: Text('Createappnow'),
            backgroundColor: Colors.deepOrange,
          ),
          body: Center(
            child: Image(
              image: NetworkImage(
                  'https://cdn.pixabay.com/test.jpg'),
            ),
          ),
        ),
      ),
    );
```
- Add comma behind the widget

```php
2. ASSETS FILE - IMAGES
```
- **Open pubspec.yaml**
```php
#ADD 
assets:
    - images/
```
- **Create a folder images in root and add image inside.**
- **Using it** 
```php
Image(image: AssetImage('images/fox.png'),),
```
***
***

## 5. Add App icon
```php
1. FOR ANDROID
```
```php
https://appicon.co/
```
- **1. Go to [appicon.co](https://appicon.co/) to generate icon for app**
- **2. android/app/src/main/res > right click > Reveal in Finder**
- **3. Replace by source generate from [1]**

```php
2. FOR IOS
```
- **1. ios/Runner/Assets.xcassets > right click > Reveal in Finder**
- **2. Replace Assets.xcassets by source generate from [1]**


```php
3. Adjust icon for app ANDROID
```
- **android/app/src/main/res > right click > New > Image Asset**

***
***

## 6. Debug using DevTool
```php
1 ANDROID STUDIO
```
- **Command + Shift + A > Search DevTool**

***
***

## 7. Install new package
```php
STEP BY STEP
```
- **Open pubspec.yaml file**
- **Insert dependencies**
```php
#EXAMPLE

dependencies:
  random_color: ^1.0.3
```
- **Run by CLI  $flutter pub get**
- **If has error Flutter running... REMOVE .package file and rebuild**

***
***

## 8. Basic element
```php
1 StatelessWidget
```
```dart
class MyStatelessWidget extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Container(),
    );
  }
}
```
*****
```php
2 StatefulWidget
```
```dart
class MyStatefulWidget extends StatefulWidget {
  @override
  _MyStatefulWidgetElement createState() =>
      _MyStatefulWidgetElement();
}
class _MyStatefulWidgetElement extends State<MyStatefulWidget> {
  @override
  Widget build(BuildContext context) {
    return Container()
    );
  }
}
```
*****
```php
3 MULTIPLE ELEMENTS
```
```dart
children: <Widget>[]
```
*****
```php
4 CARDS
```
```dart
Cart()
```
*****
```php
5. EXPANDED
```
```dart
Expanded()
```
*****
```php
6 MATERIAL APPBAR
```
```dart
return MaterialApp(
      debugShowCheckedModeBanner: false,
      home: Scaffold(
        appBar: AppBar(),
      ),
);
```
*****
```php
7 NAVIGATION DRAWER
```
```dart
/* BELOW AppBar */
drawer: Drawer()
```
*****
```php
8 FLOATING ACTION BUTTON
```
```dart
/* Inside Scaffold (1 level) */
floatingActionButton: FloatingActionButton(),
```
*****
```php
9 MATERIAL THEME COLOR
```
```dart
/* SAME LEVEL with home. Inside MaterialApp (1 level) */
theme: ThemeData(
    primaryColor: Colors.deepOrangeAccent,
    accentColor: Colors.deepOrangeAccent,
    brightness: Brightness.dark,
),
```
*****
```php
10 BODY
```
```dart
/* Inside Scaffold*/
body: 
```
*****
```php
11 TextField
```
```dart
TextField(
  decoration: InputDecoration(
    icon: Icon(Icons.security),
    hintText: "Password",
  ),
  onChanged: (input) {
    print(input);
  },
),
```
*****
```php
12 Checkbox
```
```dart
/* DECLARE on class : bool checkInput = false; */

Checkbox(
  value: checkInput,
  onChanged: (bool value) {
    setState(() {
      checkInput = value;
    });
  },
),
```
*****
```php
13 Radio Button
```
```dart
/* DECLARE gender on class : int gender = 1;*/
ButtonBar(
  children: <Widget>[
    Radio(
      value: 1,
      groupValue: gender,
      onChanged: (int value) {
        setState(() {
          gender = value,
        });
      },
    ),
    Radio(
      value: 2,
      groupValue: gender,
      onChanged: (int value) {
        setState(() {
          gender = value,
        });
      },
    ),
  ],
)
```
*****
```php
14 Routing
```
```dart
/* BUTTON */

actions: <Widget>[
  IconButton(
      icon: Icon(Icons.arrow_back_ios),
      onPressed: () {
        Navigator.pushNamed(context, '/back');
      }),
  IconButton(
    icon: Icon(Icons.arrow_forward_ios),
    onPressed: () {
      Navigator.pushNamed(context, '/next');
    },
  )
],
```
```dart
/* inside MaterialApp (1 level) */
 routes: <String, WidgetBuilder>{
        "/back": (BuildContext context) => BackScreen() //is Widget,
        "/next": (BuildContext context) => NextScreen() //is Widget,
      },
```
*****
```php
15 Listview Item
```
```dart

```
*****
```php
16 ListView add
```
```dart

```

## 9. Some typs
### 1. Add padding between chilren widget in column
```dart
WAY 1 : USING SizedBox()
```
```dart
Column(
  children: <Widget>[
FirstWidget(),
SizedBox(height: 100),
SecondWidget(),
  ]
) 
```
*****
```dart
WAY 2 : USING Padding()
```
```dart
Column(
  children: <Widget>[
  Padding(
    padding: EdgeInsets.all(8.0),
    child: Text('Hello World!'),
  ),
  Padding(
    padding: EdgeInsets.all(8.0),
    child: Text('Hello World2!'),
  )
]);
```

### 2.Using color HEX
```dart
// [0xFF + HEX] 

const color = const Color(0xFFB74093);
```

### 3.Full width parent widget
```dart
width: double.infinity
```

### 4. Add space between chilren element row
```dart
Row(
  mainAxisAlignment: MainAxisAlignment.center,
  children: <Widget>[
    IconButton(
      icon: Icon(
        Icons.shop,
        color: Colors.black,
      ),
      color: Colors.black,
    ),
    Spacer(), << = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = 
    IconButton(
      icon: Icon(
        Icons.tab,
        color: Colors.black,
      ),
      color: Colors.black,
    ),
  ],
),
```
### 5. Get width of device
```dart 
width: MediaQuery.of(context).size.width * 0.8,
```

### 6. Move element of Column to left
```dart
crossAxisAlignment: CrossAxisAlignment.start,
```

## 10. Add custom font
```dart
1. Download custom font
```
- **[http://fluttericon.com/](http://fluttericon.com/)**

- copy file **.dart**  and paste into **/lib((

- copy file **.ttf** and paste into **assets**

******
```dart
2. pubspec.yaml
```
```dart
flutter:
  fonts:
  - family: DancingScript     //Name create when download font on fluttericon.com
    fonts:
    - asset: assets/dancing_script.ttf
```
*****
```dart 
3. Using it
```
```dart
Text(
  'Hello world',
  style: TextStyle(
    fontFamily: 'DancingScript',
  ),
)
```
*****
## 11. Banner Slider
## [https://pub.dev/packages/carousel_slider](https://pub.dev/packages/carousel_slider)
```dart

```
```dart
import 'package:flutter/material.dart';
import 'package:carousel_slider/carousel_slider.dart';

class BannerSlider extends StatefulWidget {
  @override
  _BannerSliderState createState() => _BannerSliderState();
}

class _BannerSliderState extends State<BannerSlider> {
  int _current = 0;

  List imgList = [
    'https://images.unsplash.com/photo-1502117859338-fd9daa518a9a?ixlib=rb-1.2.1&ixid=eyJhcHBfaWQiOjEyMDd9&auto=format&fit=crop&w=800&q=60',
    'https://images.unsplash.com/photo-1554321586-92083ba0a115?ixlib=rb-1.2.1&ixid=eyJhcHBfaWQiOjEyMDd9&auto=format&fit=crop&w=800&q=60',
    'https://images.unsplash.com/photo-1536679545597-c2e5e1946495?ixlib=rb-1.2.1&ixid=eyJhcHBfaWQiOjEyMDd9&auto=format&fit=crop&w=800&q=60',
    'https://images.unsplash.com/photo-1543922596-b3bbaba80649?ixlib=rb-1.2.1&ixid=eyJhcHBfaWQiOjEyMDd9&auto=format&fit=crop&w=800&q=60',
    'https://images.unsplash.com/photo-1502943693086-33b5b1cfdf2f?ixlib=rb-1.2.1&ixid=eyJhcHBfaWQiOjEyMDd9&auto=format&fit=crop&w=668&q=80'
  ];
  @override
  Widget build(BuildContext context) {
    return CarouselSlider(
      height: 150.0,
      initialPage: 0,
      enlargeCenterPage: false,
      autoPlay: true,
      reverse: false,
      enableInfiniteScroll: true,
      autoPlayInterval: Duration(seconds: 3),
      autoPlayAnimationDuration: Duration(milliseconds: 1000),
      pauseAutoPlayOnTouch: Duration(seconds: 10),
      scrollDirection: Axis.horizontal,
      viewportFraction: 0.92,
      onPageChanged: (index) {
        setState(() {
          _current = index;
        });
      },
      items: imgList.map((imgUrl) {
        return Builder(
          builder: (BuildContext context) {
            return Container(
              width: MediaQuery.of(context).size.width,
              margin: EdgeInsets.symmetric(horizontal: 5.0),
              decoration: BoxDecoration(
                color: Colors.transparent,
              ),
              child: ClipRRect(
                borderRadius: BorderRadius.circular(5.0),
                child: Image.network(
                  imgUrl,
                  fit: BoxFit.fill,
                ),
              ),
            );
          },
        );
      }).toList(),
    );
  }
}
```

## 12. Errors
### 1. Error when install new package
```dart
The 'flutter' tool you are currently running is from a different Flutter reposit
```
```dart
flutter channel (result: *beta)       // CHECK CHANNEL (BRANCH on GIT)
cd [PATH TO SOURCE flutter root] : example : Documents/flutter/
cd flutter
git checkout beta 
flutter update-packages
cd flutter/examples/flutter_gallery
flutter run
flutter upgrade
```
### 2. Error XCode build fail
```dart
Remove folder build\ 

THEN re-build project
```


## 13. Create splash screen
```dart
import 'dart:async'; // IMPORT FOR Timer.

class SplashScreen extends StatefulWidget {
  @override
  _SplashScreenInit createState() => _SplashScreenInit();
}

class _SplashScreenInit extends State<SplashScreen> {
  @override
  void initState() {
    super.initState();
    startTime();
  }

  startTime() async {
    var _duration = new Duration(seconds: 3);
    return new Timer(_duration, navigationPage);
  }

  void navigationPage() {
    Navigator.of(context).pushReplacementNamed('/HomeScreen');
  }

  @override
  Widget build(BuildContext context) {
    return Container(
      alignment: Alignment.center,
      child: Column(
        mainAxisAlignment: MainAxisAlignment.center,
        crossAxisAlignment: CrossAxisAlignment.center,
        children: <Widget>[
          Image(
            image: AssetImage('images/fox.png'),
            width: 200,
          ),
          Padding(
            padding: EdgeInsets.only(top: 20),
          ),
          Text(
            "Cáo Mọi",
            style: TextStyle(
              fontSize: 30,
              fontWeight: FontWeight.bold,
              color: Colors.white,
            ),
          ),
        ],
      ),
    );
  }
}

void main() => runApp(MyApp());

class MyApp extends StatelessWidget {
  // This widget is the root of your application.
  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      debugShowCheckedModeBanner: false,
      title: 'Flutter Demo',
      home: new SplashScreen(),
      routes: <String, WidgetBuilder>{
        '/HomeScreen': (BuildContext context) =>
            MyHomePage(title: 'Hospitalsbox'),
      },
    );
  }
}
```

## 14. ListView
```dart
import 'package:flutter/material.dart';

class CategorySelector extends StatefulWidget {
  @override
  _CategorySelectState createState() => _CategorySelectState();
}

class _CategorySelectState extends State<CategorySelector> {
  int selectedIndex = 0;
  final List<String> categories = ["Messages", "Online", "Groups", "Request"];

  @override
  Widget build(BuildContext context) {
    return Container(
      height: 90,
      color: Colors.red,
      child: ListView.builder( . < = = = = = = = = = = = = = = = = = = = = = = = = = = = = = =
        scrollDirection: Axis.horizontal, // Horizontal Scroll.
        itemCount: categories.length,
        itemBuilder: (BuildContext context, int index) {
          return GestureDetector(
            onTap: () {
              setState(() {
                selectedIndex = index;
              });
            },
            child: Padding(
              padding: EdgeInsets.symmetric(
                vertical: 30,
                horizontal: 20,
              ),
              child: Text(
                categories[index],
                style: TextStyle(
                  color: index == selectedIndex
                      ? Colors.amberAccent
                      : Colors.white,
                  fontSize: 24,
                  fontWeight: FontWeight.bold,
                ),
              ),
            ),
          );
        },
      ),
    );
  }
}
```
```dart
scrollDirection: Axis.horizontal,                    // Scroll left to right.
itemCount: favorites.length,                         // As number of item in loop.
itemBuilder: (BuildContext context, int index) {     // Return a Widget.
              return Widget()

}

## 15. Dot dot dot for text
```dart
Container(
  width: MediaQuery.of(context).size.width * 0.45, = = = = = = = = = = = = = = = =
  child: Text(
    "Hello Hello Hello Hello Hello Hello",
    style: TextStyle(
      fontSize: 16,
      fontWeight: FontWeight.bold,
      color: Colors.black,
    ),
    overflow: TextOverflow.ellipsis,   = = = = = = = = = = = = = = = =
  ),
),
```

## 16. Navigator change screen page route
```dart
GestureDetector(
  onTap: () => Navigator.push(
    context,
    MaterialPageRoute(
      builder: (_) => Chat(user: chats[index].sender)), // Change to screen Chat.
),

BACK SCREEN 

leading: IconButton(
  icon: Icon(
    Icons.arrow_back_ios,
  ),
  iconSize: 30.0,
  color: Colors.white,
  onPressed: () => Navigator.pop(context),
),1. 
```

# DART
## 1. Class in dart
### - **1. Multiple Constructor**
```dart
Class Sample {
  var price;
  var quantity;
  String manufacture;
 
  Sample() {
    ...
  }

  Sample.test1(var price, {int quantity:0}) {
    this.price       = price;
    this.quantity    = quantity;
    this.manufacture = 'Apple';
  } 

  Sample.test2(var price){
     this.price = price;
     this.quantity = 100;
  }
}
```
```dart
// HOW TO USE
final Sample sample = Sample.test1(700, quantity: 2);
```

### - **2.Static function**
```dart
class Product {
  // ...
  static showListStore() {
    print('Store 1 ...');
    print('Store 2 ...');
  }
  // ...
}
```
**NOTED : static function is part of Class not Class's Object. So we call static function by Class not by Object of Class**
```dart
// HOW TO USE 
Product.showListStore();
```

### - **3.Setter/Getter**
```dart
class Product {
  String name;

  get nameProduct => this.name;

  set nameProduct(name) => this.name = name;
}
```
```dart
// HOW TO USE

product.nameProduct = "Galaxy S6";      //Call Setter - nameProduct
var info = product.nameProduct;         //Call Getter
```

### - **4. Inherit**
```dart
class Product {
  String name;
  var quantity;
  var price;

  Product(price, {int quantity: 0}) {
    this.price = price;
    this.quantity = quantity;
  }

  get nameProduct => this.name;

  set nameProduct(name) => this.name = name;
}

class Table extends Product {
  var width;
  var height;

  Table(var price) : super(price, quantity: 1) {
    this.name = 'Table';
  }
}
super : Call construct of Parent's Class

super using as this.
- this use for current class
- super use for parent class
```

### - **5. Override Operator**
**+, -, *, [] ... Can be override**
```dart
Product operator + (Product p) => new Product(this.quantity + p.quantity);

// Set meaning of Operator when we plus Product with Product object
```
### - **6. Abstract Class**
### - **7. Interface**
### - **8. Mixin**
**Using Minxin when you don't want extend, just want merge code**
```dart
// Declare using 'mixin' and use it to merge code use 'with'

mixin M {
  var var1 = null;
  showSomething()
  {
    print('Print message ...');
  }
}

class C extends B with M {
  @override
  String name;

  @override
  void displayInfomation() {
   }
}
```

### - **9. Object Class**
**As default all Class, Function ...  are extends from Object Class so we have some common things**
```dart
- hashCode : Attribute contain hash code of Object
- toString() : Return string describe Object
- == : Compare two Object base on hashCode.
```
### - **10. Cascade ..**
```dart
  var table = new Table(1);
  table
  ..calulateTotal()     //It's mean table.calulateTotal();
  ..length=100          // table.length=100;
  ..name='Abc'
  ..quantity=100
  ..showTotal();
```

### - **11. Parameters**

**1. >> Required Parameter**
```dart
findVolume(int length, int breath, int height) {
 print('length = $length, breath = $breath, height = $height');
}

findVolume(10,20,30);
```

**2. >> Optional Positional Parameter**
```dart
findVolume(int length, int breath, [int height]) {
 print('length = $length, breath = $breath, height = $height');
}

findVolume(10,20,30);//valid
findVolume(10,20);//also valid
```

**3. >> Optional Named Parameter**
```dart
findVolume(int length, int breath, {int height}) {
 print('length = $length, breath = $breath, height = $height');
}

findVolume(10,20,height:30);//valid & we can see the parameter name is mentioned here.
findVolume(10,20);//also valid
```

**4. >> Optional Default Parameter**
```dart
findVolume(int length, int breath, {int height=10}) {
 print('length = $length, breath = $breath, height = $height');
} 

findVolume(10,20,height:30);//valid
findVolume(10,20);//valid 
```
### [Go Header](#flutter)
# Footer