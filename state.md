<div dir="rtl">

## الگو طراحی state
جز الگوهای رفتاری یا  Behavioarl  بوده و براساس حوزه، در دسته  object  قرار گرفته است.
<br>

این الگو کاری می‌کند که ارتباطات بین کلاس‌ها و موجودیت ها کنترل شود و می‌توان آن را نسخه پویا و داینامیک الگوی strategy  دانست.
 رفتار این الگو به این شکل است که وقتی حالت داخلی یک شی تغییر می‌کند، با توجه به آن تغییر، برنامه رفتار خود را تغییر می‌دهد و این طور به نظر می ­رسد که شی، کلاس خود را تغییر داده است. این تغییر با فراخوانی حالت های از پیش تعریف شده درون الگو اتفاق می ­افتد.

<br><br><br><br><br>
<div align="center"> 
<img src="https://user-images.githubusercontent.com/76846448/182105370-d950bfaa-3d14-43d6-8ee2-12fe6c9afd25.png"><br><br>

<h4>الگو طراحی   state   ارتباط نزدیکی با <a href="https://en.wikipedia.org/wiki/Finite-state_machine"  target="_blank">Finite-state_machine</a></h4>
<img src="https://user-images.githubusercontent.com/76846448/182105548-0fee9c02-13da-439d-a1aa-d9613efa6291.png"><br><br><br><br>
<small>state machin معمولاً با تعداد زیادی عبارات شرطی (if یا switch) پیاده‌سازی می‌شوند که بسته به وضعیت فعلی شی، رفتار مناسب را انتخاب می‌کنند. </small><br>

![image](https://user-images.githubusercontent.com/76846448/182109610-4c01c513-32e7-4077-adae-8933fde20cfc.png)

<br><br><br>

<h4><b>راه حل</b></h4><br>
<p>الگو   state   پیشنهاد میکند کلاس‌های متفاوت برای تمامی حالت‌ها ایجاد کنید و رفتارهای خاص حالت را را در این کلاس‌ها استخراج کنیم.</p>
<img src="https://user-images.githubusercontent.com/76846448/182088673-e3943eee-275f-4b56-bbbc-af3b364e139a.png"><br><br><br>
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


## مثال
* <a href="https://refactoring.guru/design-patterns/state/typescript/example#example-0" target="_blank"> typescript</a>
<br><br>

* <a href="https://refactoring.guru/design-patterns/state/java/example#example-0" target="_blank"> java</a>
 <br><br>

* <a href="https://refactoring.guru/design-patterns/state/python/example#example-0" target="_blank"> python</a>
<br><br><br><br>



