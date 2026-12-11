Лабораторная 7: reply
Откройте эту папку отдельно в Android Studio. Gradle JVM 21.
Сборка: bash gradlew assembleDebug
Тесты: bash gradlew testDebugUnitTest connectedDebugAndroidTest
SDK 36, минимальная версия Android 24.
Официальные экраны, ресурсы и образец реализации Google (ветка main) из репозитория по ссылке методички адаптированы к Kotlin 2 и текущему окружению. Лицензия Apache 2.0 сохранена.

Тесты Reply разделены по размеру окна: TestCompactWidth, TestMediumWidth, TestExpandedWidth.
Проверку expandedDevice_selectedEmailEmailRetained_afterConfigChange запускайте на широком окне, иначе панель деталей физически не поместится на телефоне. Финальные протоколы для всех трех групп сохранены в verification/ui-compact.txt, ui-medium.txt, ui-expanded.txt.
