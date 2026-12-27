<div align="center">

# EatYummy | يامي إيتس

**Food delivery for Egypt: one order moving through three connected apps.**

Customer, restaurant and driver apps built with Flutter. The customer app is published as **YummyEats**.

![Flutter](https://img.shields.io/badge/Flutter-02569B?logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?logo=dart&logoColor=white)
![Android](https://img.shields.io/badge/Android-34A853?logo=android&logoColor=white)
![iOS](https://img.shields.io/badge/iOS-000000?logo=apple&logoColor=white)
![Google Maps](https://img.shields.io/badge/Google_Maps-4285F4?logo=googlemaps&logoColor=white)
![Downloads](https://img.shields.io/badge/Google_Play-10K%2B_downloads-5A2AA8)

</div>

> **This is a showcase repository.** EatYummy is a commercial product running in production, so its source code is private. This page shows what the platform does and the part I worked on.

<img src="images/cover.png" alt="YummyEats: customer, restaurant and driver apps" />

## Get the apps

| App | For | Download |
| --- | --- | --- |
| **YummyEats** | Customers | [Google Play](https://play.google.com/store/apps/details?id=com.eatyummy.userapp) · [App Store](https://apps.apple.com/eg/app/yummyeats-eg/id6754251566) |
| **EatYummy Driver** | Delivery drivers | [Google Play](https://play.google.com/store/apps/details?id=com.eatyummy.driver) · [App Store](https://apps.apple.com/eg/app/eatyummy-driver/id6757953514) |
| **EatYummy Restaurant** | Partner restaurants | [Google Play](https://play.google.com/store/apps/details?id=com.eatyummy.admin_restaurant) |

## The problem

A food order involves three people who never meet. The customer wants to know where the meal is, the restaurant needs a clear list of what to prepare, and the driver needs the next stop without a phone call.

EatYummy gives each of them an app made for their part of the job, and keeps all three on the same order from checkout to the door.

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

*The customer app images are based on the published store artwork. The driver and restaurant images are illustrations with demo data.*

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
| **Notifications** | Order updates and offers |

## Architecture

```mermaid
flowchart LR
    C[Customer app<br/>Android, iOS] -->|places order| API[Backend API]
    API -->|new order| R[Restaurant app<br/>Android]
    R -->|accepted and ready| API
    API -->|assigns delivery| D[Driver app<br/>Android, iOS]
    D -->|location and status| API
    API -->|tracking and notifications| C
```

## Engineering highlights

- **Three apps, one order.** Each app shows the same order from its own side, so the restaurant, the driver and the customer always see the same stage.
- **Made for the person using it.** The driver sees one clear next action, the restaurant sees what needs preparing, and the customer sees where the meal is.
- **Live location on the map.** The driver's position reaches the customer while the order is on the way.
- **Proof at pickup.** The driver takes a photo of the order before leaving the restaurant.
- **Content that sells.** Reels link every video to dishes the customer can order from the same screen.
- **Arabic first.** The interface is designed right to left, in everyday Egyptian Arabic.

## My role

I develop and maintain the **driver app** and the **restaurant app**, and I contribute to the **customer app**, payment integration and the backend.

**Tech:** Flutter, Dart, REST APIs, Google Maps, push notifications

## بالعربي

يامي إيتس منصة توصيل أكل في مصر، مبنية على 3 تطبيقات مربوطين ببعض: تطبيق العميل، وتطبيق المطعم، وتطبيق السواق. الطلب بيتحرك بينهم من أول السلة لحد باب البيت، ومعاه ريلز للأكل، ومساعد ذكي، ونقاط ومكافآت. الكود خاص، والصفحة دي لعرض المشروع ودوري فيه.

## Contact

**Shady Mohamed**, Flutter Developer

[LinkedIn](https://www.linkedin.com/in/shady-steha-182311230/) · [GitHub](https://github.com/shadymohamed532001) · [Email](mailto:shadysteha571@gmail.com)

---

EatYummy and YummyEats belong to their owners. This page only describes my work on the project.
