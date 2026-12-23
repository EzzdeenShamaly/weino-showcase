<a href="https://play.google.com/store/apps/details?id=app.weino.driver"><img src="images/cover.png" width="100%" alt="Weino app"></a>

<p align="center">
<a href="https://play.google.com/store/apps/details?id=app.weino.driver"><img alt="Get it on Google Play" src="https://img.shields.io/badge/Get_it_on_Google_Play-35166f?style=for-the-badge&logo=googleplay&logoColor=white"></a>
<a href="https://ezzdeenshamaly.github.io/#work"><img alt="All my apps" src="https://img.shields.io/badge/All_my_apps-0f766e?style=for-the-badge"></a>
<a href="https://wa.me/970597074703"><img alt="Contact me" src="https://img.shields.io/badge/Contact_me-132320?style=for-the-badge"></a>
</p>

Weino (وينو) is a complete food delivery system: a customer app, a driver app and a restaurant board, sharing one backend. It is a demo project that shows how I build products with more than one app. The driver app is live on Google Play.

## Screens

<table>
<tr>
<td align="center" width="20%"><img src="images/screen-1.png" alt="Weino: On the road"><br><sub>On the road</sub></td>
<td align="center" width="20%"><img src="images/screen-2.png" alt="Weino: New offer"><br><sub>New offer</sub></td>
<td align="center" width="20%"><img src="images/screen-3.png" alt="Weino: Pickup"><br><sub>Pickup</sub></td>
<td align="center" width="20%"><img src="images/screen-4.png" alt="Weino: Handover"><br><sub>Handover</sub></td>
<td align="center" width="20%"><img src="images/screen-5.png" alt="Weino: Customer app"><br><sub>Customer app</sub></td>
</tr>
</table>

## What it does

- **Live tracking:** the customer sees the driver move on the map
- **Driver offers:** accept or decline, with distance, items and payment shown first
- **Safe pickup and handover:** item checklist, customer code, photo, and a location check
- **Cash change reminder** when the customer pays with a larger note
- **Demo mode:** a simulated restaurant and driver can complete an order by themselves

## How it is built

| Part | Details |
|---|---|
| **Apps** | Flutter and Riverpod: customer, driver and restaurant, in one monorepo |
| **Shared code** | Separate packages for core, data, UI and notifications |
| **Backend** | Supabase with realtime updates and access rules for each role |
| **Maps** | MapLibre |
| **Quality** | 150+ automated Flutter tests, GitHub Actions |

**My role:** My own demo project. I did the design, code, backend and the driver app's Google Play release.

This page presents the app. The source code is private, and I am happy to walk you through it on a call.

<div dir="rtl">

## بالعربي

وينو نظام توصيل أكل كامل للعرض: تطبيق للزبون، وتطبيق للسائق، ولوحة للمطعم، مع تتبّع مباشر على الخريطة.

</div>

---

Built by [Ezzdeen Shamaly](https://github.com/EzzdeenShamaly), Flutter developer. [Portfolio](https://ezzdeenshamaly.github.io) · [LinkedIn](https://www.linkedin.com/in/ezzdeen-shamaly) · [Email](mailto:ezzdeenshamali@gmail.com)
