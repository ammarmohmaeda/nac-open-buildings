# مباني العاصمة الإدارية الجديدة من Google Open Buildings

صفحة مشروع ثابتة (HTML وCSS بدون مكتبات خارجية) تعرض حصر مباني فوق العاصمة الإدارية باستخدام
طبقة Google Open Buildings v3، بحد ثقة ٠٫٧ أو أعلى.

الموقع: https://ammarmohmaeda.github.io/nac-open-buildings/

## أهم الأرقام

- ٣٧٬٤٩٢ مبنى بثقة ٠٫٧ أو أعلى (من ٤٤٬٦٢٨ بصمة بكل درجات الثقة).
- ٩٫٠١ كم² إجمالي مساحة البصمات، حوالي ٢٫٧٪ من مساحة المنطقة.
- وسيط مساحة المبنى ٧٨ م².
- ١١٤ مبنى لكل كم².

## البيانات

Google Open Buildings v3 (Google Research)، ملفات البصمات العامة
gs://open-buildings-data/v3/polygons_s2_level_6_gzip_no_header، والطبقة داخل Earth Engine:
GOOGLE/Research/open-buildings/v3/polygons.

## ملاحظة التصدير

المنطقة فيها ٣٧٬٤٩٢ مبنى، وتصدير Shapefile من Earth Engine محدود بعدد معالم صغير، فالأفضل GeoJSON أو CSV
أو التقسيم على مربعات. التفاصيل في الصفحة.

## الملفات

- index.html الصفحة

- img/buildings_map.jpg خريطة البصمات
