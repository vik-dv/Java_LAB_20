

# SmartHome — приложение «Умный дом»

Android-приложение для управления устройствами умного дома: настройка яркости и температуры, список устройств, расписание, 
уведомления и боковое меню. Построено на **MVVM** с хранением настроек в **SQLite**.

---

## 📱 Скриншоты

| SplashScreen | Авторизация | Главный экран |
|---|---|---|
| ![Splash](docs/screenshots/splash.png) | ![Login](docs/screenshots/login.png) | ![Main](docs/screenshots/main.png) |

| Яркость и температура | Список устройств | О приложении |
|---|---|---|
| ![Brightness](docs/screenshots/brightness.png) | ![Devices](docs/screenshots/devices.png) | ![About](docs/screenshots/about.png) |

---

## ✨ Функциональность

- **SplashScreen** — анимация вращающегося солнца (MotionLayout): постепенное увеличение и ускорение вращения.
- **Авторизация** — стартовый экран входа, имя пользователя передаётся через `Intent` и используется на главном экране.
- **Главный экран** — `DrawerLayout` + `Toolbar` + `NavigationView` с Header, карточки `CardView`, `Switch`, `TextView`, `ImageView`, кнопки.
- **Яркость и температура** — регулировка кнопками «Больше/Меньше», «+/− Градус», сохранение в SQLite, сохранение состояния при повороте (ViewModel).
- **Список устройств** — `RecyclerView` + `CardView` + кастомный `ItemDecoration` (`SpacingItemDecoration`).
- **Расписание** — `DialogFragment` с выбором дня недели и времени.
- **О приложении** — экран с gif-анимацией и текстом «Это приложение SmartHome».
- **Уведомления** — канал уведомлений, запрос `POST_NOTIFICATIONS` (Android 13+), показ уведомления.
- **Разрешения** — `AlertDialog` с состоянием разрешений и возможностью изменить состояние (запросить / открыть настройки).
- **Сброс настроек** — `AlertDialog` с подтверждением, сброс значений в SQLite к дефолтным.
- **Боковое меню** — пункты «Главная», «Настройка яркости», «О приложении», Header с именем пользователя.

---

## 🏗 Архитектура (MVVM)
ui/ (View) ──► ViewModel ──► Repository ──► DatabaseHelper (SQLite)


| Слой | Классы | Назначение |
|---|---|---|
| **View** | `MainActivity`, `BrightnessActivity`, `DeviceListActivity`, `ScheduleActivity`, `AboutActivity`, `LoginActivity`, `SplashActivity` | Отображение, клики, наблюдение за `LiveData` |
| **ViewModel** | `MainViewModel`, `BrightnessViewModel`, `DeviceListViewModel` | Состояние экрана, логика, переживает поворот |
| **Repository** | `SettingsRepository`, `DeviceRepository` | Доступ к данным, абстракция над SQLite |
| **Data** | `DatabaseHelper` | `SQLiteOpenHelper`, таблица `settings` |
| **Model** | `Device` | POJO устройства |

**Поток данных:** `Activity` → `ViewModel` → `Repository` → `DatabaseHelper` → SQLite; обратно — через `LiveData`.

---

## 🗂 Структура проекта

app/src/main/
├── java/com/example/smarthome/
│ ├── SplashActivity.java
│ ├── LoginActivity.java
│ ├── data/
│ │ ├── DatabaseHelper.java
│ │ ├── SettingsRepository.java
│ │ └── DeviceRepository.java
│ ├── model/
│ │ └── Device.java
│ └── ui/
│ ├── main/ MainActivity, MainViewModel
│ ├── brightness/ BrightnessActivity, BrightnessViewModel
│ ├── devices/ DeviceListActivity, DeviceListViewModel, DeviceAdapter, SpacingItemDecoration
│ ├── schedule/ ScheduleActivity, ScheduleDialogFragment
│ └── about/ AboutActivity
│
├── res/
│ ├── drawable/ ic_sun, smarthome.gif
│ ├── layout/ activity_*.xml, item_device.xml, nav_header.xml, dialog_schedule.xml, dialog_notify.xml
│ ├── menu/ menu_drawer.xml
│ ├── xml/ splash_motion_scene.xml
│ └── values/ colors.xml (#858350), strings.xml, themes.xml
│
└── AndroidManifest.xml



---

## 🎨 Дизайн

- Основной цвет: **`#858350`** (оливковый).
- Производные: `#5E5C38` (тёмный), `#B5B37A` (светлый), `#FFFFFF` (текст на основном).
- Material Components, `CardView` со скруглением 16dp, `Toolbar` цвета `#858350`.

---

## 🚀 Установка и запуск

### Требования
- Android Studio **Hedgehog** (2023.1.1) или новее
- JDK 17
- Android SDK **API 24+** (minSdk 24), targetSdk 34
- Эмулятор или устройство с Android 7.0+

### Шаги
```bash
git clone https://github.com/<username>/SmartHome.git
cd SmartHome

@@@@@@@@@@@@

1. Открой проект в Android Studio.

2. Sync Gradle (File → Sync Project with Gradle Files).

3. Run ▶ (Shift+F10) на эмуляторе или устройстве.

4. На SplashScreen дождись анимации → введи имя и пароль → Войти.

@@@@@@@@@@@@@

Технологии и зависимости
Технология	Назначение
Java	Язык разработки
AndroidX AppCompat / Material	UI-компоненты
ViewModel + LiveData	MVVM
SQLite (SQLiteOpenHelper)	Хранение яркости и температуры
RecyclerView + CardView	Список устройств
DrawerLayout + NavigationView	Боковое меню
MotionLayout + ConstraintLayout	Анимация SplashScreen
DialogFragment / AlertDialog	Диалоги
NotificationCompat	Уведомления
android-gif-drawable	Gif на экране «О приложении»
Activity Result API	ActivityResultLauncher вместо startActivityForResult
OnBackPressedDispatcher	Современная обработка возврата

app/build.gradle:
gradle

dependencies {
    implementation 'androidx.appcompat:appcompat:1.7.0'
    implementation 'com.google.android.material:material:1.12.0'
    implementation 'androidx.cardview:cardview:1.0.0'
    implementation 'androidx.drawerlayout:drawerlayout:1.2.0'
    implementation 'androidx.recyclerview:recyclerview:1.3.2'
    implementation 'androidx.constraintlayout:constraintlayout:2.2.2'
    implementation 'androidx.core:core-splashscreen:1.0.1'
    implementation 'pl.droidsonroids.gif:android-gif-drawable:1.2.28'
}

@@@@@@@@@@@@@@@@

Проверка функциональности

    ☑

    SplashScreen с анимацией солнца
    ☑

    Авторизация, передача имени через Intent
    ☑

    Боковое меню с Header
    ☑

    Регулировка яркости и температуры, сохранение в SQLite
    ☑

    Сохранение состояния при повороте (ViewModel)
    ☑

    Список устройств (RecyclerView + CardView + ItemDecoration)
    ☑

    Расписание (DialogFragment)
    ☑

    Экран «О приложении» с gif
    ☑

    Уведомления + запрос разрешения
    ☑

    AlertDialog сброса настроек
    ☑

    AlertDialog состояния разрешений с возможностью изменения
    
@@@@@@@@
    

### Лицензия

Учебный проект. Свободное использование в образовательных целях.








