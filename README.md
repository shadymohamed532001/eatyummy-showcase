<img src="images/cover.png" alt="YummyEats: customer, restaurant and driver apps" />

# EatYummy

**A food delivery platform in Egypt, built as three connected mobile apps.** The customer app is now published as **YummyEats**.

> **This is a showcase repository.** The source code is private. This page shows what the app does and the part I worked on.

| App | For | Get it |
| --- | --- | --- |
| **YummyEats** | Customers | [![Google Play](https://img.shields.io/badge/Google_Play-414141?style=for-the-badge&logo=google-play&logoColor=white)](https://play.google.com/store/apps/details?id=com.eatyummy.userapp) [![App Store](https://img.shields.io/badge/App_Store-0D96F6?style=for-the-badge&logo=app-store&logoColor=white)](https://apps.apple.com/eg/app/yummyeats-eg/id6754251566) |
| **EatYummy Driver** | Delivery drivers | [![Google Play](https://img.shields.io/badge/Google_Play-414141?style=for-the-badge&logo=google-play&logoColor=white)](https://play.google.com/store/apps/details?id=com.eatyummy.driver) [![App Store](https://img.shields.io/badge/App_Store-0D96F6?style=for-the-badge&logo=app-store&logoColor=white)](https://apps.apple.com/eg/app/eatyummy-driver/id6757953514) |
| **EatYummy Restaurant** | Partner restaurants | [![Google Play](https://img.shields.io/badge/Google_Play-414141?style=for-the-badge&logo=google-play&logoColor=white)](https://play.google.com/store/apps/details?id=com.eatyummy.admin_restaurant) |

The customer app has passed **10,000 downloads** on Google Play (December 2026).

## One order, three apps

<img src="images/order-journey.png" alt="The same order in the customer, restaurant and driver apps, then live tracking" />

```mermaid
flowchart LR
    C[Customer app] -->|places order| API[Backend API]
    API -->|new order| R[Restaurant app]
    R -->|accepted and ready| API
    API -->|assigns delivery| D[Driver app]
    D -->|location and status| API
    API -->|tracking and notifications| C
```

## Customer app

### Yummy Reels
<img src="images/reels.png" alt="Yummy Reels: short videos with tagged dishes and an order button" />

### Smart assistant
<img src="images/assistant.png" alt="The Yummy assistant suggesting meals by taste and budget" />

### Rewards
<img src="images/rewards.png" alt="Points, reward levels and daily tasks" />

### Yummy Bites
<img src="images/yummy-bites.png" alt="Yummy Bites: sandwiches and croissants from the platform kitchen" />

**Also in the app:** nearby restaurants and full menus, live order tracking, saved addresses and favorites, offers, and order notifications.

## Driver app

<img src="images/driver.png" alt="Delivery map, order stages and driver earnings" />

- Assigned orders with the customer's location on the map
- Clear stages from accepting the order to handing it over, with a photo at pickup
- Trip history and earnings by day, week and month

## Restaurant app

<img src="images/restaurant.png" alt="Restaurant home, analytics and menu management" />

- Handle incoming orders and open or close the restaurant
- Add dishes and switch items on and off
- Offers, sales analytics and best-selling items

## My role

I develop and maintain the **driver app** and the **restaurant app**, and I contribute to the customer app, payment integration and the backend.

**Tech:** Flutter, Dart, REST APIs, Google Maps, push notifications

*The customer app images are based on the published store artwork. The driver and restaurant images are illustrations with demo data.*

## Contact

**Shady Mohamed**, Flutter Developer

[LinkedIn](https://www.linkedin.com/in/shady-steha-182311230/) · [GitHub](https://github.com/shadymohamed532001)

---

EatYummy and YummyEats belong to their owners. This page only describes my work on the project.
