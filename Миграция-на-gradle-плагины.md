## Причины:
1. Плагины позволяют быть более гибкими в настройки дополнительного функционала в градле.
2. В плагинах можно настроить более жесткое апи для настройки с помощью extensions
3. Скрипты на языке Kotlin более читаемые, чем на Groovy
4. Многомодульные проекты не работали со старыми скриптами. 

## Дополнительные изменения
1. Удалены ненужные файлы
2. Градл скрипты перенесены в папку gradle/scripts

## Как мигрировать проект:
1. В settings.gradle или settings.gradle.kts настроить блок pluginManagement
``` kotlin
pluginManagement {
    repositories {
        google()
        jcenter()
        gradlePluginPortal()
    }
}
```
2. В settings.gradle или settings.gradle.kts добавить модуль с плагинами в сборку
``` kotlin
includeBuild("BuildScripts/gradle/plugins")
```
3. Добавить плагины в проекты через блок plugins. StaticAnalysis нужно добавить в root project. ApiGenerator нужно добавить в тот проект, в который нужно генерировать классы.
``` kotlin
plugins {
    id("static-analysis-android")
    id("static-analysis-backend")
    id("api-generator-android")
    id("api-generator-backend")
}
```
4. Настроить с помощью extension staticAnalysis или apiGenerator в том проекте, где добавили плагин
```kotlin
apiGenerator {    
    pathToApiSchemes = "/Project-common/api"
    outputPackageName = "ru.touchin.project"
    outputLanguage = apigen.OutputLanguage.KotlinAndroid(
            methodOutputType = apigen.MethodOutputType.Coroutine
    )
}
```
```kotlin
staticAnalysis {
    buildScriptDir = "BuildScripts/"
}
```
## Примеры миграции
- [Монета-андроид](https://github.com/TouchInstinct/Runtime-android/pull/146)
- [Лукойл-андроид](https://github.com/TouchInstinct/Licard-android/pull/1259)