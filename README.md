<div align="center">

<img src="https://raw.githubusercontent.com/sultan-language/sultanc-vscode/main/icons/sultanc-logo.svg" alt="SultanC" width="80">

# معرفات يونيكود

**المحارف التي تكتب بها الأسماء في لغات البرمجة**

<img src="https://img.shields.io/badge/license-MIT%20and%20Unicode--3.0-blue" alt="MIT and Unicode-3.0">

**العربية** · [English](docs/en/README.md)

</div>

<div dir="rtl">

تخبر الحزمة أي محرف يبدأ اسما في لغة برمجة وأي محرف يتبعه، بالخاصيتين XID_Start وXID_Continue. والبيانات من يونيكود 18.0.

## الميزات

- المحارف التي تبدأ الاسم (XID_Start)
- المحارف التي تتبعها (XID_Continue)

## التثبيت

باستعمال [سوباكس](https://github.com/sultan-language/supax)، من دليل المشروع:

<div dir="ltr">

```sh
supax add unicode_ident
```

</div>

## الوحدات

| الوحدة | الاسم الإنجليزي | المحتوى |
|---|---|---|
| `معرفات_يونيكود` | `unicode_ident` | الدالتان |

## ملاحظات

- الشرطة السفلية لا تبدأ اسما في يونيكود، واللغة التي تسمح بها تضيفها بنفسها.

## الترخيص

الشيفرة برخصة [MIT](LICENSE)، والجداول وملفات الاختبار من يونيكود برخصة [Unicode-3.0](LICENSE-UNICODE).

</div>
