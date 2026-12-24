# Notices

Y01 INK is a modified version of **Tachiyomi 0.15.3**, Copyright the Tachiyomi contributors and Javier Tomás, licensed under the
[Apache License 2.0](licenses/Apache-2.0.txt). Many of its files were changed, among them the name, the icons, the About screen, the
website sources and the updates of the app. Y01 INK is independent; the developers of Tachiyomi have not made, reviewed or endorsed it.

The Apache License 2.0 allows the distribution of modified versions as an app without their source code. The changes made for Y01 INK are
not published. The licences below apply to the parts that they name, and nothing here restricts the rights that they give you.

## Parts whose source code you can get

These parts are used unchanged. Their licences ask that you are told where their source code is.

| Part | Licence | Source code |
| --- | --- | --- |
| image-decoder, commit `fbd6601` | [MPL 2.0](licenses/MPL-2.0.txt) | https://github.com/mihonapp/image-decoder/tree/fbd6601 |
| libheif 1.13.0, inside image-decoder | [LGPL 3.0](licenses/LGPL-3.0.txt), [GPL 3.0](licenses/GPL-3.0.txt) | https://github.com/strukturag/libheif/tree/v1.13.0 |
| libde265 1.0.9, inside image-decoder | [LGPL 3.0](licenses/LGPL-3.0.txt), [GPL 3.0](licenses/GPL-3.0.txt) | https://github.com/strukturag/libde265/tree/v1.0.9 |
| Public Suffix List, inside OkHttp | [MPL 2.0](licenses/MPL-2.0.txt) | https://publicsuffix.org/list/public_suffix_list.dat |

libheif and libde265 are part of the library file `libimagedecoder.so`, which the app loads when it runs. You may change them, build
image-decoder again from the source code above and put the result in place of that file. You may also examine the app as far as you need to find
faults in such a change.

## Other native parts

| Part | Licence |
| --- | --- |
| dav1d, libjxl, libwebp, libpng, Little CMS, inside image-decoder | [dav1d](licenses/dav1d.txt), [libjxl](licenses/libjxl.txt), [libwebp](licenses/libwebp.txt), [libpng](licenses/libpng.txt), [Little CMS](licenses/lcms.txt) |
| libjpeg-turbo, inside image-decoder. This software is based in part on the work of the Independent JPEG Group | [libjpeg-turbo](licenses/libjpeg-turbo.txt) |
| BoringSSL, inside Conscrypt. This product includes software developed by the OpenSSL Project for use in the OpenSSL Toolkit (http://www.openssl.org/) and cryptographic software written by Eric Young (eay@cryptsoft.com) | [BoringSSL](licenses/boringssl.txt) |
| QuickJS, inside quickjs-android | [QuickJS](licenses/quickjs.txt) |
| junrar | [UnRAR licence](licenses/UnRAR.txt): its code may not be used to develop an archiver that is compatible with RAR |

## Libraries

The app shows the same list with the full licence texts under **More → About → Open source licenses**.

| Library | Version | Licence |
| --- | --- | --- |
| [androidx.activity:activity](https://developer.android.com/jetpack/androidx/releases/activity#1.8.2) | 1.8.2 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [androidx.activity:activity-compose](https://developer.android.com/jetpack/androidx/releases/activity#1.8.2) | 1.8.2 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [androidx.activity:activity-ktx](https://developer.android.com/jetpack/androidx/releases/activity#1.8.2) | 1.8.2 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [androidx.annotation:annotation-experimental](https://developer.android.com/jetpack/androidx/releases/annotation#1.3.0) | 1.3.0 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [androidx.annotation:annotation-jvm](https://developer.android.com/jetpack/androidx/releases/annotation#1.7.1) | 1.7.1 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [androidx.appcompat:appcompat](https://developer.android.com/jetpack/androidx/releases/appcompat#1.6.1) | 1.6.1 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [androidx.appcompat:appcompat-resources](https://developer.android.com/jetpack/androidx/releases/appcompat#1.6.1) | 1.6.1 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [androidx.arch.core:core-common](https://developer.android.com/jetpack/androidx/releases/arch-core#2.2.0) | 2.2.0 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [androidx.arch.core:core-runtime](https://developer.android.com/jetpack/androidx/releases/arch-core#2.2.0) | 2.2.0 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [androidx.autofill:autofill](https://developer.android.com/jetpack/androidx) | 1.0.0 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [androidx.biometric:biometric](https://developer.android.com/jetpack/androidx/releases/biometric#1.2.0-alpha05) | 1.2.0-alpha05 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [androidx.biometric:biometric-ktx](https://developer.android.com/jetpack/androidx/releases/biometric#1.2.0-alpha05) | 1.2.0-alpha05 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [androidx.cardview:cardview](http://developer.android.com/tools/extras/support-library.html) | 1.0.0 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [androidx.collection:collection-jvm](https://developer.android.com/jetpack/androidx/releases/collection#1.4.0-beta02) | 1.4.0-beta02 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [androidx.collection:collection-ktx](https://developer.android.com/jetpack/androidx/releases/collection#1.4.0-beta02) | 1.4.0-beta02 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [androidx.compose.animation:animation-android](https://developer.android.com/jetpack/androidx/releases/compose-animation#1.6.0-beta03) | 1.6.0-beta03 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [androidx.compose.animation:animation-core-android](https://developer.android.com/jetpack/androidx/releases/compose-animation#1.6.0-beta03) | 1.6.0-beta03 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [androidx.compose.animation:animation-graphics-android](https://developer.android.com/jetpack/androidx/releases/compose-animation#1.6.0-beta03) | 1.6.0-beta03 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [androidx.compose.foundation:foundation-android](https://developer.android.com/jetpack/androidx/releases/compose-foundation#1.6.0-beta03) | 1.6.0-beta03 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [androidx.compose.foundation:foundation-layout-android](https://developer.android.com/jetpack/androidx/releases/compose-foundation#1.6.0-beta03) | 1.6.0-beta03 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [androidx.compose.material3:material3-android](https://developer.android.com/jetpack/androidx/releases/compose-material3#1.2.0-beta01) | 1.2.0-beta01 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [androidx.compose.material:material-android](https://developer.android.com/jetpack/androidx/releases/compose-material#1.6.0-beta03) | 1.6.0-beta03 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [androidx.compose.material:material-icons-core-android](https://developer.android.com/jetpack/androidx/releases/compose-material#1.6.0-beta03) | 1.6.0-beta03 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [androidx.compose.material:material-icons-extended-android](https://developer.android.com/jetpack/androidx/releases/compose-material#1.6.0-beta03) | 1.6.0-beta03 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [androidx.compose.material:material-ripple-android](https://developer.android.com/jetpack/androidx/releases/compose-material#1.6.0-beta03) | 1.6.0-beta03 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [androidx.compose.runtime:runtime-android](https://developer.android.com/jetpack/androidx/releases/compose-runtime#1.6.0-beta03) | 1.6.0-beta03 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [androidx.compose.runtime:runtime-saveable-android](https://developer.android.com/jetpack/androidx/releases/compose-runtime#1.6.0-beta03) | 1.6.0-beta03 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [androidx.compose.ui:ui-android](https://developer.android.com/jetpack/androidx/releases/compose-ui#1.6.0-beta03) | 1.6.0-beta03 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [androidx.compose.ui:ui-geometry-android](https://developer.android.com/jetpack/androidx/releases/compose-ui#1.6.0-beta03) | 1.6.0-beta03 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [androidx.compose.ui:ui-graphics-android](https://developer.android.com/jetpack/androidx/releases/compose-ui#1.6.0-beta03) | 1.6.0-beta03 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [androidx.compose.ui:ui-text-android](https://developer.android.com/jetpack/androidx/releases/compose-ui#1.6.0-beta03) | 1.6.0-beta03 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [androidx.compose.ui:ui-tooling-preview-android](https://developer.android.com/jetpack/androidx/releases/compose-ui#1.6.0-beta03) | 1.6.0-beta03 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [androidx.compose.ui:ui-unit-android](https://developer.android.com/jetpack/androidx/releases/compose-ui#1.6.0-beta03) | 1.6.0-beta03 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [androidx.compose.ui:ui-util-android](https://developer.android.com/jetpack/androidx/releases/compose-ui#1.6.0-beta03) | 1.6.0-beta03 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [androidx.concurrent:concurrent-futures](https://developer.android.com/topic/libraries/architecture/index.html) | 1.1.0 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [androidx.constraintlayout:constraintlayout](http://tools.android.com) | 2.1.4 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [androidx.constraintlayout:constraintlayout-core](http://tools.android.com) | 1.0.4 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [androidx.coordinatorlayout:coordinatorlayout](https://developer.android.com/jetpack/androidx) | 1.1.0 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [androidx.core:core](https://developer.android.com/jetpack/androidx/releases/core#1.12.0) | 1.12.0 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [androidx.core:core-ktx](https://developer.android.com/jetpack/androidx/releases/core#1.12.0) | 1.12.0 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [androidx.core:core-remoteviews](https://developer.android.com/jetpack/androidx/releases/core#1.0.0) | 1.0.0 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [androidx.core:core-splashscreen](https://developer.android.com/jetpack/androidx/releases/core#1.0.1) | 1.0.1 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [androidx.cursoradapter:cursoradapter](http://developer.android.com/tools/extras/support-library.html) | 1.0.0 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [androidx.customview:customview](https://developer.android.com/jetpack/androidx) | 1.1.0 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [androidx.customview:customview-poolingcontainer](https://developer.android.com/jetpack/androidx/releases/customview#1.0.0) | 1.0.0 | [Apache-2.0](licenses/Apache-2.0.txt) |
| androidx.databinding:viewbinding | 8.2.1 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [androidx.datastore:datastore](https://developer.android.com/jetpack/androidx/releases/datastore#1.0.0) | 1.0.0 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [androidx.datastore:datastore-core](https://developer.android.com/jetpack/androidx/releases/datastore#1.0.0) | 1.0.0 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [androidx.datastore:datastore-preferences](https://developer.android.com/jetpack/androidx/releases/datastore#1.0.0) | 1.0.0 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [androidx.datastore:datastore-preferences-core](https://developer.android.com/jetpack/androidx/releases/datastore#1.0.0) | 1.0.0 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [androidx.documentfile:documentfile](http://developer.android.com/tools/extras/support-library.html) | 1.0.0 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [androidx.drawerlayout:drawerlayout](https://developer.android.com/jetpack/androidx) | 1.1.1 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [androidx.dynamicanimation:dynamicanimation](http://developer.android.com/tools/extras/support-library.html) | 1.0.0 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [androidx.emoji2:emoji2](https://developer.android.com/jetpack/androidx/releases/emoji2#1.3.0) | 1.3.0 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [androidx.emoji2:emoji2-views-helper](https://developer.android.com/jetpack/androidx/releases/emoji2#1.3.0) | 1.3.0 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [androidx.exifinterface:exifinterface](https://developer.android.com/jetpack/androidx/releases/exifinterface#1.3.6) | 1.3.6 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [androidx.fragment:fragment](https://developer.android.com/jetpack/androidx/releases/fragment#1.3.6) | 1.3.6 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [androidx.fragment:fragment-ktx](https://developer.android.com/jetpack/androidx/releases/fragment#1.3.6) | 1.3.6 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [androidx.glance:glance](https://developer.android.com/jetpack/androidx/releases/glance#1.0.0) | 1.0.0 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [androidx.glance:glance-appwidget](https://developer.android.com/jetpack/androidx/releases/glance#1.0.0) | 1.0.0 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [androidx.interpolator:interpolator](http://developer.android.com/tools/extras/support-library.html) | 1.0.0 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [androidx.legacy:legacy-support-core-utils](http://developer.android.com/tools/extras/support-library.html) | 1.0.0 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [androidx.lifecycle:lifecycle-common](https://developer.android.com/jetpack/androidx/releases/lifecycle#2.6.2) | 2.6.2 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [androidx.lifecycle:lifecycle-common-java8](https://developer.android.com/jetpack/androidx/releases/lifecycle#2.6.2) | 2.6.2 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [androidx.lifecycle:lifecycle-livedata](https://developer.android.com/jetpack/androidx/releases/lifecycle#2.6.2) | 2.6.2 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [androidx.lifecycle:lifecycle-livedata-core](https://developer.android.com/jetpack/androidx/releases/lifecycle#2.6.2) | 2.6.2 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [androidx.lifecycle:lifecycle-livedata-core-ktx](https://developer.android.com/jetpack/androidx/releases/lifecycle#2.6.2) | 2.6.2 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [androidx.lifecycle:lifecycle-livedata-ktx](https://developer.android.com/jetpack/androidx/releases/lifecycle#2.6.2) | 2.6.2 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [androidx.lifecycle:lifecycle-process](https://developer.android.com/jetpack/androidx/releases/lifecycle#2.6.2) | 2.6.2 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [androidx.lifecycle:lifecycle-runtime](https://developer.android.com/jetpack/androidx/releases/lifecycle#2.6.2) | 2.6.2 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [androidx.lifecycle:lifecycle-runtime-ktx](https://developer.android.com/jetpack/androidx/releases/lifecycle#2.6.2) | 2.6.2 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [androidx.lifecycle:lifecycle-service](https://developer.android.com/jetpack/androidx/releases/lifecycle#2.6.2) | 2.6.2 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [androidx.lifecycle:lifecycle-viewmodel](https://developer.android.com/jetpack/androidx/releases/lifecycle#2.6.2) | 2.6.2 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [androidx.lifecycle:lifecycle-viewmodel-compose](https://developer.android.com/jetpack/androidx/releases/lifecycle#2.6.2) | 2.6.2 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [androidx.lifecycle:lifecycle-viewmodel-ktx](https://developer.android.com/jetpack/androidx/releases/lifecycle#2.6.2) | 2.6.2 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [androidx.lifecycle:lifecycle-viewmodel-savedstate](https://developer.android.com/jetpack/androidx/releases/lifecycle#2.6.2) | 2.6.2 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [androidx.loader:loader](http://developer.android.com/tools/extras/support-library.html) | 1.0.0 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [androidx.localbroadcastmanager:localbroadcastmanager](http://developer.android.com/tools/extras/support-library.html) | 1.0.0 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [androidx.paging:paging-common](https://developer.android.com/jetpack/androidx/releases/paging#3.2.1) | 3.2.1 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [androidx.paging:paging-common-ktx](https://developer.android.com/jetpack/androidx/releases/paging#3.2.1) | 3.2.1 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [androidx.paging:paging-compose](https://developer.android.com/jetpack/androidx/releases/paging#3.2.1) | 3.2.1 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [androidx.paging:paging-runtime](https://developer.android.com/jetpack/androidx/releases/paging#3.2.1) | 3.2.1 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [androidx.preference:preference](https://developer.android.com/jetpack/androidx/releases/preference#1.2.1) | 1.2.1 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [androidx.preference:preference-ktx](https://developer.android.com/jetpack/androidx/releases/preference#1.2.1) | 1.2.1 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [androidx.print:print](http://developer.android.com/tools/extras/support-library.html) | 1.0.0 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [androidx.profileinstaller:profileinstaller](https://developer.android.com/jetpack/androidx/releases/profileinstaller#1.3.1) | 1.3.1 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [androidx.recyclerview:recyclerview](https://developer.android.com/jetpack/androidx/releases/recyclerview#1.3.2) | 1.3.2 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [androidx.resourceinspection:resourceinspection-annotation](https://developer.android.com/jetpack/androidx/releases/resourceinspection#1.0.1) | 1.0.1 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [androidx.room:room-common](https://developer.android.com/jetpack/androidx/releases/room#2.5.0) | 2.5.0 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [androidx.room:room-ktx](https://developer.android.com/jetpack/androidx/releases/room#2.5.0) | 2.5.0 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [androidx.room:room-runtime](https://developer.android.com/jetpack/androidx/releases/room#2.5.0) | 2.5.0 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [androidx.savedstate:savedstate](https://developer.android.com/jetpack/androidx/releases/savedstate#1.2.1) | 1.2.1 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [androidx.savedstate:savedstate-ktx](https://developer.android.com/jetpack/androidx/releases/savedstate#1.2.1) | 1.2.1 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [androidx.slidingpanelayout:slidingpanelayout](https://developer.android.com/jetpack/androidx/releases/slidingpanelayout#1.2.0) | 1.2.0 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [androidx.sqlite:sqlite](https://developer.android.com/jetpack/androidx/releases/sqlite#2.4.0) | 2.4.0 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [androidx.sqlite:sqlite-framework](https://developer.android.com/jetpack/androidx/releases/sqlite#2.4.0) | 2.4.0 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [androidx.sqlite:sqlite-ktx](https://developer.android.com/jetpack/androidx/releases/sqlite#2.4.0) | 2.4.0 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [androidx.startup:startup-runtime](https://developer.android.com/jetpack/androidx/releases/startup#1.1.1) | 1.1.1 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [androidx.tracing:tracing](https://developer.android.com/jetpack/androidx/releases/tracing#1.0.0) | 1.0.0 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [androidx.transition:transition](https://developer.android.com/jetpack/androidx/releases/transition#1.4.1) | 1.4.1 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [androidx.vectordrawable:vectordrawable](https://developer.android.com/jetpack/androidx) | 1.1.0 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [androidx.vectordrawable:vectordrawable-animated](https://developer.android.com/jetpack/androidx) | 1.1.0 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [androidx.versionedparcelable:versionedparcelable](http://developer.android.com/tools/extras/support-library.html) | 1.1.1 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [androidx.viewpager2:viewpager2](https://developer.android.com/jetpack/androidx/releases/viewpager2#1.1.0-beta02) | 1.1.0-beta02 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [androidx.viewpager:viewpager](https://developer.android.com/jetpack/androidx/releases/viewpager#1.1.0-alpha01) | 1.1.0-alpha01 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [androidx.window:window](https://developer.android.com/jetpack/androidx/releases/window#1.0.0) | 1.0.0 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [androidx.work:work-runtime](https://developer.android.com/jetpack/androidx/releases/work#2.9.0) | 2.9.0 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [androidx.work:work-runtime-ktx](https://developer.android.com/jetpack/androidx/releases/work#2.9.0) | 2.9.0 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [app.cash.paging:paging-common-jvm](https://github.com/cashapp/multiplatform-paging/) | 3.1.1-0.3.1 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [app.cash.quickjs:quickjs-android](https://github.com/cashapp/quickjs-java/) | 0.9.2 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [app.cash.sqldelight:android-driver](https://github.com/cashapp/sqldelight/) | 2.0.0 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [app.cash.sqldelight:androidx-paging3-extensions-jvm](https://github.com/cashapp/sqldelight/) | 2.0.0 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [app.cash.sqldelight:async-extensions-jvm](https://github.com/cashapp/sqldelight/) | 2.0.0 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [app.cash.sqldelight:coroutines-extensions-jvm](https://github.com/cashapp/sqldelight/) | 2.0.0 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [app.cash.sqldelight:runtime-jvm](https://github.com/cashapp/sqldelight/) | 2.0.0 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [cafe.adriel.voyager:voyager-core-android](https://github.com/adrielcafe/voyager) | 1.0.0 | [MIT](licenses/MIT.txt) |
| [cafe.adriel.voyager:voyager-navigator-android](https://github.com/adrielcafe/voyager) | 1.0.0 | [MIT](licenses/MIT.txt) |
| [cafe.adriel.voyager:voyager-screenmodel-android](https://github.com/adrielcafe/voyager) | 1.0.0 | [MIT](licenses/MIT.txt) |
| [cafe.adriel.voyager:voyager-tab-navigator-android](https://github.com/adrielcafe/voyager) | 1.0.0 | [MIT](licenses/MIT.txt) |
| [cafe.adriel.voyager:voyager-transitions-android](https://github.com/adrielcafe/voyager) | 1.0.0 | [MIT](licenses/MIT.txt) |
| [com.github.chrisbanes:PhotoView](https://github.com/Baseflow/PhotoView) | 2.3.0 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [com.github.gpanther:java-nat-sort](https://github.com/gpanther/java-nat-sort) | natural-comparator-1.1 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [com.github.junrar:junrar](https://github.com/junrar/junrar) | 7.5.5 | [UnRAR](licenses/UnRAR.txt) |
| [com.github.mihonapp:image-decoder](https://github.com/mihonapp/image-decoder/tree/fbd6601) | fbd6601 | [MPL-2.0](licenses/MPL-2.0.txt) |
| [com.github.requery:sqlite-android](https://github.com/requery/sqlite-android/) | 3.43.0 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [com.github.tachiyomiorg:DirectionalViewPager](https://github.com/tachiyomiorg/DirectionalViewPager) | 1.0.0 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [com.github.tachiyomiorg:subsampling-scale-image-view](https://github.com/tachiyomiorg/subsampling-scale-image-view) | 7e57335 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [com.github.tachiyomiorg:unifile](https://github.com/tachiyomiorg/UniFile) | 7c257e1c64 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [com.google.accompanist:accompanist-drawablepainter](https://github.com/google/accompanist/) | 0.32.0 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [com.google.accompanist:accompanist-systemuicontroller](https://github.com/google/accompanist/) | 0.33.2-alpha | [Apache-2.0](licenses/Apache-2.0.txt) |
| [com.google.accompanist:accompanist-webview](https://github.com/google/accompanist/) | 0.33.2-alpha | [Apache-2.0](licenses/Apache-2.0.txt) |
| [com.google.android.material:material](https://github.com/material-components/material-components-android) | 1.11.0 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [com.google.code.findbugs:jsr305](http://findbugs.sourceforge.net/) | 3.0.2 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [com.google.errorprone:error_prone_annotations](https://errorprone.info) | 2.15.0 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [com.google.guava:failureaccess](https://github.com/google/guava) | 1.0.1 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [com.google.guava:guava](https://github.com/google/guava) | 31.0.1-jre | [Apache-2.0](licenses/Apache-2.0.txt) |
| [com.google.guava:listenablefuture](https://github.com/google/guava) | 9999.0-empty-to-avoid-conflict-with-guava | [Apache-2.0](licenses/Apache-2.0.txt) |
| [com.google.j2objc:j2objc-annotations](https://github.com/google/j2objc/) | 1.3 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [com.halilibo.compose-richtext:richtext-commonmark-android](https://github.com/halilozercan/compose-richtext) | 0.20.0 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [com.halilibo.compose-richtext:richtext-ui-android](https://github.com/halilozercan/compose-richtext) | 0.20.0 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [com.halilibo.compose-richtext:richtext-ui-material3-android](https://github.com/halilozercan/compose-richtext) | 0.20.0 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [com.jakewharton:disklrucache](https://github.com/JakeWharton/DiskLruCache/) | 2.0.2 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [com.mikepenz:aboutlibraries-compose-m3-android](https://github.com/mikepenz/AboutLibraries) | 10.10.0 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [com.mikepenz:aboutlibraries-core-android](https://github.com/mikepenz/AboutLibraries) | 10.10.0 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [com.squareup.curtains:curtains](https://github.com/square/curtains/) | 1.2.4 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [com.squareup.leakcanary:leakcanary-android-utils](https://github.com/square/leakcanary/) | 2.13 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [com.squareup.leakcanary:plumber-android](https://github.com/square/leakcanary/) | 2.13 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [com.squareup.leakcanary:plumber-android-core](https://github.com/square/leakcanary/) | 2.13 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [com.squareup.leakcanary:shark-log](https://github.com/square/leakcanary/) | 2.13 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [com.squareup.logcat:logcat](https://github.com/square/logcat/) | 0.1 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [com.squareup.okhttp3:logging-interceptor](https://square.github.io/okhttp/) | 5.0.0-alpha.12 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [com.squareup.okhttp3:okhttp-brotli](https://square.github.io/okhttp/) | 5.0.0-alpha.12 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [com.squareup.okhttp3:okhttp-dnsoverhttps](https://square.github.io/okhttp/) | 5.0.0-alpha.12 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [com.squareup.okhttp3:okhttp-jvm](https://square.github.io/okhttp/) | 5.0.0-alpha.12 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [com.squareup.okio:okio-jvm](https://github.com/square/okio/) | 3.7.0 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [dev.chrisbanes.insetter:insetter](https://github.com/chrisbanes/insetter/) | 0.6.1 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [dev.icerock.moko:graphics-android](https://github.com/icerockdev/moko-graphics) | 0.9.0 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [dev.icerock.moko:parcelize-android](https://github.com/icerockdev/moko-parcelize) | 0.8.0 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [dev.icerock.moko:resources-android](https://github.com/icerockdev/moko-resources) | 0.23.0 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [dev.rikka.shizuku:aidl](https://github.com/RikkaApps/Shizuku-API) | 12.2.0 | [MIT](licenses/MIT.txt) |
| [dev.rikka.shizuku:api](https://github.com/RikkaApps/Shizuku-API) | 12.2.0 | [MIT](licenses/MIT.txt) |
| [dev.rikka.shizuku:provider](https://github.com/RikkaApps/Shizuku-API) | 12.2.0 | [MIT](licenses/MIT.txt) |
| [dev.rikka.shizuku:shared](https://github.com/RikkaApps/Shizuku-API) | 12.2.0 | [MIT](licenses/MIT.txt) |
| [FlexibleAdapter](https://github.com/arkon/FlexibleAdapter) | c8013533 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [Injekt](https://github.com/inorichi/injekt) | 65b0440 | [MIT](licenses/MIT.txt) |
| [io.coil-kt:coil](https://github.com/coil-kt/coil) | 2.5.0 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [io.coil-kt:coil-base](https://github.com/coil-kt/coil) | 2.5.0 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [io.coil-kt:coil-compose](https://github.com/coil-kt/coil) | 2.5.0 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [io.coil-kt:coil-compose-base](https://github.com/coil-kt/coil) | 2.5.0 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [io.coil-kt:coil-gif](https://github.com/coil-kt/coil) | 2.5.0 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [io.github.fornewid:material-motion-compose-core](https://github.com/fornewid/material-motion-compose/) | 1.1.0 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [io.github.pdvrieze.xmlutil:core-android](https://github.com/pdvrieze/xmlutil) | 0.86.3 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [io.github.pdvrieze.xmlutil:serialization-android](https://github.com/pdvrieze/xmlutil) | 0.86.3 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [io.reactivex:rxjava](https://github.com/ReactiveX/RxJava) | 1.3.8 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [me.saket.swipe:swipe](https://github.com/saket/swipe) | 1.2.0 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [org.brotli:dec](http://brotli.org) | 0.1.2 | [MIT](licenses/MIT.txt) |
| [org.checkerframework:checker-qual](https://checkerframework.org) | 3.12.0 | [MIT](licenses/MIT.txt) |
| [org.commonmark:commonmark](https://github.com/commonmark/commonmark-java) | 0.21.0 | [BSD-2-Clause](licenses/BSD-2-Clause.txt) |
| [org.commonmark:commonmark-ext-autolink](https://github.com/commonmark/commonmark-java) | 0.21.0 | [BSD-2-Clause](licenses/BSD-2-Clause.txt) |
| [org.commonmark:commonmark-ext-gfm-strikethrough](https://github.com/commonmark/commonmark-java) | 0.21.0 | [BSD-2-Clause](licenses/BSD-2-Clause.txt) |
| [org.commonmark:commonmark-ext-gfm-tables](https://github.com/commonmark/commonmark-java) | 0.21.0 | [BSD-2-Clause](licenses/BSD-2-Clause.txt) |
| [org.conscrypt:conscrypt-android](https://conscrypt.org/) | 2.5.2 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [org.jetbrains.kotlin:kotlin-android-extensions-runtime](https://kotlinlang.org/) | 1.8.20 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [org.jetbrains.kotlin:kotlin-bom](https://kotlinlang.org/) | 1.8.22 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [org.jetbrains.kotlin:kotlin-parcelize-runtime](https://kotlinlang.org/) | 1.8.20 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [org.jetbrains.kotlin:kotlin-reflect](https://kotlinlang.org/) | 1.9.22 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [org.jetbrains.kotlin:kotlin-stdlib](https://kotlinlang.org/) | 1.9.22 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [org.jetbrains.kotlin:kotlin-stdlib-jdk7](https://kotlinlang.org/) | 1.9.21 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [org.jetbrains.kotlin:kotlin-stdlib-jdk8](https://kotlinlang.org/) | 1.9.21 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [org.jetbrains.kotlinx:kotlinx-collections-immutable-jvm](https://github.com/Kotlin/kotlinx.collections.immutable) | 0.3.7 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [org.jetbrains.kotlinx:kotlinx-coroutines-android](https://github.com/Kotlin/kotlinx.coroutines) | 1.7.3 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [org.jetbrains.kotlinx:kotlinx-coroutines-bom](https://github.com/Kotlin/kotlinx.coroutines) | 1.7.3 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [org.jetbrains.kotlinx:kotlinx-coroutines-core-jvm](https://github.com/Kotlin/kotlinx.coroutines) | 1.7.3 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [org.jetbrains.kotlinx:kotlinx-coroutines-guava](https://github.com/Kotlin/kotlinx.coroutines) | 1.7.3 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [org.jetbrains.kotlinx:kotlinx-serialization-bom](https://github.com/Kotlin/kotlinx.serialization) | 1.6.2 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [org.jetbrains.kotlinx:kotlinx-serialization-core-jvm](https://github.com/Kotlin/kotlinx.serialization) | 1.6.2 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [org.jetbrains.kotlinx:kotlinx-serialization-json-jvm](https://github.com/Kotlin/kotlinx.serialization) | 1.6.2 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [org.jetbrains.kotlinx:kotlinx-serialization-json-okio-jvm](https://github.com/Kotlin/kotlinx.serialization) | 1.6.2 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [org.jetbrains.kotlinx:kotlinx-serialization-protobuf-jvm](https://github.com/Kotlin/kotlinx.serialization) | 1.6.2 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [org.jetbrains:annotations](https://github.com/JetBrains/java-annotations) | 23.0.0 | [Apache-2.0](licenses/Apache-2.0.txt) |
| [org.jsoup:jsoup](https://jsoup.org/) | 1.17.2 | [MIT](licenses/MIT.txt) |
| [org.nibor.autolink:autolink](https://github.com/robinst/autolink-java) | 0.10.0 | [MIT](licenses/MIT.txt) |
| [org.slf4j:slf4j-api](http://www.slf4j.org) | 1.7.36 | [MIT](licenses/MIT.txt) |
| [Tachiyomi extensions](https://github.com/yuzono/tachiyomi-extensions) | d8087937 | [Apache-2.0](licenses/Apache-2.0.txt) |
