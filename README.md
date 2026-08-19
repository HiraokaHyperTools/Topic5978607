# Topic5978607

## About

This reporitoy contains the reproducible material of the following topic.

- [Microsoft 365 Access Runtimeでフォームのテキストに不具合 - Microsoft Q&A](https://learn.microsoft.com/ja-jp/answers/questions/5978607/microsoft-365-access-runtime)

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
