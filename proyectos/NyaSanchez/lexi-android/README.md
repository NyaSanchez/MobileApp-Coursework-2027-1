# Lexi: Práctica Dual

**Student:** Sanchez Valadez Zyanya Maxi.  
**Submission account:** [NyaSanchez](https://github.com/NyaSanchez).  
**Course:** Native Mobile Application Development, semester 2027-1.  
**Documentation date:** December 9, 2026.

## Purpose and scope

Lexi is a native Android app for practicing vocabulary and spelling in Spanish and English. A Spanish definition requires an English answer, and an English definition requires a Spanish answer. Each game allows up to six valid attempts and provides feedback for each letter: correct position, present in another position, or absent. The app includes bilingual examples, local progress, levels and word review.

In this portfolio, I document my contributions to our team project and link the commits, pull requests and evidence that support them. I keep the Android source in its original repository; this submission contains documentation and evidence.

## Source and submitted revision

| Item | Reference |
| --- | --- |
| Original repository | [Lexi Android](https://github.com/NyaSanchez/lexi-android) |
| Source reference for this submission | [`62a895a`](https://github.com/NyaSanchez/lexi-android/commit/62a895a32a8d1fd2c8c4da78b7161b645dbbc4a7); [source tree](https://github.com/NyaSanchez/lexi-android/tree/62a895a32a8d1fd2c8c4da78b7161b645dbbc4a7) |
| Version declared by that source | `versionName = 0.2.1`, `versionCode = 3` |
| Verifiable configuration | [app/build.gradle.kts](https://github.com/NyaSanchez/lexi-android/blob/62a895a32a8d1fd2c8c4da78b7161b645dbbc4a7/app/build.gradle.kts) |
| Project management | [Scrum board](https://github.com/users/NyaSanchez/projects/2) |
| Releases documented during the semester | 0.1.0 and 0.2.0 in closed testing; see my [Delivery 2 report](https://github.com/NyaSanchez/lexi-android/blob/62a895a32a8d1fd2c8c4da78b7161b645dbbc4a7/docs/entrega-2.md) |

Version 0.2.1 identifies the configuration in the linked source. This portfolio does not establish that this version was published on Google Play. I identify the historical 0.2.0 evidence and the November 16 audit separately from the final recording that I still need to add.

## My contributions: initial development

I recorded the following work in individual commits. I credit the later vocabulary expansion and other team features in the team contributions section.

| Contribution | Work I completed | Evidence |
| --- | --- | --- |
| Repository setup | I created the initial repository structure and recorded the first project commit. | [`4a29623`](https://github.com/NyaSanchez/lexi-android/commit/4a29623311a39c5d80d5376cd1da31f63c32ef8d) |
| Scope and planning | I documented the requirements, practice rules and development plan organized into commits. | [`8f5b717`](https://github.com/NyaSanchez/lexi-android/commit/8f5b7175fb6e793089e539018dd2b5d2f4cdf9ee) |
| Android project | I set up Kotlin, Jetpack Compose, Gradle and the welcome screen. | [`11cbd2f`](https://github.com/NyaSanchez/lexi-android/commit/11cbd2fcafde6eeaf23171ec226eb5b73cd1ca84) |
| Home and navigation | I implemented the Home screen, both practice modes, main navigation, and light and dark themes. | [`7c9d426`](https://github.com/NyaSanchez/lexi-android/commit/7c9d426e71d9cca065071b8d6e8d4ab201b39637) |
| Initial vocabulary | I added the first 30 word pairs with bilingual definitions and examples, a local repository and tests. | [`f0935e9`](https://github.com/NyaSanchez/lexi-android/commit/f0935e9198f9f1f4958f9cba7f0484edad0c1ac8) |
| Game engine | I implemented answer validation, the six-attempt limit, and feedback for repeated letters and letter positions. | [`296e51a`](https://github.com/NyaSanchez/lexi-android/commit/296e51aa5aa3bc7ca1699e05478a4f5819956582) |
| Practice screen | I connected the definition, keyboard, board, hints, win and loss states, and state preservation during rotation. | [`d8cf126`](https://github.com/NyaSanchez/lexi-android/commit/d8cf126bdfd37eeca1a92ab06e0850bcb895cda6) |
| Results and learning | I added the solution, translation, examples in both languages, attempt history and next-word navigation. | [`e24e142`](https://github.com/NyaSanchez/lexi-android/commit/e24e142efa41451269ee222f90bfd2484a6762c2) |
| Persistence and progress | I added Room storage, history and counters, duplicate-record prevention, and save retries. | [`727afe3`](https://github.com/NyaSanchez/lexi-android/commit/727afe312eb90105f6b8ccd2bacd50b50ea1fb34) |
| Team onboarding | I prepared the guide covering setup, architecture, pending work, testing, branches, commits and reviews. | [`43ee82e`](https://github.com/NyaSanchez/lexi-android/commit/43ee82e988aab7120f987964c4f0ea8622330928) |

I also recorded the original visual proposal for Lexi in our academic team fork: [proposal and mockups, commit 303359f](https://github.com/GoldPanter21/POW-Equipo-AAZ/commit/303359ff62cf3488a14fc16f95f6926eb51eb23b). This record belongs to the Lexi proposal, rather than a feature implemented in POW.

## My contributions: merged pull requests

| PR | My contribution | Merge |
| --- | --- | --- |
| [#10: direct board input](https://github.com/NyaSanchez/lexi-android/pull/10) | I replaced the separate answer field with input directly in the cells. I added letter editing, draft preservation, accent handling, feedback on the submitted row and input tests. My implementation commit is [cd10747](https://github.com/NyaSanchez/lexi-android/commit/cd10747d7b13a33fb69b4864de8200619609a354). | November 7, 2026; [`ae2d839`](https://github.com/NyaSanchez/lexi-android/commit/ae2d83910f1c04990774bd6d8684a977184b3dca) |
| [#15: Delivery 2 documentation](https://github.com/NyaSanchez/lexi-android/pull/15) | I documented the sprint, contributions, PRs, issues, releases, QA matrix, videos and screenshots. I added tester instructions and identified missing evidence. | November 8, 2026, Mexico City time; [`c22e405`](https://github.com/NyaSanchez/lexi-android/commit/c22e405b93d9219b90e7d2f0a466aafbfa534620) |
| [#19: vocabulary and accessibility audit](https://github.com/NyaSanchez/lexi-android/pull/19) | I documented the review of 300 entries, 41 editorial recommendations affecting 33 entries, 22 contrast measurements, and TalkBack tests and findings. This PR was a documentation audit and did not change the app's code. | November 16, 2026; [`df15023`](https://github.com/NyaSanchez/lexi-android/commit/df150237fd775156d509ca414b530d21249f2d18) |

Other team members contributed during the review of PR #10. I reported the selection-handle problem in [issue #11](https://github.com/NyaSanchez/lexi-android/issues/11), and **Angel Orozco** implemented the fix in [bbc5672](https://github.com/NyaSanchez/lexi-android/commit/bbc567212351c9e00df28745e88dea527223d7a1). My authorship of the PR does not mean I wrote every change later added by the team.

**Angel Tellez** and **Angel Orozco** approved PRs #10, #15 and #19; their reviews are visible in the PR conversations. My audit PR #19 addressed and closed [issue #5](https://github.com/NyaSanchez/lexi-android/issues/5). The audit findings remain documented findings, rather than fixes delivered by that PR.

## My reviews of team contributions

I participated in the review and QA of the following five PRs. These records document my reviews; the implementations belong to their respective authors.

| PR | Change I reviewed | Record |
| --- | --- | --- |
| [PR #2](https://github.com/NyaSanchez/lexi-android/pull/2) | Expansion to 100 words and practice continuation | [My approval](https://github.com/NyaSanchez/lexi-android/pull/2#pullrequestreview-5729622025) |
| [PR #9](https://github.com/NyaSanchez/lexi-android/pull/9) | Tester manual documentation | [My approval](https://github.com/NyaSanchez/lexi-android/pull/9#pullrequestreview-5760130121) |
| [PR #13](https://github.com/NyaSanchez/lexi-android/pull/13) | Levels and unlocking at 70% | [My approval](https://github.com/NyaSanchez/lexi-android/pull/13#pullrequestreview-5815135642) |
| [PR #14](https://github.com/NyaSanchez/lexi-android/pull/14) | Welcome tutorial | [My approval](https://github.com/NyaSanchez/lexi-android/pull/14#pullrequestreview-5815134010) |
| [PR #18](https://github.com/NyaSanchez/lexi-android/pull/18) | Review screen and flow | [My approval](https://github.com/NyaSanchez/lexi-android/pull/18#pullrequestreview-5904630561) |

## Technology and platforms

| Item | Implementation or documented test |
| --- | --- |
| Application | Native Android, Kotlin and Jetpack Compose; Material 3 and Navigation Compose |
| Data | Room/SQLite and a local bilingual catalog |
| Tools in the referenced source | AGP 9.3.3; Gradle Wrapper 9.5.1; Kotlin 2.4.20; Compose BOM 2026.06.01 |
| Declared compatibility | Android 8.0 / API 26 or later; compileSdk and targetSdk 36 |
| Device I tested during the semester | Xiaomi 22021211RG, Android 14 / API 34 |
| Accessibility audit | TalkBack 17.1, Android build `UKQ1.231207.002`, tests dated November 16, 2026 |
| Other platforms | This submission does not include or establish an iOS, web or desktop implementation |

## Build and run instructions

To reproduce the source revision documented in this portfolio:

1. Obtain the original repository in a separate folder and select revision `62a895a32a8d1fd2c8c4da78b7161b645dbbc4a7`.
2. Open the Lexi root in Android Studio, where `settings.gradle.kts` is located.
3. Install Android SDK Platform 36 and configure a JDK compatible with Gradle 9.5.1. The historical audit used JDK 25 bundled with Android Studio.
4. Sync Gradle. The first run requires Internet access to download dependencies. Android Studio creates the local SDK path in `local.properties`.
5. Select a device or emulator running Android API 26 or later, select the `app` module and click **Run**.

From PowerShell at the source repository root:

```powershell
.\gradlew.bat :app:assembleDebug :app:testDebugUnitTest
.\gradlew.bat :app:lintDebug
```

For instrumented tests, with a development device available:

```powershell
.\gradlew.bat :app:connectedDebugAndroidTest
```

I include these commands as reproduction instructions; I did not rerun them while preparing this portfolio. I distinguish development builds from Google Play installations in the evidence. Authorized testers can use the [testing opt-in link](https://play.google.com/apps/testing/io.github.nyasanchez.lexi) and the [Google Play listing](https://play.google.com/store/apps/details?id=io.github.nyasanchez.lexi).

## Testing and limitations

| Evidence | Result and scope |
| --- | --- |
| [Delivery 2 QA matrix](https://github.com/NyaSanchez/lexi-android/blob/62a895a32a8d1fd2c8c4da78b7161b645dbbc4a7/docs/pruebas.md) | I recorded gameplay, invalid input, board editing, the tutorial, levels and reopening the app. Each case retains its observed results and evidence limitations. |
| [Audit technical validation](https://github.com/NyaSanchez/lexi-android/blob/62a895a32a8d1fd2c8c4da78b7161b645dbbc4a7/docs/evidencia/auditoria-5/validacion-automatica.md) | On revision `55407ef`: 70 unit tests passed, and the debug and instrumented-test APKs compiled. Lint reported 2 errors and 10 warnings. Instrumented tests were compiled but not executed. |
| [Audit report](https://github.com/NyaSanchez/lexi-android/blob/62a895a32a8d1fd2c8c4da78b7161b645dbbc4a7/docs/auditoria-vocabulario-accesibilidad.md) | I reported that TalkBack focus could reach controls behind the tutorial and that it selected the whole row without allowing individual cell editing. Successful manual checks apply to the device and steps documented in the report. |
| CI for my PRs | The December 9, 2026 inspection found zero check runs on the final heads of #10, #15 and #19. I do not present local test results as passing CI. [Repository Actions](https://github.com/NyaSanchez/lexi-android/actions). |
| Final demonstration | I still need to record it and identify its version or commit. The historical results do not establish the outcome of a new run. |

## Team contributions and credits

- **My contribution — Sanchez Valadez Zyanya Maxi:** I completed the initial development, game engine, practice and result screens, persistence, direct cell input, documentation, QA, audit and reviews described in this portfolio.
- **Tellez Giron Angel Ricardo:** vocabulary expansions, practice continuation, levels and Review, among other contributions recorded in the history.
- **Orozco Aguilar Angel Isai:** tutorial, selection-handle fix and release preparation/publication, among other contributions recorded in the history.

No project license file was identified in the referenced source revision. I preserve the credits and link the original code without assigning a new license to the team's work. Dependencies retain their own terms of use.

## Documentation and AI assistance

- [README for IAS: submission context and AI assistance](docs/README-for-IAS.md).
- [Team onboarding guide](https://github.com/NyaSanchez/lexi-android/blob/62a895a32a8d1fd2c8c4da78b7161b645dbbc4a7/docs/GUIA_EQUIPO.md).
- [Delivery 2 report](https://github.com/NyaSanchez/lexi-android/blob/62a895a32a8d1fd2c8c4da78b7161b645dbbc4a7/docs/entrega-2.md) and [audit](https://github.com/NyaSanchez/lexi-android/blob/62a895a32a8d1fd2c8c4da78b7161b645dbbc4a7/docs/auditoria-vocabulario-accesibilidad.md).

I used ChatGPT/Codex to support incremental implementation, test preparation and documentation. I performed the reported manual checks on my Xiaomi and handled my GitHub operations. The repository history, PRs, reviews and existing evidence support the contributions and results documented here.

## Evidence

### Final submission video

**Status: I still need to add the recording.**

| Field | Information I still need to add |
| --- | --- |
| Video link | **[TO COMPLETE: link to my final Lexi recording, accessible to the professor.]** |
| Date and device | **[TO COMPLETE: actual recording date, device model and Android version.]** |
| Version and installation source | **[TO COMPLETE: visible versionName/versionCode and, for a development build, the commit I used; specify Android Studio or Google Play.]** |
| Observed result | **[TO COMPLETE: steps I performed and any issues I observed.]** |

**Planned demonstration:** I will open Lexi, select a mode, enter an answer with an incorrect length and check that it does not consume an attempt. I will type and edit letters in the cells, check the feedback, complete a word, and open the examples and Progress. I will also show the other mode and reopen the app to check saved data. In my narration, I will identify my contributions and the features added by my teammates. This plan does not establish a test result.

### Historical screenshots and videos

The following screenshots come from Delivery 2 evidence for version 0.2.0. They are not new recordings of version 0.2.1.

<img src="docs/img/lexi-entrada-tablero-v2.png" width="300" alt="Lexi with APP typed in the active row and the keyboard visible">

**L-01. Board input.** Full frame at second 7 of [QA-02, gameplay in 0.2.0](https://github.com/NyaSanchez/lexi-android/blob/62a895a32a8d1fd2c8c4da78b7161b645dbbc4a7/docs/evidencia/entrega-2/Evidencias%20QA/qa-02-partida-v2.mp4). It shows direct letter input in the cells. This frame alone does not demonstrate a completed game.

<img src="docs/img/lexi-niveles-v2.jpeg" width="300" alt="Lexi with English definition selected, Basic level available and later levels locked">

**L-02. Integrated application context.** Full screenshot from QA-07, originally named `qa-08-niveles-v2.jpeg`, showing mode selection and level status. **Angel Tellez** implemented the level system; I include this image as evidence of its integration and my QA participation.

The [original evidence inventory](https://github.com/NyaSanchez/lexi-android/tree/62a895a32a8d1fd2c8c4da78b7161b645dbbc4a7/docs/evidencia/entrega-2) retains the semester's videos and screenshots. The [TalkBack audit video](https://github.com/NyaSanchez/lexi-android/blob/62a895a32a8d1fd2c8c4da78b7161b645dbbc4a7/docs/evidencia/auditoria-5/tutorial-talkback-original.mp4) records an accessibility finding, rather than a verified fix.
