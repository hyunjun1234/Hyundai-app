# 오픈소스와 자료 출처

release APK에 들어가는 구성 요소와 앱에 실은 자료의 출처와 라이선스다.
라이브러리 목록은 release 빌드의 런타임 의존성이고 모두 145개다(2026-11-12 기준).

## APK에 들어가는 라이브러리

| 묶음 | 개수 | 라이선스 | 직접 쓰는 것 |
|---|---|---|---|
| AndroidX | 105 | Apache License 2.0 | Compose(BOM 2025.01.01), activity-compose 1.10.1, lifecycle 2.8.7, core-ktx 1.15.0. 나머지는 이들과 Pleos SDK가 끌어오는 것이다 |
| Kotlin, kotlinx | 15 | Apache License 2.0 | kotlin-stdlib 2.1.0, kotlinx-coroutines 1.9.0 |
| Google | 10 | Apache License 2.0 | 직접 쓰지 않는다. Pleos SDK와 AndroidX가 끌어온다 |
| 그 밖 | 2 | Apache License 2.0 | 직접 쓰지 않는다 |
| JNA | 1 | Apache License 2.0 또는 LGPL 2.1 (이중 라이선스) | 직접 쓰지 않는다. Pleos SDK가 끌어온다 |
| Pleos Connect SDK | 12 | 오픈소스가 아니다 | Vehicle 2.3.2, NaviHelper 3.0.5, FusedLocation 1.1.3, TextToSpeech 3.3.1, SpeechToText 3.3.1 |

Pleos Connect SDK는 Pleos Playground가 제공하는 SDK다. 저장소에는 SDK 파일을 따로 넣지 않았다.

라이선스 원문: [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0), [LGPL 2.1](https://www.gnu.org/licenses/old-licenses/lgpl-2.1.html)

## 자료

| 자료 | 출처 | 이용 조건 |
|---|---|---|
| 고속도로 휴게소 215곳의 이름, 노선, 방향, 좌표(앱에 실은 휴게소 자료) | 한국도로공사 휴게소정보, [공공데이터포털 15025446](https://www.data.go.kr/data/15025446/fileData.do), 기준일 2026-09-17 | 이용허락범위 제한 없음 |
| 휴게소 215곳의 수유실 유무(`수유실유무` 열. Y 212곳, N 3곳). 같은 자료에 있다 | 한국도로공사 휴게소정보, [공공데이터포털 15025446](https://www.data.go.kr/data/15025446/fileData.do), 기준일 2026-09-17 | 이용허락범위 제한 없음 |
| 반려동물 놀이터가 있는 휴게소 18곳의 이름 | [뉴시스 2025-10-03](https://www.newsis.com/view/NISX20251002_0003354073) 기사에 실린 한국도로공사 현황표(2025년 6월 기준) | 휴게소 이름만 옮겼다. 기사의 글과 그림은 싣지 않았다 |
| 놀이터가 있는 휴게소 2곳(신탄진, 행담도)의 이름 | [매일신문 2026-09-21](https://m.imaeil.com/page/view/2026092115480853838) 기사(한국도로공사 집계 인용), 2026-11-14 확인 | 휴게소 이름만 옮겼다. 기사의 글은 싣지 않았다 |
| 휴게소 진입 방향을 추정할 때 쓴 행선지 기준 좌표 29개 | [GeoNames](https://www.geonames.org/) 한국 자료 https://download.geonames.org/export/dump/KR.zip, 2026-11-13 조회 | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). 출처 표기는 앱에 실은 휴게소 자료에 아래 문장 그대로 넣었다 |

출처 표기 문장: "추가 행선지 29개 지점: GeoNames, https://download.geonames.org/export/dump/KR.zip, 2026-11-13 조회, CC BY 4.0 https://creativecommons.org/licenses/by/4.0/; 서부산은 한국도로공사 휴게소정보; 기존 행선지 8개 좌표는 유지"

## 화면, 영상, 글꼴

- `docs/images/`의 화면과 `docs/demo/meongroad-demo.mp4`는 Pleos Connect 2.1.0 에뮬레이터에서 이 앱을 직접 찍은 것이다. 왼쪽 계기판과 차량 그림은 에뮬레이터의 화면이다.
- 영상의 소리는 같은 실행에서 받은 에뮬레이터 출력이다. 앱의 TextToSpeech 안내 13건이 들어 있고, 원본 음량이 작아 전체 소리를 20dB 키웠다. 음악이나 효과음은 따로 넣지 않았다.
- 영상의 자막과 설명 글꼴은 macOS에 들어 있는 Apple SD Gothic Neo다. 글꼴 파일은 넣지 않았고, 그 글꼴로 그린 화면만 영상에 있다.
- 앱 화면의 글꼴은 기기의 기본 글꼴이다. 앱에 글꼴 파일을 넣지 않았다.

## 전체 목록

AndroidX (105): `androidx.activity:activity:1.10.1`, `androidx.activity:activity-compose:1.10.1`, `androidx.activity:activity-ktx:1.10.1`, `androidx.annotation:annotation:1.8.1`, `androidx.annotation:annotation-experimental:1.4.1`, `androidx.annotation:annotation-jvm:1.8.1`, `androidx.appcompat:appcompat:1.6.1`, `androidx.appcompat:appcompat-resources:1.6.1`, `androidx.arch.core:core-common:2.2.0`, `androidx.arch.core:core-runtime:2.2.0`, `androidx.autofill:autofill:1.0.0`, `androidx.cardview:cardview:1.0.0`, `androidx.collection:collection:1.4.4`, `androidx.collection:collection-jvm:1.4.4`, `androidx.collection:collection-ktx:1.4.4`, `androidx.compose:compose-bom:2025.01.01`, `androidx.compose.animation:animation:1.7.7`, `androidx.compose.animation:animation-android:1.7.7`, `androidx.compose.animation:animation-core:1.7.7`, `androidx.compose.animation:animation-core-android:1.7.7`, `androidx.compose.foundation:foundation:1.7.7`, `androidx.compose.foundation:foundation-android:1.7.7`, `androidx.compose.foundation:foundation-layout:1.7.7`, `androidx.compose.foundation:foundation-layout-android:1.7.7`, `androidx.compose.material:material-icons-core:1.7.7`, `androidx.compose.material:material-icons-core-android:1.7.7`, `androidx.compose.material:material-ripple:1.7.7`, `androidx.compose.material:material-ripple-android:1.7.7`, `androidx.compose.material3:material3:1.3.1`, `androidx.compose.material3:material3-android:1.3.1`, `androidx.compose.runtime:runtime:1.7.7`, `androidx.compose.runtime:runtime-android:1.7.7`, `androidx.compose.runtime:runtime-saveable:1.7.7`, `androidx.compose.runtime:runtime-saveable-android:1.7.7`, `androidx.compose.ui:ui:1.7.7`, `androidx.compose.ui:ui-android:1.7.7`, `androidx.compose.ui:ui-geometry:1.7.7`, `androidx.compose.ui:ui-geometry-android:1.7.7`, `androidx.compose.ui:ui-graphics:1.7.7`, `androidx.compose.ui:ui-graphics-android:1.7.7`, `androidx.compose.ui:ui-text:1.7.7`, `androidx.compose.ui:ui-text-android:1.7.7`, `androidx.compose.ui:ui-tooling-preview:1.7.7`, `androidx.compose.ui:ui-tooling-preview-android:1.7.7`, `androidx.compose.ui:ui-unit:1.7.7`, `androidx.compose.ui:ui-unit-android:1.7.7`, `androidx.compose.ui:ui-util:1.7.7`, `androidx.compose.ui:ui-util-android:1.7.7`, `androidx.concurrent:concurrent-futures:1.1.0`, `androidx.constraintlayout:constraintlayout:2.0.1`, `androidx.constraintlayout:constraintlayout-solver:2.0.1`, `androidx.coordinatorlayout:coordinatorlayout:1.1.0`, `androidx.core:core:1.15.0`, `androidx.core:core-ktx:1.15.0`, `androidx.core:core-viewtree:1.0.0`, `androidx.cursoradapter:cursoradapter:1.0.0`, `androidx.customview:customview:1.1.0`, `androidx.customview:customview-poolingcontainer:1.0.0`, `androidx.documentfile:documentfile:1.0.0`, `androidx.drawerlayout:drawerlayout:1.1.1`, `androidx.dynamicanimation:dynamicanimation:1.0.0`, `androidx.emoji2:emoji2:1.3.0`, `androidx.emoji2:emoji2-views-helper:1.3.0`, `androidx.fragment:fragment:1.5.1`, `androidx.graphics:graphics-path:1.0.1`, `androidx.interpolator:interpolator:1.0.0`, `androidx.legacy:legacy-support-core-utils:1.0.0`, `androidx.lifecycle:lifecycle-common:2.8.7`, `androidx.lifecycle:lifecycle-common-java8:2.8.7`, `androidx.lifecycle:lifecycle-common-jvm:2.8.7`, `androidx.lifecycle:lifecycle-livedata:2.8.7`, `androidx.lifecycle:lifecycle-livedata-core:2.8.7`, `androidx.lifecycle:lifecycle-livedata-core-ktx:2.8.7`, `androidx.lifecycle:lifecycle-process:2.8.7`, `androidx.lifecycle:lifecycle-runtime:2.8.7`, `androidx.lifecycle:lifecycle-runtime-android:2.8.7`, `androidx.lifecycle:lifecycle-runtime-compose:2.8.7`, `androidx.lifecycle:lifecycle-runtime-compose-android:2.8.7`, `androidx.lifecycle:lifecycle-runtime-ktx:2.8.7`, `androidx.lifecycle:lifecycle-runtime-ktx-android:2.8.7`, `androidx.lifecycle:lifecycle-service:2.8.7`, `androidx.lifecycle:lifecycle-viewmodel:2.8.7`, `androidx.lifecycle:lifecycle-viewmodel-android:2.8.7`, `androidx.lifecycle:lifecycle-viewmodel-compose:2.8.7`, `androidx.lifecycle:lifecycle-viewmodel-compose-android:2.8.7`, `androidx.lifecycle:lifecycle-viewmodel-ktx:2.8.7`, `androidx.lifecycle:lifecycle-viewmodel-savedstate:2.8.7`, `androidx.loader:loader:1.0.0`, `androidx.localbroadcastmanager:localbroadcastmanager:1.0.0`, `androidx.print:print:1.0.0`, `androidx.profileinstaller:profileinstaller:1.4.0`, `androidx.recyclerview:recyclerview:1.1.0`, `androidx.resourceinspection:resourceinspection-annotation:1.0.1`, `androidx.savedstate:savedstate:1.2.1`, `androidx.savedstate:savedstate-ktx:1.2.1`, `androidx.security:security-crypto:1.1.0-alpha06`, `androidx.security:security-crypto-ktx:1.1.0-alpha06`, `androidx.startup:startup-runtime:1.1.1`, `androidx.tracing:tracing:1.2.0`, `androidx.transition:transition:1.2.0`, `androidx.vectordrawable:vectordrawable:1.1.0`, `androidx.vectordrawable:vectordrawable-animated:1.1.0`, `androidx.versionedparcelable:versionedparcelable:1.1.1`, `androidx.viewpager:viewpager:1.0.0`, `androidx.viewpager2:viewpager2:1.0.0`

Kotlin, kotlinx (15): `org.jetbrains.kotlin:kotlin-bom:1.8.22`, `org.jetbrains.kotlin:kotlin-reflect:1.9.25`, `org.jetbrains.kotlin:kotlin-stdlib:2.1.0`, `org.jetbrains.kotlin:kotlin-stdlib-common:2.1.0`, `org.jetbrains.kotlin:kotlin-stdlib-jdk7:1.8.22`, `org.jetbrains.kotlin:kotlin-stdlib-jdk8:1.8.22`, `org.jetbrains.kotlinx:kotlinx-coroutines-android:1.9.0`, `org.jetbrains.kotlinx:kotlinx-coroutines-bom:1.9.0`, `org.jetbrains.kotlinx:kotlinx-coroutines-core:1.9.0`, `org.jetbrains.kotlinx:kotlinx-coroutines-core-jvm:1.9.0`, `org.jetbrains.kotlinx:kotlinx-serialization-bom:1.6.3`, `org.jetbrains.kotlinx:kotlinx-serialization-core:1.6.3`, `org.jetbrains.kotlinx:kotlinx-serialization-core-jvm:1.6.3`, `org.jetbrains.kotlinx:kotlinx-serialization-json:1.6.3`, `org.jetbrains.kotlinx:kotlinx-serialization-json-jvm:1.6.3`

Google (10): `com.google.android.material:material:1.10.0`, `com.google.code.findbugs:jsr305:3.0.2`, `com.google.code.gson:gson:2.10.1`, `com.google.crypto.tink:tink-android:1.8.0`, `com.google.dagger:dagger:2.51.1`, `com.google.dagger:dagger-lint-aar:2.51.1`, `com.google.dagger:hilt-android:2.51.1`, `com.google.dagger:hilt-core:2.51.1`, `com.google.errorprone:error_prone_annotations:2.15.0`, `com.google.guava:listenablefuture:1.0`

그 밖 (2): `javax.inject:javax.inject:1`, `org.jetbrains:annotations:23.0.0`

JNA (1): `net.java.dev.jna:jna:5.13.0`

Pleos Connect SDK (12): `ai.pleos.playground:FusedLocation:1.1.3`, `ai.pleos.playground:NaviHelper:3.0.5`, `ai.pleos.playground:SpeechToText:3.3.1`, `ai.pleos.playground:TextToSpeech:3.3.1`, `ai.pleos.playground:Vehicle:2.3.2`, `ai.pleos.playground:fused-location-aidl:0.0.5`, `ai.pleos.playground:fused-location-data:0.0.3`, `ai.pleos.playground:navi-aidl:3.0.1`, `ai.pleos.playground:navi-data:3.0.4`, `ai.pleos.playground:vehicle-aidl:1.1.1`, `ai.pleos.playground:vehicle-data:1.1.11`, `ai.pleos.playground.security:universal-access:0.6.0`
