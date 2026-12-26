# Temperature Converter

![Android](https://img.shields.io/badge/Android-3DDC84?style=flat&logo=android&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat&logo=openjdk&logoColor=white)
![Built in 2021](https://img.shields.io/badge/built%20in-2021-lightgrey?style=flat)

A small single-screen Android app that converts temperatures between Celsius and Fahrenheit.

> Built in October 2021 as a beginner Android exercise.

## Features

- Converts Celsius to Fahrenheit and Fahrenheit to Celsius
- Shows a message when the field is empty

## How to use

1. Enter a temperature.
2. Pick the unit you want to convert **to**.
3. Tap **Calculate**.

| Enter | Select | Result |
|---|---|---|
| 212 | Celsius | 100 |
| 100 | Fahrenheit | 212 |

An empty field shows a message instead of a result.

## Screenshots

| 100 °C to Fahrenheit | 212 °F to Celsius |
|---|---|
| <img src="docs/images/to-fahrenheit.png" width="260" alt="100 converted to 212 with Fahrenheit selected"> | <img src="docs/images/to-celsius.png" width="260" alt="212 converted to 100 with Celsius selected"> |

## Tech stack

Java · Android SDK (API 21+) · Gradle

## Getting started

Open the project in Android Studio with **JDK 11** as the Gradle JDK, sync Gradle and run the `app` configuration. It needs Android 5.0 (API 21) or later.

The conversion code is in [`Calculations.java`](app/src/main/java/com/example/tute_2/Calculations.java) and the screen logic is in [`MainActivity.java`](app/src/main/java/com/example/tute_2/MainActivity.java).

## Note on the code

The two method names in `Calculations.java` are swapped: `convertCelciusToFahrenheit` converts Fahrenheit to Celsius, and the other does the reverse. The results are still correct, because the selected button is the target unit.

## Author

**Pulasthi Gunasekara** · [GitHub](https://github.com/PulasthiTharaka)
