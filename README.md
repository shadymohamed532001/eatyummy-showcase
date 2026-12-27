<div align="center">

# EatYummy | يامي إيتس

**A complete food delivery platform for Egypt: mobile apps, a restaurant platform, an admin dashboard and a CRM.**

The customer app is published as **YummyEats**.

![Flutter](https://img.shields.io/badge/Flutter-02569B?logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?logo=dart&logoColor=white)
![Android](https://img.shields.io/badge/Android-34A853?logo=android&logoColor=white)
![iOS](https://img.shields.io/badge/iOS-000000?logo=apple&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?logo=nextdotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Laravel](https://img.shields.io/badge/Laravel-FF2D20?logo=laravel&logoColor=white)
![Google Maps](https://img.shields.io/badge/Google_Maps-4285F4?logo=googlemaps&logoColor=white)
![Downloads](https://img.shields.io/badge/Google_Play-10K%2B_downloads-5A2AA8)

</div>

> **This is a showcase repository.** EatYummy is a commercial product running in production, so its source code is private. This page shows what the platform does and the part I worked on.

<img src="images/cover.png" alt="YummyEats: customer, restaurant and driver apps" />

## The platform

<img src="images/platform.png" alt="Customer, restaurant and driver apps, Yummy Partner, admin dashboard and CRM connected to one backend" />

| System | Used by | Type |
| --- | --- | --- |
| **YummyEats** | Customers | Mobile app |
| **EatYummy Driver** | Delivery drivers | Mobile app |
| **EatYummy Restaurant** | Partner restaurants | Mobile app |
| **Yummy Partner** | Restaurant owners, managers and cashiers | Web platform |
| **Admin dashboard** | The operations, finance and support teams | Web dashboard |
| **CRM** | The marketing and customer care teams | Web dashboard |

## Get the apps

| App | For | Download |
| --- | --- | --- |
| **YummyEats** | Customers | [Google Play](https://play.google.com/store/apps/details?id=com.eatyummy.userapp) · [App Store](https://apps.apple.com/eg/app/yummyeats-eg/id6754251566) |
| **EatYummy Driver** | Delivery drivers | [Google Play](https://play.google.com/store/apps/details?id=com.eatyummy.driver) · [App Store](https://apps.apple.com/eg/app/eatyummy-driver/id6757953514) |
| **EatYummy Restaurant** | Partner restaurants | [Google Play](https://play.google.com/store/apps/details?id=com.eatyummy.admin_restaurant) |
| **Yummy Partner** | Restaurants, on the web | [About the platform](https://eatyummy.co/en/restaurants.html) |

## The problem

A food order involves three people who never meet. The customer wants to know where the meal is, the restaurant needs a clear list of what to prepare, and the driver needs the next stop without a phone call.

EatYummy gives each of them an app made for their part of the job, and keeps all three on the same order from checkout to the door. Behind them, web dashboards let restaurants run their business and let the company run the marketplace.

## A look inside

### One order, three apps
<img src="images/order-journey.png" alt="The same order in the customer, restaurant and driver apps, then live tracking" />

### Yummy Reels
<img src="images/reels.png" alt="Yummy Reels: short videos with tagged dishes and an order button" />

### Smart assistant
<img src="images/assistant.png" alt="The Yummy assistant suggesting meals by taste and budget" />

### Rewards
<img src="images/rewards.png" alt="Points, reward levels and daily tasks" />

### Yummy Bites
<img src="images/yummy-bites.png" alt="Yummy Bites: sandwiches and croissants from the platform kitchen" />

### Driver app
<img src="images/driver.png" alt="Delivery map, order stages and driver earnings" />

### Restaurant app
<img src="images/restaurant.png" alt="Restaurant home, analytics and menu management" />

### Yummy Partner
<img src="images/yummy-partner.png" alt="Yummy Partner live order board with new, preparing, ready and on the way columns" />

### Admin dashboard
<img src="images/admin-dashboard.png" alt="Admin dashboard with live driver map and latest orders" />

### CRM
<img src="images/crm.png" alt="CRM with customer groups and campaign results" />

*The customer app images are based on the published store artwork. All other images are illustrations with demo data, not screenshots of the internal systems.*

## Features

| Area | What it does |
| --- | --- |
| **Ordering** | Nearby restaurants, full menus, saved addresses and favorite restaurants |
| **Live tracking** | The customer follows the order from the restaurant to the door |
| **Yummy Reels** | Short videos from real buyers, with the dishes tagged and ready to order |
| **Smart assistant** | Suggests dishes and restaurants by taste and budget |
| **Rewards** | Points, daily tasks, reward levels and friend invites |
| **Yummy Bites** | Sandwiches and croissants from the platform's own kitchen, in selected areas |
| **Driver app** | Assigned orders, map, delivery stages, pickup photo, trip history and earnings |
| **Restaurant app** | Incoming orders, opening status, menu, offers and sales analytics |
| **Yummy Partner** | Online store, live order board, point of sale, QR table orders, kitchen display, delivery and reports |
| **Admin dashboard** | Restaurants, orders, drivers, delivery zones, offers, reels, accounts, support and team permissions |
| **CRM** | Customer groups, campaigns, loyalty, referrals and results |
| **Notifications** | Order updates and offers |

## Architecture

```mermaid
flowchart LR
    C[Customer app] <-->|orders and tracking| API[Backend API<br/>Laravel]
    R[Restaurant app] <-->|new orders and status| API
    D[Driver app] <-->|deliveries and location| API
    API <--> P[Yummy Partner<br/>Next.js]
    API <--> A[Admin dashboard<br/>Next.js]
    API <--> M[CRM<br/>Next.js]
```

## Engineering highlights

- **Three apps, one order.** Each app shows the same order from its own side, so the restaurant, the driver and the customer always see the same stage.
- **Made for the person using it.** The driver sees one clear next action, the restaurant sees what needs preparing, and the customer sees where the meal is.
- **Live location on the map.** The driver's position reaches the customer while the order is on the way.
- **Proof at pickup.** The driver takes a photo of the order before leaving the restaurant.
- **Content that sells.** Reels link every video to dishes the customer can order from the same screen.
- **Two sides of the same data.** What changes in a dashboard, such as a menu item, an offer or a delivery zone, reaches the apps that use it.
- **Arabic first.** The interface is designed right to left, in everyday Egyptian Arabic.

## My role

I develop and maintain the **driver app** and the **restaurant app**, and I contribute to the **customer app**, payment integration and the backend.

The web systems are built by the wider team. My contributions there include:

- **Admin dashboard:** review video moderation, separate delivery and pickup controls, order reports by city and zone with Excel export, and searchable offer pickers
- **CRM:** restaurant recommendations for each customer
- **Yummy Partner:** partner sign-up with map location, restaurant social links, and the iOS and Android app setup

**Tech:** Flutter, Dart, Next.js, TypeScript, Laravel, REST APIs, Google Maps, push notifications

## بالعربي

يامي إيتس منصة توصيل أكل كاملة في مصر: تطبيق للعميل، وتطبيق للمطعم، وتطبيق للسواق، ومعاهم Yummy Partner لإدارة المطاعم، ولوحة أدمن لإدارة المنصة، وCRM للعملاء والحملات. الطلب بيتحرك بينهم من أول السلة لحد باب البيت. الكود خاص، والصفحة دي لعرض المشروع ودوري فيه.

## Contact

**Shady Mohamed**, Flutter Developer

[LinkedIn](https://www.linkedin.com/in/shady-steha-182311230/) · [GitHub](https://github.com/shadymohamed532001) · [Email](mailto:shadysteha571@gmail.com)

---

EatYummy and YummyEats belong to their owners. This page only describes my work on the project.
