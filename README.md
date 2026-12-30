# مكتبة أكاديمية زاد — نسخة كاملة (٢٠٢٦-١٢-٢٩)

## Zad Academy Library — Full Copy (2026-12-29)

**من إعداد مشروع الفقيه تحت إشراف الشيخ أشرف سعد البصراطي الأزهري.**
**Prepared by the Al-Faqih project under the supervision of Sheikh Ashraf Saad Al-Basrati Al-Azhari.**

المصدر · Source: <https://zadacademy.online/mawso3at/>

---

## ما في هذا المستودع · What is in this repository

نسخة كاملة من كتب مكتبة الموسوعات الإسلامية المنشورة مجانًا على موقع أكاديمية زاد: **٢١٤ ملف PDF** (٩٤٨ كتابًا في ٥٩ موسوعة، ٢١٧٥٣ صفحة)، مقسّمة إلى **٨ أجزاء مضغوطة** كل جزء دون ٢٠ م.ب، مع ملف فهرس.

A complete copy of the Islamic encyclopedias library published free at Zad Academy: **214 PDF files** (948 books in 59 encyclopedias, 21,753 pages), split into **8 zip parts**, each under 20 MiB, plus an index file.

- عدد الملفات الأصلية · PDF files: ٢١٤ / 214
- عدد الأجزاء · Zip parts: ٨ / 8
- الحجم الكلي · Total size: ١٤٠٬٣٨٧٬٠٧٠ بايت (١٣٣٫٩ م.ب / 133.9 MiB)
- البصمات · Checksums: SHA-256 لكل جزء أدناه، ولكل ملف داخلي في `partNN.SHA256SUMS.txt` داخل كل جزء.

---

## الأجزاء وبصماتها (SHA-256) · Parts and checksums

| الجزء · Part | الملفات · Files | البايتات · Bytes | SHA-256 |
|---|---|---|---|
| zad-library-2026-12-29.part01.zip | 44 | 20950532 | `dd54eba6c36f4c236b3051d69ed668be7e341e5ee48569a2630bb01878eb79a5` |
| zad-library-2026-12-29.part02.zip | 54 | 20827433 | `bbb281138d3250f24cea846d2ead2cfecc49aff800f5cb1182c9cb3728902547` |
| zad-library-2026-12-29.part03.zip | 35 | 20832852 | `373b38da531a55168ec040fbfb7110a6a1b4fbae420ca0078dce1f18bc2adc63` |
| zad-library-2026-12-29.part04.zip | 15 | 18543097 | `ac73c9d21834e0efa10f581361fb423688a4f9e0d5083b258a5f5030d4c85715` |
| zad-library-2026-12-29.part05.zip | 5 | 19737172 | `8d8f644b88f2fac15fa5b1b3324a4508015df658bcf7e1207ead1e82891818f6` |
| zad-library-2026-12-29.part06.zip | 36 | 17457777 | `c46d91b331afb73f4741b324e710e9372d25382fa14dc8733f250da5befefaa3` |
| zad-library-2026-12-29.part07.zip | 24 | 18626253 | `f857c689776e591ac6ccd91e2a5fb968d7c57ab6cfc4646504a97712a88998b4` |
| zad-library-2026-12-29.part08.zip | 1 | 3411954 | `f726a42b84020982ed91786f8c098e85dbb34b1e019eb0294a3ec039575c313b` |

الملفات: العدد المذكور هو عدد ملفات PDF في الجزء، ويزيد عليه ملف `partNN.SHA256SUMS.txt` في كل جزء.

The file count is the number of PDF files in that part; each part also contains its `partNN.SHA256SUMS.txt`.

---

## كيف تُجمَّع المكتبة · How to assemble the library

الأجزاء الثمانية **ليست أجزاءً من أرشيف واحد**، بل ثمانية ملفات ZIP مستقلة، كل واحد منها يحوي مجموعة كاملة من ملفات PDF. جمعها في مجلد واحد يعطي المكتبة كاملة.

The eight parts are **not volumes of one split archive**. Each is an independent ZIP holding a complete set of PDF files. Extracting all eight into one folder gives the whole library.

```bash
mkdir zad-library-2026-12-29
cd zad-library-2026-12-29
for f in ../zad-library-2026-12-29.part0*.zip; do unzip -o "$f"; done
ls *.pdf | wc -l      # 214
```

التحقق · Verify:

```bash
# 1) بصمة كل جزء · each part's checksum
sha256sum zad-library-2026-12-29.part0*.zip

# 2) بصمة كل ملف داخل كل جزء · every file inside each part
for f in part0*.SHA256SUMS.txt; do sha256sum -c "$f"; done
```

ملف `zad-library-2026-12-29.INDEX.txt` فيه قائمة الأجزاء وبصماتها وأحجامها.

The `zad-library-2026-12-29.INDEX.txt` file lists the parts with their sizes and SHA-256 sums.

---

## الترخيص والحقوق · License and rights

هذه الكتب من تأليف وإعداد الشيخ أشرف سعد البصراطي الأزهري، وهي منشورة مجانًا للقراءة والتحميل على <https://zadacademy.online/mawso3at/>.

حقوق النشر محفوظة للمؤلف. يُسمح بالقراءة والتحميل والنسخ والتوزيع كما هي دون تعديل مع نسبة العمل إلى مؤلفه ومصدره. لا يجوز بيعها ولا تعديلها ولا إعادة نشرها بصيغة منسوبة إلى غير مؤلفها دون إذن كتابي منه.

هذه الشروط مطابقة لرخصة المشاع الإبداعي **CC BY-NC-ND 4.0** (نسبة العمل إلى المؤلف، غير تجاري، بلا اشتقاق): <https://creativecommons.org/licenses/by-nc-nd/4.0/>

These books are authored and prepared by Sheikh Ashraf Saad Al-Basrati Al-Azhari and are published free to read and download at <https://zadacademy.online/mawso3at/>.

Copyright remains with the author. You may read, download, copy and redistribute them unmodified, with attribution to the author and the source. You may not sell them, modify them, or republish them under another name without his written permission.

These terms match the Creative Commons **CC BY-NC-ND 4.0** license (attribution, non-commercial, no derivatives): <https://creativecommons.org/licenses/by-nc-nd/4.0/>

---

## ملاحظة · Note

هذا المستودع نسخة حفظ (backup) للمكتبة، وليس الموقع الرسمي. النسخة الحيّة والجديدة دائمًا على <https://zadacademy.online/mawso3at/>.

This repository is a backup copy of the library, not the official site. The live, always-current copy is at <https://zadacademy.online/mawso3at/>.
