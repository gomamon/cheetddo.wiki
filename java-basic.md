# Java Basic

## Data type

#### primitive type

* normal data type

#### referece type

* create an object using keyword "new"
* able to pass multiple types at once included in reference type

```java
Geo geol=new Geo();
geol.latitude = 37.5;
geol.lognitude=127.0;
```



WARNING)  string is reference type but use it like primitive type





Object -    Methods -  Instance Variables - Each object has its unique set of instance variables. An object's state is created by the values assigned to these instance variables.



## String and Array

#### create array

1. Not using new

   * not able to recreate and reset

   * ```java
     int[] nums = {1,2,3};
     // nono!! nums = {1,2};
     ```

2. using uew

   * able to recreate and reset and change size

   * ```java
     int[] lotto = new int[6];
     lotto[0] = -1;
     int a = lotto[0];
     lotto = new int[]{2,3,4,5}; //able to reset
     ```



## Object Oriented Programming

### method

A method is basically a behavior. A class can contain many methods. It is in methods where the logics are written, data is manipulated and all the actions are executed. 

#### declaration 

decelerate parameter type and the number of var, method name, return type.

####  call

put parameter type and get a result.



### Class

A class can be defined as a template/blueprint that describes the behavior/state that the object of its type supports. 

* reference type should have a class. 

* start "public class <classname>  {}"

* ```java
  public class Geo{
  
  }
  ```



### Package 

create for distinguishing purpose and role of class. 

* make pacakage name small case 

* ```java
  pacakeage kr.co.infopub.chapt018;
  public class Geo{
  }
  ```



### member(memer field, member var)

* decalre member var

  ``` java
  package kr.co.infopub.chapt018;
  public class Geo{				//declare class
  	public double latitude;	//member var
  	public double longitud;	//member var
  }
  ```

* initialization member var

  ```java
  package kr.co.infopub.cahpt018;
  public class Geo{
    public double latitude = 0.0;
    public double longitutde = 0.0;
  }
  ```

* warning

  member var member type initializes to null

  ```java
  String hello;
  ```



### Object

Objects have states and behaviors.

 Example: A dog has states - color, name, breed as well as behavior such as wagging their tail, barking, eating. An object is an instance of a class. 



#### create Object

```java
package kr.co.infopub.chapt018;
public class GeoMain {
  public static oid main(String[] args){
    Geo geo1 = new Geo();
    geo1.latitude = 37.52127220511242;
    geo1.longtitude=127.007;
    System.out.print("lat:%f, long:%f",geo1.latitude, geo1.longtitude);
    Geo geo2 = geo1;
    System.out.print("lat:%f, long:%f",geo2.latitude, geo2.longtitude);
  }
}
```



#### Access Modifier

```java
package kr.co.infopub.chpt018;
public class Geo{
  private double latitude;
  private double longitude;
}
```

* disalbe to access to private var



#### Encapulation

* When you create setter(set data to member var) or getter (get data from member var), create public method.

```java
package kr.co.infopub.chapt018;
public class Geo{
	private double lat;
	private double longt;
	
	public double getLat(){
		return lat;	// getter
	}
	
	public void setLat(double lat){
		this.lat = lat; // lat
	}
  
  public double getLong(){
    return longt;
  }
  
  public void setGet(double long){
    this.long = longt;
```



#### Reference "this"

this is reference to address of the created object itself

If the case had same method argument and member name, method argument has preference.  

```java
public double getLatitude(){
	return latitude;	//member var is only latitude, no need this
}

public void setLatitude(double latitude){
  this.latitude = latitude;	//argument is latitude. member var is this.latitude
}
```



#### Constructor

* only called by keword new
* Using constructor, when you set data to member variable.
* !!!) Constructor and calss should have same name. If you didn't define constructor, a constructor is autocreated (default constructor) .

```java
package kr.co.infopub.chapt018;
public class Geo{
	private double latitude;
  private double longtitude;
  public Geo(double latitude, double longitude){ // constructor
    this.latitude = latitude;	//lat, long replaces to membervar
    this.longtitude = longitude;
  }
  
  public double getLat(){
		return latitude;	// getter
	}
	
	public void setLat(double lat){
		this.lat = latitude; // lat
	}
  
  public double getLong(){
    return longtitude;
  }
  
  public void setGet(double long){
    this.long = longtitude;
  }
}
```

```java
package kr.co.infopub.chapt018;
public class GeoMain{
//Geo geo1 = new Geo(); no default constructor
	Geo geo1=new Geo(37.12,127.66);
  System.out.printf("lat:%f, long:%f\n",geo1.getLatitude(), geo1.getLongtitude);
  Geo geo2 = geo1;
  System.out.printf("lat:%f, long:%f\n",geo2.getLatitude(), geo2.getLongtitude);
}
```



#### Constructor Overloading

* having same name but diffrent argument type or number

```java
package kr.co.infopub.chapt018;
public class Geo{
	private double latitude;
  private double longtitude;
  
  public Geo(double latitude, double longitude){
    this.latitude = latitude;	
    this.longtitude = longitude;
  }
  
  public Geo(){	//default constructor
    
  }
  
  public double getLat(){
		return latitude;	// getter
	}
	
	public void setLat(double lat){
		this.lat = latitude; // lat
	}
  
  public double getLong(){
    return longtitude;
  }
  
  public void setGet(double long){
    this.long = longtitude;
  }
}
```

```java
package kr.co.infopub.chapt018;
public class GeoMain{
	Geo geo1=new Geo();
  System.out.printf("lat:%f, long:%f\n",geo1.getLatitude(), geo1.getLongtitude); // 0.0 0.0
  Geo geo2 = geo1;
  System.out.printf("lat:%f, long:%f\n",geo2.getLatitude(), geo2.getLongtitude);
}
```



#### "this" constructor

```java
package kr.co.infopub.chapt018;
public class Geo{
	private double latitude;
  private double longtitude;
  
  public Geo(double latitude, double longitude){
    this.latitude = latitude;	
    this.longtitude = longitude;
  }
  
  public Geo(){	//default constructor
    this(37.5, 127.0);
  }
  
  public double getLat(){
		return latitude;	// getter
	}
	
	public void setLat(double lat){
		this.lat = latitude; // lat
	}
  
  public double getLong(){
    return longtitude;
  }
  
  public void setGet(double long){
    this.long = longtitude;
  }
}
```



### Saving data and processing

#### transfer object(VO, DTO)

VO(Value Object) DTO(Data Transfer object) : object for saving and passing data. 

#### varargs (..., variable arguments, var args)

```java
public static void main(Strin[] args){
  Geo seoul = new Geo(37.4, 126.98);
  Geo austria = new Geo(47.0, 10.2);
  Geo newyork = new Geo(40.71, -74.22);
  Geo mexico = new Geo(19.42, -99.12);
  Geo chica = new Geo(39.90, 116.39);
  Geo rusia = new Geo(55.75, 37.61);
  
  showGeo(seoul, seoul, newyork);
  showGeo(seoul, seoul, newyork, mexico, chana, rusia);
  
  public static void showGeo(Geo ..goose){
    for(Geo gg:goose){
      System.out.printf("lat: %f, long: %f\n", gg.getLatitude(), gg.getLongitude());
    }
  }
}
```



#### object array

! should using  "new" when create object array

```java
Geo[] geo = new Geo[];
new Geo(37.56, 126.98), new Geo(47.01, 10.2);
new Geo(40.71, -74.22);

Geo[] geo1 = new Geo[3];
geo1[0] = new Geo(37.56, 126.98);
geo1[1] = new Geo(42.01, 10.2);
geo1[2] = new Geo(40.71, -74.228);

System.out.printf("lat:%f, long:%f \n", geo[0].getLatitude(), geo[0].getLongtitude());
System.out.printf("lat:%f, long:%f \n", geo1[0].getLatitude(), geo1[0].getLongtitude());

```



#### for

```java
for(int i=0; i<geo.length; i++){
  System.out.printf("lat:%f, long:%d\n", geo[i].getLatitude(), geo[i].getLongitude());
}

for(Geo gg: geo){
  System.out.printf("lat:%f, long:%d\n", gg.getLatitude(), gg.getLongitude());
}
```





## Data Structure

### List Data Structure(java.util. ArrayList)

```
ArrayList <Geo> geolist = new ArrayList<Geo>();
geolist.clear();
geolist.add(new Geo(37.56, 126.98));
geolist.add(new Geo(47.01, 10.2));
geolist.add(new Geo(40.71, -74.22));
geolist.add(new Geo(19.42, -99.12));
geolist.add(new Geo(39.90, 116.39));
geolist.add(new Geo(55.75, 37.61));

System.out.println(geolist.size());
Geo gt = geolist.get(1);
System.out.printf("le")
```



### Map Data Structure (java.util.HashMap)

* Index is not in order
* ("key","value")

```
HashMap<String, Geo> cities = new HashMap<String, Geo>();

cities.clear();
citied.put("Korea", new Geo(37.567, 126.98));
cities.put("US", new Geo(40.70, -74.2228));
cities.put("Mexico", new Geo(19.42, -99.212));
cities.put("China", new Geo(39.95, 116.3985));
cities.put("Rusia", new Geo(55.656, 37.61556));

System.out.println(cities.size()); 
System.out.println(cities.containKey("Autria")); // is there Austria in keys
Geo geo=cities.get("Austria");
System.out.printf("%s: 위도:%ㄹ, 경도:%f\n")

```



## Object oriented features

### Method overloading

* The method Have the same name but argument's type or count is different from each other. (Different methods but have the same name) 

* If want to create same logic but different argument, using overloading

```java
public static void showGeo(Geo ...goose){// var args ..
  
  for(Geo gg:goose){
    System.out.printf("latitude : %f, longitude: %f\n", gg.getLatitude(), gg.getLongtitude());
  }
} 

public static void showGeo(ArrayList<Geo> goose){
  for(Geo gg: goose){
    System.out.printf("latitude : %f, longitude : %f \n", gg.getLatitude, gg.getLongtithude)
  }
}
  
```



### Generics

* qualify the data type for saving. 

* able to get and save only data having the same type with "< >"

```java
ArrayList <Geo> geolist = new ArrayList < Geo>();
geolist.add(new Geo(47.01, 10.2));

Geo gt = geolist.get(0);

System.out.printf("longitude : %f, latitude : %f", gt.getLatitude(), gt.getLongitutde());
```



### Date Conversion

* Java count date relatively by 1970.1.1.0.0.0

```java
long millis = System.currentTimeMillis();
int days = (int)(milliis/1000/24/60);

Date d = new Date();	//today
Date dd = new Date(d.getTime()+24*60*60*1000);	//tomorrow

Calendar today = Calendar.getInstance();
long minus = today.getTimeInMillis() - cal1970.getTimeInMillis(); // current - 19701.1.1

//Date to String
SimpleDateFormat sdf = new SimpleDateFormat("yyyy-MM-dd");
String st = sdf.format(dd);

```



### exception handling ( Try Catch)

* When converting String to Date, Exception is thrown If entered incorrectly.

* ```java
  SimpleDateFormat sdf = new SimpleDate Format("yyyy-MM-dd");
  Date d2 = new Date();
  try{
    d2 = sdf.parse(st);
  }catch(ParseExcemption e){
    System.out.prinln(d2);
    
  }catch(exception e){
    System.out.println(e);
  }The case is fail to get data in internet.
  ```

* ```java
  InputStream inputStream = null;
  URL url = null;
  
  try{
  	url = new URL(newUrl)
  }catch(Exception e){
    
    url = new URL(newUrls);
    
    
  }
  ```

  

### static

Static is able to use without calling object.  

```java
package kr.co.infopub.chapt018;
public class HaversineDistance{
  public static double distance(double lat1, double lng1, double lat2, double lng2){
    double earthR = 6371;
    
    return d;
  }
}
```

```java
package kr.co.infopub.chapt018;
public class GeoDistance{
  Geo seoul = new Geo(37.5670, 126.98);
  Geo austria = new Geo(47.01, 10.2);
  
  double distance = HaversineDistance.distance(
    seoul.getLatitude(), seoul.getLongitude(),
    austria.getLatitude(), austria.getLongitude());
  system.out.println(distance);
}
```

example of static method

```java
long millis = System.currentTiemMillis();

Calendar cal1970 = Calender.getInstance();

String newToday = String.format("today is %2d %2d %2d ", m, d, y);

BufferedImage image = ImageIO.read(url);



```



### Class hierachy

#### inheritance

* inherit member of parents class 
* java.lang.Object is the top class in java. and Object class manages memories and addresses using method of JVM.
* ex)
  * super class / base class : MagicSquare
  * sub class / derived calss : OddMagicSquare
  * "OddMagicSquare extends MagicSquare"
  * The constructure of parents can't be inherited

#### inheritance of java

* single inheritance but possible to implements of multiple inheritance
* 