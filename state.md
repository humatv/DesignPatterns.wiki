<div dir="rtl">

## الگو طراحی state
جز الگوهای رفتاری یا  Behavioarl  بوده و براساس حوزه، در دسته  object  قرار گرفته است.
<br>

این الگو کاری می‌کند که ارتباطات بین کلاس‌ها و موجودیت ها کنترل شود و می‌توان آن را نسخه پویا و داینامیک الگوی strategy  دانست.
 رفتار این الگو به این شکل است که وقتی حالت داخلی یک شی تغییر می‌کند، با توجه به آن تغییر، برنامه رفتار خود را تغییر می‌دهد و این طور به نظر می ­رسد که شی، کلاس خود را تغییر داده است. این تغییر با فراخوانی حالت های از پیش تعریف شده درون الگو اتفاق می ­افتد.

<br><br><br><br><br>
<div align="center"> 
<img src="https://user-images.githubusercontent.com/76846448/182088673-e3943eee-275f-4b56-bbbc-af3b364e139a.png">
</div>
<br><br><br><br><br>


<strong>Interface State :</strong>
 این رابط کاربری برای متدهایی است که در هر کلاسِ state پیاده سازی می­شوند.
<br>

<strong>State :</strong>
 یک حالت از پیاده سازی متدهایی می‌باشد که در interface اعلام شده است. به ازای هر state یک کلاس خواهیم داشت.
<br>

<strong>Context :</strong>
به یک state خاص اشاره می‌کند. و از طریق interface مربوط به state با شی state ارتباط برقرار می‌کند.
<br>

<strong>Concrete States :</strong>
کلاس‌هایی هستند که حالت های خاص خود را از متدهایی که در interface اعلام شده است، پیاده سازی می‌کنند و در Context بر اساس شرایط مختلف، یکی از این کلاس‌های Concrete States اجرا خواهد شد.
<br><br><br><br><br>

## شرایط استفاده از الگوی طراحی State


 *  پیاده سازی ابزارهای گرافیکی.
 * اشیائی که با توجه به موقعیت فعلی ، رفتار کنند و در زمان اجرا تغییر کنند.
 * نگامی که تعداد کدهای تکراری در حالت های مشابه زیاد شوند و انتقال state ها مبتنی بر شرایط باشد.

<br><br>

## مزایا
* Single Responsibility
* حالت های جدید، بدون تغییر در کلاس های موجود معرفی میشوند
<br><br><br><br>

# معایب
*  اگر یک ماشین state فقط چند حالت داشته باشد یا به ندرت تغییر کند، استفاده از الگوی state باعث پیچیدگی بیشتر می­شود.
<br><br><br><br>




## مثال ts
 دسترسیِ کارمندای یه شرکت به اینترنت

<div dir="ltr">

```typescript

class Context {
    /**
     * @type {State} A reference to the current state of the Context.
     */
    private state: State;

    constructor(state: State) {
        this.transitionTo(state);
    }

    /**
     * The Context allows changing the State object at runtime.
     */
    public transitionTo(state: State): void {
        console.log(`Context: Transition to ${(<any>state).constructor.name}.`);
        this.state = state;
        this.state.setContext(this);
    }

    /**
     * The Context delegates part of its behavior to the current State object.
     */
    public request1(): void {
        this.state.handle1();
    }

    public request2(): void {
        this.state.handle2();
    }
}


abstract class State {
    protected context: Context;

    public setContext(context: Context) {
        this.context = context;
    }

    public abstract handle1(): void;

    public abstract handle2(): void;
}


class ConcreteStateA extends State {
    public handle1(): void {
        console.log('ConcreteStateA handles request1.');
        console.log('ConcreteStateA wants to change the state of the context.');
        this.context.transitionTo(new ConcreteStateB());
    }

    public handle2(): void {
        console.log('ConcreteStateA handles request2.');
    }
}

class ConcreteStateB extends State {
    public handle1(): void {
        console.log('ConcreteStateB handles request1.');
    }

    public handle2(): void {
        console.log('ConcreteStateB handles request2.');
        console.log('ConcreteStateB wants to change the state of the context.');
        this.context.transitionTo(new ConcreteStateA());
    }
}

/**
 * The client code.
 */
const context = new Context(new ConcreteStateA());
context.request1();
context.request2();


```

</div>



***

1- موجودیت ها (Entity): در زبان برنامه نویسی به کلاس ها ، متود ها، اینترفیس ها و ... اینتیتی می گویند.


***


<div dir="rtl">




