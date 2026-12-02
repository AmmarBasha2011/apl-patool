# مكتبة patool للغة APL

التعامل مع الأرشيفات. كلمات عربية للغة APL تلف حزمة Python الحقيقية `patoolib`.

## التثبيت

```
عمار مكتبة تحميل patool
```

أو من داخل مشروعك:

```apl
استورد patoolib
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `patoolib`، فلازم تكون متسطبة:

```
pip install patool
```

## الكلمات اللي بتضيفها

**238 عنصراً عربياً** (الدوال: 233، الثوابت: 5).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `باتول_إنشاء_ارتشيف` | `patoolib.create_archive` | دالة |
| `باتول_بروجرامس_إنشاء_سينجليفيل_ستاندارد` | `patoolib.programs.create_singlefile_standard` | دالة |
| `باتول_بروجرامس_ار_إنشاء_ار` | `patoolib.programs.ar.create_ar` | دالة |
| `باتول_بروجرامس_ار_قائمة_ار` | `patoolib.programs.ar.list_ar` | دالة |
| `باتول_بروجرامس_ار_يكستراكت_ار` | `patoolib.programs.ar.extract_ar` | دالة |
| `باتول_بروجرامس_ارتشماج_تيست_تشم` | `patoolib.programs.archmage.test_chm` | دالة |
| `باتول_بروجرامس_ارتشماج_يكستراكت_تشم` | `patoolib.programs.archmage.extract_chm` | دالة |
| `باتول_بروجرامس_ارج_إنشاء_ارج` | `patoolib.programs.arj.create_arj` | دالة |
| `باتول_بروجرامس_ارج_تيست_ارج` | `patoolib.programs.arj.test_arj` | دالة |
| `باتول_بروجرامس_ارج_قائمة_ارج` | `patoolib.programs.arj.list_arj` | دالة |
| `باتول_بروجرامس_ارج_يكستراكت_ارج` | `patoolib.programs.arj.extract_arj` | دالة |
| `باتول_بروجرامس_ارك_إنشاء_ارك` | `patoolib.programs.arc.create_arc` | دالة |
| `باتول_بروجرامس_ارك_تيست_ارك` | `patoolib.programs.arc.test_arc` | دالة |
| `باتول_بروجرامس_ارك_قائمة_ارك` | `patoolib.programs.arc.list_arc` | دالة |
| `باتول_بروجرامس_ارك_يكستراكت_ارك` | `patoolib.programs.arc.extract_arc` | دالة |
| `باتول_بروجرامس_اضمم_إنشاء_اضمم` | `patoolib.programs.zip.create_zip` | دالة |
| `باتول_بروجرامس_اضمم_تيست_اضمم` | `patoolib.programs.zip.test_zip` | دالة |
| `باتول_بروجرامس_ب_7_اضمم_إنشاء_7_ز` | `patoolib.programs.p7zip.create_7z` | دالة |
| `باتول_بروجرامس_ب_7_اضمم_إنشاء_اضمم` | `patoolib.programs.p7zip.create_zip` | دالة |
| `باتول_بروجرامس_ب_7_اضمم_إنشاء_بزيب_2` | `patoolib.programs.p7zip.create_bzip2` | دالة |
| `باتول_بروجرامس_ب_7_اضمم_إنشاء_جزيب` | `patoolib.programs.p7zip.create_gzip` | دالة |
| `باتول_بروجرامس_ب_7_اضمم_إنشاء_كسز` | `patoolib.programs.p7zip.create_xz` | دالة |
| `باتول_بروجرامس_ب_7_اضمم_إنشاء_ويم` | `patoolib.programs.p7zip.create_wim` | دالة |
| `باتول_بروجرامس_ب_7_اضمم_تيست_7_ز` | `patoolib.programs.p7zip.test_7z` | دالة |
| `باتول_بروجرامس_ب_7_اضمم_قائمة_7_ز` | `patoolib.programs.p7zip.list_7z` | دالة |
| `باتول_بروجرامس_ب_7_اضمم_يكستراكت_7_ز` | `patoolib.programs.p7zip.extract_7z` | دالة |
| `باتول_بروجرامس_ب_7_اضمم_يكستراكت_7_ز_سينجليفيل` | `patoolib.programs.p7zip.extract_7z_singlefile` | دالة |
| `باتول_بروجرامس_ب_7_رزيب_تيست_7_ز` | `patoolib.programs.p7rzip.test_7z` | دالة |
| `باتول_بروجرامس_ب_7_رزيب_قائمة_7_ز` | `patoolib.programs.p7rzip.list_7z` | دالة |
| `باتول_بروجرامس_ب_7_رزيب_يكستراكت_7_ز` | `patoolib.programs.p7rzip.extract_7z` | دالة |
| `باتول_بروجرامس_بزيب_2_إنشاء_بزيب_2` | `patoolib.programs.bzip2.create_bzip2` | دالة |
| `باتول_بروجرامس_بزيب_3_إنشاء_بزيب_3` | `patoolib.programs.bzip3.create_bzip3` | دالة |
| `باتول_بروجرامس_بي_بز_2_إنشاء_بزيب_2` | `patoolib.programs.py_bz2.create_bzip2` | دالة |
| `باتول_بروجرامس_بي_بز_2_يكستراكت_بزيب_2` | `patoolib.programs.py_bz2.extract_bzip2` | دالة |
| `باتول_بروجرامس_بي_تارفيل_إنشاء_تار` | `patoolib.programs.py_tarfile.create_tar` | دالة |
| `باتول_بروجرامس_بي_تارفيل_جلب_تار_نمط` | `patoolib.programs.py_tarfile.get_tar_mode` | دالة |
| `باتول_بروجرامس_بي_تارفيل_ساف_يكستراكت` | `patoolib.programs.py_tarfile.safe_extract` | دالة |
| `باتول_بروجرامس_بي_تارفيل_قائمة_تار` | `patoolib.programs.py_tarfile.list_tar` | دالة |
| `باتول_بروجرامس_بي_تارفيل_يكستراكت_تار` | `patoolib.programs.py_tarfile.extract_tar` | دالة |
| `باتول_بروجرامس_بي_جزيب_إنشاء_جزيب` | `patoolib.programs.py_gzip.create_gzip` | دالة |
| `باتول_بروجرامس_بي_جزيب_يكستراكت_جزيب` | `patoolib.programs.py_gzip.extract_gzip` | دالة |
| `باتول_بروجرامس_بي_زستد_إنشاء_زستد` | `patoolib.programs.py_zstd.create_zstd` | دالة |
| `باتول_بروجرامس_بي_زستد_يكستراكت_زستد` | `patoolib.programs.py_zstd.extract_zstd` | دالة |
| `باتول_بروجرامس_بي_زيبفيل_إنشاء_اضمم` | `patoolib.programs.py_zipfile.create_zip` | دالة |
| `باتول_بروجرامس_بي_زيبفيل_اكتب_ديريكتوري` | `patoolib.programs.py_zipfile.write_directory` | دالة |
| `باتول_بروجرامس_بي_زيبفيل_قائمة_اضمم` | `patoolib.programs.py_zipfile.list_zip` | دالة |
| `باتول_بروجرامس_بي_زيبفيل_يكستراكت_اضمم` | `patoolib.programs.py_zipfile.extract_zip` | دالة |
| `باتول_بروجرامس_بي_لزما_إنشاء_كسز` | `patoolib.programs.py_lzma.create_xz` | دالة |
| `باتول_بروجرامس_بي_لزما_إنشاء_لزما` | `patoolib.programs.py_lzma.create_lzma` | دالة |
| `باتول_بروجرامس_بي_لزما_يكستراكت_كسز` | `patoolib.programs.py_lzma.extract_xz` | دالة |
| `باتول_بروجرامس_بي_لزما_يكستراكت_لزما` | `patoolib.programs.py_lzma.extract_lzma` | دالة |
| `باتول_بروجرامس_بي_يتشو_ستريبيكست` | `patoolib.programs.py_echo.stripext` | دالة |
| `باتول_بروجرامس_بي_يتشو_قائمة_اب` | `patoolib.programs.py_echo.list_ape` | دالة |
| `باتول_بروجرامس_بي_يتشو_قائمة_بزيب_2` | `patoolib.programs.py_echo.list_bzip2` | دالة |
| `باتول_بروجرامس_تار_إنشاء_تار` | `patoolib.programs.tar.create_tar` | دالة |
| `باتول_بروجرامس_تار_قائمة_تار` | `patoolib.programs.tar.list_tar` | دالة |
| `باتول_بروجرامس_تار_يكستراكت_تار` | `patoolib.programs.tar.extract_tar` | دالة |
| `باتول_بروجرامس_تشمليب_يكستراكت_تشم` | `patoolib.programs.chmlib.extract_chm` | دالة |
| `باتول_بروجرامس_تيست_سينجليفيل_ستاندارد` | `patoolib.programs.test_singlefile_standard` | دالة |
| `باتول_بروجرامس_جار_قائمة_اضمم` | `patoolib.programs.jar.list_zip` | دالة |
| `باتول_بروجرامس_جار_يكستراكت_اضمم` | `patoolib.programs.jar.extract_zip` | دالة |
| `باتول_بروجرامس_جزيب_إنشاء_جزيب` | `patoolib.programs.gzip.create_gzip` | دالة |
| `باتول_بروجرامس_جزيب_جلب_وريجينال_فيلينام` | `patoolib.programs.gzip.get_original_filename` | دالة |
| `باتول_بروجرامس_جزيب_قائمة_جزيب` | `patoolib.programs.gzip.list_gzip` | دالة |
| `باتول_بروجرامس_جزيب_يكستراكت_جزيب` | `patoolib.programs.gzip.extract_gzip` | دالة |
| `باتول_بروجرامس_جينيسويماج_إنشاء_يسو` | `patoolib.programs.genisoimage.create_iso` | دالة |
| `باتول_بروجرامس_دبكج_قائمة_ديب` | `patoolib.programs.dpkg.list_deb` | دالة |
| `باتول_بروجرامس_دبكج_يكستراكت_ديب` | `patoolib.programs.dpkg.extract_deb` | دالة |
| `باتول_بروجرامس_رار_إنشاء_رار` | `patoolib.programs.rar.create_rar` | دالة |
| `باتول_بروجرامس_رار_تيست_رار` | `patoolib.programs.rar.test_rar` | دالة |
| `باتول_بروجرامس_رار_قائمة_رار` | `patoolib.programs.rar.list_rar` | دالة |
| `باتول_بروجرامس_رار_يكستراكت_رار` | `patoolib.programs.rar.extract_rar` | دالة |
| `باتول_بروجرامس_ربم_2_كبيو_يكستراكت_ربم` | `patoolib.programs.rpm2cpio.extract_rpm` | دالة |
| `باتول_بروجرامس_ربم_تيست_ربم` | `patoolib.programs.rpm.test_rpm` | دالة |
| `باتول_بروجرامس_ربم_قائمة_ربم` | `patoolib.programs.rpm.list_rpm` | دالة |
| `باتول_بروجرامس_رزيب_إنشاء_رزيب` | `patoolib.programs.rzip.create_rzip` | دالة |
| `باتول_بروجرامس_رزيب_يكستراكت_رزيب` | `patoolib.programs.rzip.extract_rzip` | دالة |
| `باتول_بروجرامس_زباق_إنشاء_زباق` | `patoolib.programs.zpaq.create_zpaq` | دالة |
| `باتول_بروجرامس_زباق_قائمة_زباق` | `patoolib.programs.zpaq.list_zpaq` | دالة |
| `باتول_بروجرامس_زباق_يكستراكت_زباق` | `patoolib.programs.zpaq.extract_zpaq` | دالة |
| `باتول_بروجرامس_زباقفرانز_إنشاء_زباق` | `patoolib.programs.zpaqfranz.create_zpaq` | دالة |
| `باتول_بروجرامس_زباقفرانز_قائمة_زباق` | `patoolib.programs.zpaqfranz.list_zpaq` | دالة |
| `باتول_بروجرامس_زباقفرانز_يكستراكت_زباق` | `patoolib.programs.zpaqfranz.extract_zpaq` | دالة |
| `باتول_بروجرامس_زستد_إنشاء_زستد` | `patoolib.programs.zstd.create_zstd` | دالة |
| `باتول_بروجرامس_زستد_قائمة_زستد` | `patoolib.programs.zstd.list_zstd` | دالة |
| `باتول_بروجرامس_زو_إنشاء_زو` | `patoolib.programs.zoo.create_zoo` | دالة |
| `باتول_بروجرامس_زو_تيست_زو` | `patoolib.programs.zoo.test_zoo` | دالة |
| `باتول_بروجرامس_زو_قائمة_زو` | `patoolib.programs.zoo.list_zoo` | دالة |
| `باتول_بروجرامس_زو_يكستراكت_زو` | `patoolib.programs.zoo.extract_zoo` | دالة |
| `باتول_بروجرامس_زوبفلي_إنشاء_جزيب` | `patoolib.programs.zopfli.create_gzip` | دالة |
| `باتول_بروجرامس_ستار_إنشاء_تار` | `patoolib.programs.star.create_tar` | دالة |
| `باتول_بروجرامس_ستار_قائمة_تار` | `patoolib.programs.star.list_tar` | دالة |
| `باتول_بروجرامس_ستار_يكستراكت_تار` | `patoolib.programs.star.extract_tar` | دالة |
| `باتول_بروجرامس_شار_إنشاء_شار` | `patoolib.programs.shar.create_shar` | دالة |
| `باتول_بروجرامس_شورتين_إنشاء_شن` | `patoolib.programs.shorten.create_shn` | دالة |
| `باتول_بروجرامس_شورتين_يكستراكت_شن` | `patoolib.programs.shorten.extract_shn` | دالة |
| `باتول_بروجرامس_فك_الضم_تيست_اضمم` | `patoolib.programs.unzip.test_zip` | دالة |
| `باتول_بروجرامس_فك_الضم_قائمة_اضمم` | `patoolib.programs.unzip.list_zip` | دالة |
| `باتول_بروجرامس_فك_الضم_يكستراكت_اضمم` | `patoolib.programs.unzip.extract_zip` | دالة |
| `باتول_بروجرامس_فلاك_إنشاء_فلاك` | `patoolib.programs.flac.create_flac` | دالة |
| `باتول_بروجرامس_فلاك_تيست_فلاك` | `patoolib.programs.flac.test_flac` | دالة |
| `باتول_بروجرامس_فلاك_يكستراكت_فلاك` | `patoolib.programs.flac.extract_flac` | دالة |
| `باتول_بروجرامس_كابيكستراكت_تيست_كاب` | `patoolib.programs.cabextract.test_cab` | دالة |
| `باتول_بروجرامس_كابيكستراكت_قائمة_كاب` | `patoolib.programs.cabextract.list_cab` | دالة |
| `باتول_بروجرامس_كابيكستراكت_يكستراكت_كاب` | `patoolib.programs.cabextract.extract_cab` | دالة |
| `باتول_بروجرامس_كبيو_إنشاء_كبيو` | `patoolib.programs.cpio.create_cpio` | دالة |
| `باتول_بروجرامس_كبيو_قائمة_كبيو` | `patoolib.programs.cpio.list_cpio` | دالة |
| `باتول_بروجرامس_كبيو_يكستراكت_كبيو` | `patoolib.programs.cpio.extract_cpio` | دالة |
| `باتول_بروجرامس_كسدمس_تشيك_ارتشيف_يكست` | `patoolib.programs.xdms.check_archive_ext` | دالة |
| `باتول_بروجرامس_كسدمس_تيست_دمس` | `patoolib.programs.xdms.test_dms` | دالة |
| `باتول_بروجرامس_كسدمس_قائمة_دمس` | `patoolib.programs.xdms.list_dms` | دالة |
| `باتول_بروجرامس_كسدمس_يكستراكت_دمس` | `patoolib.programs.xdms.extract_dms` | دالة |
| `باتول_بروجرامس_كسز_إنشاء_كسز` | `patoolib.programs.xz.create_xz` | دالة |
| `باتول_بروجرامس_كسز_إنشاء_لزما` | `patoolib.programs.xz.create_lzma` | دالة |
| `باتول_بروجرامس_كسز_تيست_لزما` | `patoolib.programs.xz.test_lzma` | دالة |
| `باتول_بروجرامس_كسز_قائمة_كسز` | `patoolib.programs.xz.list_xz` | دالة |
| `باتول_بروجرامس_كسز_يكستراكت_لزما` | `patoolib.programs.xz.extract_lzma` | دالة |
| `باتول_بروجرامس_كلزيب_إنشاء_لزيب` | `patoolib.programs.clzip.create_lzip` | دالة |
| `باتول_بروجرامس_كومبريس_إنشاء_كومبريس` | `patoolib.programs.compress.create_compress` | دالة |
| `باتول_بروجرامس_لرزيب_إنشاء_لرزيب` | `patoolib.programs.lrzip.create_lrzip` | دالة |
| `باتول_بروجرامس_لرزيب_تيست_لرزيب` | `patoolib.programs.lrzip.test_lrzip` | دالة |
| `باتول_بروجرامس_لرزيب_يكستراكت_لرزيب` | `patoolib.programs.lrzip.extract_lrzip` | دالة |
| `باتول_بروجرامس_لز_4_قائمة_لز_4` | `patoolib.programs.lz4.list_lz4` | دالة |
| `باتول_بروجرامس_لزوب_إنشاء_لزوب` | `patoolib.programs.lzop.create_lzop` | دالة |
| `باتول_بروجرامس_لزوب_تيست_لزوب` | `patoolib.programs.lzop.test_lzop` | دالة |
| `باتول_بروجرامس_لزوب_قائمة_لزوب` | `patoolib.programs.lzop.list_lzop` | دالة |
| `باتول_بروجرامس_لكاب_إنشاء_كاب` | `patoolib.programs.lcab.create_cab` | دالة |
| `باتول_بروجرامس_لها_إنشاء_لزه` | `patoolib.programs.lha.create_lzh` | دالة |
| `باتول_بروجرامس_لها_تيست_لزه` | `patoolib.programs.lha.test_lzh` | دالة |
| `باتول_بروجرامس_لها_قائمة_لزه` | `patoolib.programs.lha.list_lzh` | دالة |
| `باتول_بروجرامس_لها_يكستراكت_لزه` | `patoolib.programs.lha.extract_lzh` | دالة |
| `باتول_بروجرامس_ماك_إنشاء_اب` | `patoolib.programs.mac.create_ape` | دالة |
| `باتول_بروجرامس_ماك_تيست_اب` | `patoolib.programs.mac.test_ape` | دالة |
| `باتول_بروجرامس_ماك_يكستراكت_اب` | `patoolib.programs.mac.extract_ape` | دالة |
| `باتول_بروجرامس_نومارتش_تيست_ارك` | `patoolib.programs.nomarch.test_arc` | دالة |
| `باتول_بروجرامس_نومارتش_قائمة_ارك` | `patoolib.programs.nomarch.list_arc` | دالة |
| `باتول_بروجرامس_نومارتش_يكستراكت_ارك` | `patoolib.programs.nomarch.extract_arc` | دالة |
| `باتول_بروجرامس_ونادف_قائمة_ادف` | `patoolib.programs.unadf.list_adf` | دالة |
| `باتول_بروجرامس_ونادف_يكستراكت_ادف` | `patoolib.programs.unadf.extract_adf` | دالة |
| `باتول_بروجرامس_وناك_تيست_اك` | `patoolib.programs.unace.test_ace` | دالة |
| `باتول_بروجرامس_وناك_قائمة_اك` | `patoolib.programs.unace.list_ace` | دالة |
| `باتول_بروجرامس_وناك_يكستراكت_اك` | `patoolib.programs.unace.extract_ace` | دالة |
| `باتول_بروجرامس_ونالز_قائمة_الزيب` | `patoolib.programs.unalz.list_alzip` | دالة |
| `باتول_بروجرامس_ونالز_يكستراكت_الزيب` | `patoolib.programs.unalz.extract_alzip` | دالة |
| `باتول_بروجرامس_ونشار_يكستراكت_شار` | `patoolib.programs.unshar.extract_shar` | دالة |
| `باتول_بروجرامس_ونكومبريس_يكستراكت_كومبريس` | `patoolib.programs.uncompress.extract_compress` | دالة |
| `باتول_بروجرامس_يسوينفو_قائمة_يسو` | `patoolib.programs.isoinfo.list_iso` | دالة |
| `باتول_بروجرامس_يكستراكت_سينجليفيل_ستاندارد` | `patoolib.programs.extract_singlefile_standard` | دالة |
| `باتول_تشيك_ارتشيف_فورمات` | `patoolib.check_archive_format` | دالة |
| `باتول_تشيك_بروجرام_كومبريسيون` | `patoolib.check_program_compression` | دالة |
| `باتول_تيست_ارتشيف` | `patoolib.test_archive` | دالة |
| `باتول_جد_ارتشيف_بروجرام` | `patoolib.find_archive_program` | دالة |
| `باتول_جلب_ارتشيف_فورمات` | `patoolib.get_archive_format` | دالة |
| `باتول_جلب_ارتشيف_كمدليست_فونك` | `patoolib.get_archive_cmdlist_func` | دالة |
| `باتول_جلب_باتول_بروجرام_مودول` | `patoolib.get_patool_program_module` | دالة |
| `باتول_ديف_ارتشيفيس` | `patoolib.diff_archives` | دالة |
| `باتول_ريباك_ارتشيف` | `patoolib.repack_archive` | دالة |
| `باتول_سجل_سترتيم` | `patoolib.log.strtime` | دالة |
| `باتول_سجل_سجل_خطأ` | `patoolib.log.log_error` | دالة |
| `باتول_سجل_سجل_معلومات` | `patoolib.log.log_info` | دالة |
| `باتول_سجل_سجل_وارنينج` | `patoolib.log.log_warning` | دالة |
| `باتول_سجل_سجل_ينتيرنال_خطأ` | `patoolib.log.log_internal_error` | دالة |
| `باتول_سجل_ينكود_ساف` | `patoolib.log.encode_safe` | دالة |
| `باتول_سجل_ينيت_تسجيل` | `patoolib.log.init_logging` | دالة |
| `باتول_سوبورتيد_فورماتس` | `patoolib.supported_formats` | دالة |
| `باتول_سيرتش_ارتشيف` | `patoolib.search_archive` | دالة |
| `باتول_شغّل_ارتشيف_كمدليست` | `patoolib.run_archive_cmdlist` | دالة |
| `باتول_فيليوتيل_تشدير` | `patoolib.fileutil.chdir` | دالة |
| `باتول_فيليوتيل_تشيك_ارتشيف_فيليليست` | `patoolib.fileutil.check_archive_filelist` | دالة |
| `باتول_فيليوتيل_تشيك_جديد_فيلينام` | `patoolib.fileutil.check_new_filename` | دالة |
| `باتول_فيليوتيل_تشيك_وريتابل_فيلينام` | `patoolib.fileutil.check_writable_filename` | دالة |
| `باتول_فيليوتيل_تشيك_يكسيستينج_فيلينام` | `patoolib.fileutil.check_existing_filename` | دالة |
| `باتول_فيليوتيل_تمبدير` | `patoolib.fileutil.tmpdir` | دالة |
| `باتول_فيليوتيل_جلب_حجم_ملف` | `patoolib.fileutil.get_filesize` | دالة |
| `باتول_فيليوتيل_جلب_سينجل_اوتفيل` | `patoolib.fileutil.get_single_outfile` | دالة |
| `باتول_فيليوتيل_رمتري` | `patoolib.fileutil.rmtree` | دالة |
| `باتول_فيليوتيل_رمتري_سجل_خطأ` | `patoolib.fileutil.rmtree_log_error` | دالة |
| `باتول_فيليوتيل_رمتري_سجل_يكسك` | `patoolib.fileutil.rmtree_log_exc` | دالة |
| `باتول_فيليوتيل_ستريبيكست` | `patoolib.fileutil.stripext` | دالة |
| `باتول_فيليوتيل_ضبط_نمط` | `patoolib.fileutil.set_mode` | دالة |
| `باتول_فيليوتيل_فونكنام` | `patoolib.fileutil.funcname` | دالة |
| `باتول_فيليوتيل_لينك_ور_انسخ` | `patoolib.fileutil.link_or_copy` | دالة |
| `باتول_فيليوتيل_ماك_دير_ريدابل` | `patoolib.fileutil.make_dir_readable` | دالة |
| `باتول_فيليوتيل_ماك_ملف_ريدابل` | `patoolib.fileutil.make_file_readable` | دالة |
| `باتول_فيليوتيل_ماك_وسير_ريدابل` | `patoolib.fileutil.make_user_readable` | دالة |
| `باتول_فيليوتيل_يس_سام_فيلينام` | `patoolib.fileutil.is_same_filename` | دالة |
| `باتول_فيليوتيل_يس_سام_ملف` | `patoolib.fileutil.is_same_file` | دالة |
| `باتول_فيليوتيل_يس_ويثين_ديريكتوري` | `patoolib.fileutil.is_within_directory` | دالة |
| `باتول_قائمة_ارتشيف` | `patoolib.list_archive` | دالة |
| `باتول_قائمة_فورماتس` | `patoolib.list_formats` | دالة |
| `باتول_كلي_إنشاء_ارجبارسير` | `patoolib.cli.create_argparser` | دالة |
| `باتول_كلي_شغّل_إنشاء` | `patoolib.cli.run_create` | دالة |
| `باتول_كلي_شغّل_تيست` | `patoolib.cli.run_test` | دالة |
| `باتول_كلي_شغّل_ديف` | `patoolib.cli.run_diff` | دالة |
| `باتول_كلي_شغّل_ريباك` | `patoolib.cli.run_repack` | دالة |
| `باتول_كلي_شغّل_سيرتش` | `patoolib.cli.run_search` | دالة |
| `باتول_كلي_شغّل_فورماتس` | `patoolib.cli.run_formats` | دالة |
| `باتول_كلي_شغّل_فيرسيون` | `patoolib.cli.run_version` | دالة |
| `باتول_كلي_شغّل_قائمة` | `patoolib.cli.run_list` | دالة |
| `باتول_كلي_شغّل_يكستراكت` | `patoolib.cli.run_extract` | دالة |
| `باتول_كلي_مين` | `patoolib.cli.main` | دالة |
| `باتول_كلي_مين_كلي` | `patoolib.cli.main_cli` | دالة |
| `باتول_كلينوب_اوتدير` | `patoolib.cleanup_outdir` | دالة |
| `باتول_موف_اوتدير_ورفان` | `patoolib.move_outdir_orphan` | دالة |
| `باتول_ميم_أضف_ميميتيب` | `patoolib.mime.add_mimetype` | دالة |
| `باتول_ميم_أضف_ميميدب_بيانات` | `patoolib.mime.add_mimedb_data` | دالة |
| `باتول_ميم_جلب_ملف_ميم_ينكودينج` | `patoolib.mime.get_file_mime_encoding` | دالة |
| `باتول_ميم_جويس_ميم_ملف` | `patoolib.mime.guess_mime_file` | دالة |
| `باتول_ميم_جويس_ميم_ملف_ميم` | `patoolib.mime.guess_mime_file_mime` | دالة |
| `باتول_ميم_جويس_ميم_ملف_نص` | `patoolib.mime.guess_mime_file_text` | دالة |
| `باتول_ميم_جويس_ميم_ميميدب` | `patoolib.mime.guess_mime_mimedb` | دالة |
| `باتول_ميم_ينيت_ميميدب` | `patoolib.mime.init_mimedb` | دالة |
| `باتول_وتيل_ألحق_إلى_مسار` | `patoolib.util.append_to_path` | دالة |
| `باتول_وتيل_ب_7_اضمم_سوبورتس_رار` | `patoolib.util.p7zip_supports_rar` | دالة |
| `باتول_وتيل_ب_7_اضمم_سوبورتس_كومبريس` | `patoolib.util.p7zip_supports_compress` | دالة |
| `باتول_وتيل_باتول_خطأ` | `patoolib.util.PatoolError` | دالة |
| `باتول_وتيل_باكتيك` | `patoolib.util.backtick` | دالة |
| `باتول_وتيل_جلب_ارك_فورمات` | `patoolib.util.get_arc_format` | دالة |
| `باتول_وتيل_جلب_بيزيب_ادون_دير` | `patoolib.util.get_peazip_addon_dir` | دالة |
| `باتول_وتيل_جلب_نت_7_ز_دير` | `patoolib.util.get_nt_7z_dir` | دالة |
| `باتول_وتيل_جلب_نت_بروجرام_دير` | `patoolib.util.get_nt_program_dir` | دالة |
| `باتول_وتيل_جلب_نت_ماك_دير` | `patoolib.util.get_nt_mac_dir` | دالة |
| `باتول_وتيل_جلب_نت_وينرار_دير` | `patoolib.util.get_nt_winrar_dir` | دالة |
| `باتول_وتيل_سترليست_ويث_ور` | `patoolib.util.strlist_with_or` | دالة |
| `باتول_وتيل_سيستيم_سيرتش_مسار` | `patoolib.util.system_search_path` | دالة |
| `باتول_وتيل_شغّل` | `patoolib.util.run` | دالة |
| `باتول_وتيل_شغّل_تشيكيد` | `patoolib.util.run_checked` | دالة |
| `باتول_وتيل_شغّل_وندير_بيثونو` | `patoolib.util.run_under_pythonw` | دالة |
| `باتول_وتيل_شيل_كوت` | `patoolib.util.shell_quote` | دالة |
| `باتول_وتيل_شيل_كوت_نت` | `patoolib.util.shell_quote_nt` | دالة |
| `باتول_وتيل_شيل_كوت_ونيكس` | `patoolib.util.shell_quote_unix` | دالة |
| `باتول_يس_ارتشيف` | `patoolib.is_archive` | دالة |
| `باتول_يكستراكت_ارتشيف` | `patoolib.extract_archive` | دالة |
| `باتول_بروجرامس_بي_بز_2_READ_SIZE_BYTES` | `patoolib.programs.py_bz2.READ_SIZE_BYTES` | ثابت |
| `باتول_بروجرامس_بي_جزيب_READ_SIZE_BYTES` | `patoolib.programs.py_gzip.READ_SIZE_BYTES` | ثابت |
| `باتول_بروجرامس_بي_زستد_READ_SIZE_BYTES` | `patoolib.programs.py_zstd.READ_SIZE_BYTES` | ثابت |
| `باتول_بروجرامس_بي_زيبفيل_READ_SIZE_BYTES` | `patoolib.programs.py_zipfile.READ_SIZE_BYTES` | ثابت |
| `باتول_بروجرامس_بي_لزما_READ_SIZE_BYTES` | `patoolib.programs.py_lzma.READ_SIZE_BYTES` | ثابت |
