# Topic5978607

## About

This repository contains the reproducible material for the following topic.

- [Microsoft 365 Access Runtimeでフォームのテキストに不具合 - Microsoft Q&A](https://learn.microsoft.com/ja-jp/answers/questions/5978607/microsoft-365-access-runtime)

## Progress update

This issue has been resolved via updates:

- 2026.09.01 `Version 2608 (Build 20326.20132)`

Check also

- [Release notes for Current Channel releases - Office release notes | Microsoft Learn](https://learn.microsoft.com/en-us/officeupdates/current-channel)
- [Visual Glitches and Format Problems](https://www.accessforever.org/post/visual-glitches-and-format-problems)

## How to

Open `Topic5978607.accdb` with Microsoft Access (16.0.20228.20190)

The main form is shown:

![](./images/access1.png)

Click `1. Display Preview having ActiveX Control (Microsoft BarCode Control 16.0)` button.

The preview is shown:

![](./images/access2a.png)

Be careful, this report contains an ActiveX control. Proceed `Enable Content` to activate it.

![](./images/access2b.png)

Close only this preview window, and then return to the main form.

Press `2. Requery this form several times` buttons some times.

![](./images/access3.png)

The issue will appear at last.
