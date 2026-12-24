# Peyvand: channel growth app and admin panel

A mobile app interface where people earn coins and order members or views for their own channel, with an admin panel. Both open in English, with a button for Persian (right to left). The panel is at https://adelehshafi.github.io/peyvand-app-demo/admin.html

**Live demo:** https://adelehshafi.github.io/peyvand-app-demo/ (in Persian: https://adelehshafi.github.io/peyvand-app-demo/?lang=fa)

![The app next to its introduction](docs/app.jpg)
![Admin panel](docs/admin.jpg)

## The business problem

Small channels struggle to be seen. The app lets members earn credit by joining real channels and spend it on promoting their own, and the operator needs to spot abuse early.

## What you can try

- Earn coins, place an order, and follow its progress
- Daily rewards, missions, invitations, and coin transfers
- In the panel: sales chart, orders, fraud alerts, users, and coin packages

## Engineering notes

- The operator panel lists fraud alerts next to orders and users.
- The panel and the app are separate pages that share one visual system.
- Settings stay in this browser (`localStorage`).
- Growth through incentives can break the rules of some messaging platforms. A real launch would need a review of each platform’s terms.

## Built with

HTML, CSS, and JavaScript, with no framework and no build step.

## Run it

Open `index.html` for the app and `admin.html` for the panel.

<img src="docs/mobile.jpg" alt="Mobile view" width="280">

## Note

This is an interactive front-end prototype. Names, prices, and contact details are sample data, and nothing is sent to a server.

## License

The code is available under the [MIT License](LICENSE). 

---

<div dir="rtl">

## پیوند؛ اپلیکیشن رشد کانال و پنل مدیریت

رابط اپلیکیشن موبایل با سکه‌گیری، سفارش، جایزه‌ی روزانه، مأموریت و دعوت دوستان، به‌همراه پنل مدیریت با نمودار فروش، سفارش‌ها، هشدار تقلب و مدیریت بسته‌های سکه.

نمونه‌ی تعاملی رابط کاربری است؛ نام‌ها، قیمت‌ها و اطلاعات تماس فرضی هستند و چیزی به سرور فرستاده نمی‌شود.

</div>
