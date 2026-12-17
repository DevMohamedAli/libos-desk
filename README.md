# مكتب ليبوس · LIBOS Desk

![مكتب ليبوس على الكمبيوتر والتابلت والهاتف](hero.png)

<div dir="rtl">

نظام عربي لإدارة الشركة: الفواتير والمحاسبة والمخزون ونقطة البيع والموظفون في مكان واحد. يعمل من المتصفح على الكمبيوتر والتابلت، وللموظفين تطبيق على الهاتف.

**[حمّل تطبيق الأندرويد](../../releases/latest)** · **[شاهده في الموقع](https://devmohamedali.github.io/ar/#desk)** · **[اطلب عرضًا](https://devmohamedali.github.io/ar/#contact)**

> كل الأسماء والأرقام في الصور لشركة وهمية أُعدّت للعرض.

## ماذا يفعل

| القسم | ما فيه |
|---|---|
| **المبيعات** | العملاء ومتابعتهم، عروض الأسعار، الفواتير، المقبوضات |
| **المحاسبة** | القيود تُكتب من الفواتير والمصروفات، ميزان المراجعة، قائمة الدخل، المركز المالي، إغلاق الشهر |
| **المخزون** | الأصناف بالباركود، أكثر من مخزن، النواقص، الجرد من الهاتف |
| **نقطة البيع** | بيع سريع، ورديات، وإقفال الصندوق |
| **المشتريات** | أوامر الشراء، ما وصل منها، وما على الشركة للموردين |
| **الموظفون** | الحضور، الإجازات، المرتبات، الطلبات والموافقات |
| **المهام** | لوحات عمل لكل فريق |
| **الفروع** | يرى موظف الفرع فرعه فقط، وترى الإدارة الجميع |

كل قسم يُفتح أو يُغلق وحده.

## على الكمبيوتر

| | |
|---|---|
| ![الرئيسية](screens/desktop/home.webp) الرئيسية | ![الفواتير](screens/desktop/invoices.webp) الفواتير |
| ![قائمة الدخل](screens/desktop/income.webp) قائمة الدخل | ![تقرير المخزون](screens/desktop/stock.webp) تقرير المخزون |
| ![نقطة البيع](screens/desktop/pos.webp) نقطة البيع | ![حضور الشهر](screens/desktop/attendance.webp) حضور الشهر |

## على التابلت

| | | |
|---|---|---|
| ![الرئيسية](screens/tablet/home.webp) الرئيسية | ![نقطة البيع](screens/tablet/pos.webp) نقطة البيع | ![المخزون](screens/tablet/stock.webp) المخزون |
| ![المالية](screens/tablet/finance-portrait.webp) المالية | ![الأصناف](screens/tablet/products-portrait.webp) الأصناف | ![المركز المالي](screens/tablet/balance-portrait.webp) المركز المالي |

## على الهاتف

| | | |
|---|---|---|
| ![اليوم](screens/phone/today.webp) يوم الموظف | ![الموافقات](screens/phone/approvals.webp) الموافقات | ![أرقام المدير](screens/phone/boss.webp) أرقام المدير |
| ![الجرد](screens/phone/count.webp) الجرد | ![الزبائن](screens/phone/customers.webp) الزبائن | ![الطلبات](screens/phone/asks.webp) الطلبات |

## تطبيق الأندرويد

1. حمّل ملف `.apk` من [صفحة الإصدارات](../../releases/latest)، لأندرويد 6 أو أحدث.
2. اكتب عنوان مكتب شركتك، كما أعطته لك الإدارة.
3. ادخل برقم هاتفك.

التطبيق لموظفي الشركات التي عندها مكتب ليبوس، ولا يعمل وحده.

**ما لا يوجد بعد:** الإشعارات داخل التطبيق، وتطبيق الآيفون. جُرّب التطبيق على محاكي أندرويد، ولم يُجرّب بعد على أجهزة كثيرة.

## كيف يُركَّب

كل شركة لها نسختها: خادمها، وقاعدة بياناتها، ومفاتيحها، ونسخها الاحتياطية. لا تشترك شركتان في قاعدة واحدة.

مبني بـ Django وPostgreSQL وDocker، والتطبيق بـ Capacitor.

</div>

## In English

LIBOS Desk is an Arabic business system for companies in Libya: invoices, accounting, stock, point of sale, purchasing, staff and tasks, with an Android app for employees. Each company runs its own copy on its own server and database. Every name and number in the pictures belongs to an invented company.

Built with Django, PostgreSQL, Docker and Capacitor. The Android app needs the address of a company that runs LIBOS Desk. It was tested on an emulator so far, and has no push notifications or iPhone version yet.

This repository holds the pictures and the app's releases. The source code is private. © LIBOS IT. All rights reserved.
