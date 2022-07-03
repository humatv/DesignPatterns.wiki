<div dir="rtl">

## الگوی طراحی Factory
الگوی طراحی کارخانه در دسته [الگوهای طراحی سازنده] یا Creational قرار دارد و به شما در مدیریت ایجاد اشیا کمک می‌کند. این الگوی طراحی، راهکاری در اختیار برنامه نویسان قرار می‌دهد تا آن‌ها را قادر سازد که بدون اینکه کلاس دقیق یک شی را مشخص کنند آن را ایجاد کنند و به استفاده از آن بپردازند. در ادامه این مقاله با الگوی طراحی Factory Method آشنا خواهیم شد و خواهیم دید چه زمانی استفاده از این الگوی طراحی در کدنویسی به کمک ما خواهد آمد.




### چرا باید از الگوی طراحی Factory .استفاده کنیم

در بعضی موارد اپلیکیشن‌های ما بسیار بزرگ و پیچیده هستند و یا در آینده گسترش خواهند یافت. معمولا این اپلیکیشن‌ها دارای تعداد خیلی زیادی کلاس (Class) هستند که از همه آن‌ها نمونه و شی (Object) ساخته می‌شود. تصور کنید که اپلیکیشن شما دارای 500 کلاس باشد که از هر کدام از آنها باید به صورت میانگین 10 شی و نمونه ساخته شود. بنابراین در نرم افزار حدود 5000 هزار شی از کلاس‌ها مختلف ساخته شده است. مثلا کلاسی مثل User که در سرتاسر اپلیکیشن مورد استفاده قرار می‌گیرد.

بنابراین اگر مثلا بخواهیم به Constructor مربوط به کلاس User پارامتری جدید اضافه کنیم، باید کلاس User را تغییر دهیم. این کار باعث می‌شود که در تمام پروژه، هر جایی که از آن کلاس شی ای ساخته شده است پارامتر جدید را مقداردهی و اضافه کنیم که کاری بسیار دشوار و زمان بر خواهد بود. اما با استفاده از الگوی طراحی Factory برای ساخت اشیا کارخانه ای خواهیم ساخت که وظیفه ساخت اشیا از کلاس‌های مختلف را بر عهده دارد. با این کار دیگر نیازی به ساخت شی‌ها با استفاده از کیورد new به صورت جداگانه نخواهیم داشت و کافی است برای ساخت اشیا از کارخانه ساخت آن کلاس استفاده کنیم.

مثلا برای ساخت شی‌ها و نمونه هایی از کلاس User از Userfactory استفاده می‌کنیم. با این کار اگر نیاز به اعمال تغییراتی در کلاس مورد نظر خود داشته باشیم، کافی است تغییرات در کارخانه یا Factory مربوط به آن کلاس اعمال کنیم. پس از این عمل، تغییرات اعمال شده توسط کارخانه بر تمام کلاس‌های ساخته شده در آن، لحاظ می‌شوند.
از این الگو زمانی استفاده می‌کنیم که آبجکت‌های متنوعی وجود داره و تا قبل از اجرای برنامه نمی‌دونیم چه نوع آبجکتی و به چه صورتی قراره استفاده بشه. (Bike یا Car؟) همچنین می‌خوایم راهی وجود داشته باشه که بتونیم بی‌نهایت نوع آبجکت داشته باشیم که هر کدوم نحوه ساخت متفاوتی دارن.




### مثالی از کاربرد الگوی طراحی Factory

<br>
<div align="center">

![](https://github.com/humatv/DesignPatterns/blob/main/Image/Factory/1.jpg)

</div>

تصور کنید که وظیفه طراحی نرم افزاری برای مدیریت حمل و نقل اجناس تولیدی یک کارخانه بر عهده شما باشد. اولین نسخه ای که از این نرم افزار می‌سازید فقط می‌تواند حمل و نقل جاده ای را مدیریت کند. بنابراین بخش عمده ای از کدهای نوشته شده توسط شما در کلاس کامیون (Truck) نوشته شده اند. سپس بعد از مدتی نرم افزاری که طراحی کرده اید مورد توجه کاربران و مدیران کارخانه قرار می‌گیرد و به این دلیل تعداد زیادی درخواست برای توسعه نرم افزار به منظور پشتیبانی از مدیریت حمل و نقل دریایی دریافت می‌کنید.

<br>
<div align="center">

![](https://github.com/humatv/DesignPatterns/blob/main/Image/Factory/2.jpg)

</div>

قطعا اولین سوالی که در ذهن شما شکل می‌گیرد مربوط به چگونگی پیاده سازی ویژگی‌های جدید مربوط به حمل نقل دریایی است. زیرا در حال حاضر، بیشتر کد شما در کلاس مربوط به کامیون‌ها وارد شده است. اگر بخواهید کشتی‌ها (Ships) را به نرم افزار خود اضافه کنید، نیازمند تغییر در تمام کدهای اصلی نرم افزار خواهید بود. اگر در آینده دوباره تصمیم بگیرید نرم افزار را گسترش دهید، همچنین با این چالش‌ها مواجه خواهید شد. اگر بخواهید این چالش‌ها را به صورت سنتی حل کنید، نرم افزار شما انعطاف پذیر نخواهد بود و امکان دارد با مشکلات زیادی مواجه شود.




### چه زمانی باید از الگوی طراحی Factory استفاده کنیم.

کاربرد این الگوی طراحی برای شرایطی است که چندین کلاس ما از یک کلاس دیگر ارث بری کرده باشند و معمولا از آن کلاس نمونه یا شی ساخته می‌شود. همچنین این الگوی طراحی در موارد دیگر هم نیز استفاده می‌شود. این موارد عبارتند از :

کلاس هایی داشته باشیم که از آنها شی‌های زیادی ساخته می‌شود. با این کار برنامه نویس دیگر اشیا را ایجاد نخواهد کرد بلکه تمام مسئولیت ایجاد کلاس را به Factory Method واگذار می‌کند.
قبل از ایجاد شی هایی که نرم افزار با آن‌ها کار می‌کند، نوع و وابستگی مربوط به آن‌ ها را ندانید.
می خواهید با استفاده از اشیا موجود و جلوگیری از ساختن دوباره آن ها، در منابع سیستم صرفه جویی کنید.


### نتیجه گیری

پیاده سازی الگوی طراحی Factory برای نرم افزارهایی که امکان دارد در آینده گسترش یابند بسیار مفید است. پیاده سازی این الگوی طراحی در نرم افزارها به افزایش انعطاف آن‌ها در برابر تغییرات بسیار کمک می‌کند. همچنین این الگو باعث بهینه سازی در مصرف منابع خواهد شد. 


## مثال

<div dir="ltr">

```javascript

class Developer {
    constructor(name, type) {
        this.name = name
        this.type = type
    }
}

class Tester {
    constructor(name, type) {
        this.name = name
        this.type = type
    }
}

class EmployeeFactory {
    static create(name, type) {
        switch(type) {
            case 'developer':
                return new Developer(name, type)
            case 'tester':
                return new Tester(name, type)
        }
     }
}

const dev1 = EmployeeFactory.create('Ali', 'developer')
const dev2 = EmployeeFactory.create('mostafa', 'developer')
const tester1 = EmployeeFactory.create('ahmad', 'tester')
const tester2 = EmployeeFactory.create('hesam', 'tester')

for(const employee of [dev1, dev2, tester1, tester2]) {
    console.log(employee)
}

```

</div>

### مثال دوم

.فرض کنیم یک شرکت ارسال کالا داریم که در حال حاضر فقط به صورت موتوری فعالیت می‌کنه. کد زیر رو در نظر بگیرید

<div dir="ltr">

```javascript

class Delivery {
  public handle() {
    const bike = new Bike();
    bike.setMode('eco');
    bike.move();
  }
}

const init = new Delivery();
init.handle();

```

</div>

توی متد handle ما از کلاس Bike یک نمونه می‌سازیم و بعد کارهای آماده‌سازی ارسال رو انجام می‌دیم. تا اینجا همه چیز خیلی خوب و بدون مشکل پیش میره.

مدتی بعد که شرکت رشد کرد، می‌خوایم یک روش ارسال دیگه اضافه کنیم. این‌بار با اتومبیل. خب برای این‌کار باید متد handle رو مقداری دستکاری کنیم:

<div dir="ltr">

```javascript
class Delivery {
  public handle(mode) {
    if (mode === 'bike') {
      const bike = new Bike();
      bike.setMode('eco');
      bike.move();
    } else if (mode === 'car') {
      const car = new Car();
      car.setColor('green');
      car.move();
    }
  }
}

const init = new Delivery();
init.handle();
```

</div>

مدتی بعد که شرکت رشد کرد، می‌خوایم یک روش ارسال دیگه اضافه کنیم. این‌بار با اتومبیل. خب برای این‌کار باید متد handle رو مقداری دستکاری کنیم:

<div dir="ltr">

```javascript
class Delivery {
  public handle(mode) {
    if (mode === 'bike') {
      const bike = new Bike();
      bike.setMode('eco');
      bike.move();
    } else if (mode === 'car') {
      const car = new Car();
      car.setColor('green');
      car.move();
    }
  }
}

const init = new Delivery();
init.handle();
```

</div>

مرحله بعد :

<div dir="ltr">

```javascript
class Delivery {
  public handle(mode) {
    if (mode === 'bike') {
      const bike = new Bike();
      bike.setMode('eco');
      bike.move();
    } else if (mode === 'car') {
      const car = new Car();
      car.setColor('green');
      car.move();
    }
  }
}

const init = new Delivery();
init.handle();
```

</div>

همونطور که می‌بینیم متد handle مقداری شلوغ شد. همچنین داره کارهایی رو انجام میده که خارج از وظیفه اون هست؛ مثل ساختن و شخصی‌سازی وسیله نقلیه (اصل اول SOLID ؟!)

خب اگه چند روش ارسال دیگه بخوایم اضافه کنیم چطور؟ مثلاً قطار و هواپیما. می‌تونید تصور کنید که چقدر متد handle شلوغ و کد غیر قابل توسعه میشه؟ (اصل دوم SOLID ؟!) برای حل این مشکل، الگوی Factory Method به کار ما میاد 👌

<div dir="ltr">

```javascript
class Delivery {
  public makeVehicle(mode) {
    if (mode === 'bike') {
      const bike = new Bike();
      bike.setMode('eco');
      
      return bike;
    } else if (mode === 'car') {
      const car = new Car();
      car.setColor('green');

      return car;
    }
  }
  
  public handle(mode) {
    const vehicle = this.makeVehicle(mode);
    vehicle.move();
  }
}

const init = new Delivery();
init.handle('bike');
```

</div>

<div dir="ltr">

```javascript
class Delivery {
  public handle(mode) {
    if (mode === 'bike') {
      const bike = new Bike();
      bike.setMode('eco');
      bike.move();
    } else if (mode === 'car') {
      const car = new Car();
      car.setColor('green');
      car.move();
    }
  }
}

const init = new Delivery();
init.handle();
```

</div>

<div dir="ltr">

```javascript
class Delivery {
  public makeVehicle(mode) {
    if (mode === 'bike') {
      const bike = new Bike();
      bike.setMode('eco');
      
      return bike;
    } else if (mode === 'car') {
      const car = new Car();
      car.setColor('green');

      return car;
    }
  }
  
  public handle(mode) {
    const vehicle = this.makeVehicle(mode);
    vehicle.move();
  }
}

const init = new Delivery();
init.handle('bike');
```

</div>

<div dir="ltr">

```javascript
abstract class Delivery {
  public abstract makeVehicle();

  public handle() {
    const vehicle = this.makeVehicle();
    vehicle.move();
  }
}
```

</div>

<div dir="ltr">

```javascript
class BikeDelivery extends Delivery {
  public makeVehicle() {
    const bike = new Bike();
    bike.setMode('eco');

    return bike;
  }
}

class CarDelivery extends Delivery {
  public makeVehicle() {
    const car = new Car();
    car.setColor('green');

    return car;
  }
}
```

</div>

<div dir="ltr">

```javascript
interface Vehicle {
  setMode(mode);
  move();
}

class Bike implements Vehicle {
  setMode(mode) { /* */}

  move() { /* */ };
}

class Car implements Vehicle {
  setMode(mode) { /* */ }

  move() { /* */ }

  setColor(color) { /* */ }
}
```

</div>

<div dir="ltr">

```javascript
abstract class Delivery {
  public abstract makeVehicle(): Vehicle;

  public handle() {
    const vehicle = this.makeVehicle();
    vehicle.move();
  }
}
```

</div>


### مثالی از PHP 

 می‌خواهیم قابلیتی را فراهم کنیم تا در پلتفرم‌های مختلف یک صفحه را به شیوه‌های مختلفی به کاربر نمایش دهیم. این قابلیت قرار است هدر هر صفحه را مخصوص هر پلتفرم ایجاد و برگرداند. برای پیاده‌سازی این قابلیت با الگوی Factory باید به‌صورت زیر عمل کنیم:

<div dir="ltr">

```php
// Product Interface
interface Header
{
    public function render($content): void;
}
```
// Factory
// --------
// Creator
abstract class Page
{
    abstract public function createHeader(): Header;

    public function show($content): void
    {
        $network = $this->createHeader();
        $network->render($content);
    }
}

// Concrete Creator for Web
class WebPage extends Page
{
    public function createHeader(): Header
    {
        return new WebHeader();
    }
}

// Concrete Creator for Android
class AndroidPage extends Page
{
    public function createHeader(): Header
    {
        return new AndroidHeader();
    }
}

// Concrete Creator for IOS
class IOSPage extends Page
{
    public function createHeader(): Header
    {
        return new IOSHeader();
    }
}
```

</div>

<div dir="ltr">

```php
// Concrete Product for Web
class WebHeader implements Header
{
    public function render($content): void
    {
        echo "Render Web Header Content: $content <br>";
    }
}

// Concrete Product for Android
class AndroidHeader implements Header
{
    public function render($content): void
    {
        echo "Render Android Header Content: $content <br>";
    }
}

// Concrete Product for IOS
class IOSHeader implements Header
{
    public function render($content): void
    {
        echo "Render IOS Header Content: $content <br>";
    }
}
```

</div>


<div dir="ltr">

```php
// Product Interface
function showPage(Page $creator)
{
    $creator->show("Hello world!");
    $creator->show("Hello Quera!");
}

echo "Testing Concrete Creator for Web: <br>";
showPage(new WebPage());
echo "<br><br>";

echo "Testing Concrete Creator for Android: <br>";
showPage(new AndroidPage());
echo "<br><br>";

echo "Testing Concrete Creator for IOS: <br>";
showPage(new IOSPage());
```

</div>

</div>

## منبع
https://7learn.com/blog/factory-design-patterns
