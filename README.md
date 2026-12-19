# QQ — Quick Question

A native Android arithmetic game written in Java. Choose a difficulty level, solve generated addition/multiplication questions and build a score before time runs out.

## Gameplay

- Easy, Medium and Hard level selection.
- Random arithmetic questions.
- A countdown timer, answer feedback and score tracking.
- Retry or return to level selection after a wrong answer.

## Open and build

This is a legacy Android project using **Android Gradle Plugin 3.5.3**, **Gradle 5.4.1**, compile SDK **29** and Build Tools **29.0.2**.

1. Open the repository root in Android Studio.
2. Configure the local Android SDK path for your machine; do not reuse a checked-in developer path from `local.properties`.
3. Use a JDK/Android Studio environment compatible with the pinned Gradle/Android plugin versions, then let Gradle sync.
4. Select the `app` configuration and run on an Android emulator or test device.

With that environment configured, the Windows wrapper can build a debug APK:

```powershell
.\gradlew.bat assembleDebug
```

The project uses historical repositories/dependencies. Dependency resolution may require maintenance before it builds in a current environment.

## Try a round

Start a new challenge, select **Easy**, enter the answer to the displayed question and submit. Correct answers increase the score and start the next question; an incorrect answer opens the retry dialog.

## Source map

- [MainActivity.java](app/src/main/java/com/example/qq/MainActivity.java): launch screen.
- [levels.java](app/src/main/java/com/example/qq/levels.java): difficulty selection.
- [game.java](app/src/main/java/com/example/qq/game.java): question generation, timer and feedback.

## Existing preview

The original README included this historical development screenshot. It is retained as a preview, not evidence of a newly verified build.

![Historical QQ development preview](https://user-images.githubusercontent.com/75030145/126877387-b20a2306-9c46-467a-bfc9-6dc1047af544.png)
