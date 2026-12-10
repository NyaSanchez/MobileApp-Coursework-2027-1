# Politécnico Open World: Gallery and Collectibles

**Student:** Sanchez Valadez Zyanya Maxi.  
**Submission account:** [NyaSanchez](https://github.com/NyaSanchez).  
**Course:** Native Mobile Application Development, semester 2027-1.  
**Documentation date:** December 9, 2026.

## Purpose and scope of my contribution

Politécnico Open World (POW) is a collaborative project by Gabriel Hurtado Avilés and its community. I contributed a way to browse the game's existing artwork: first an independent multimedia gallery, then a unified Collectibles gallery with fighters, maps, search and a zoomable image viewer.

My work covered the catalog, interface, navigation, image loading, tests and documentation. The existing characters, maps, illustrations, combat, open world and other resources retain their original authorship and credits. I link the original source from this submission instead of duplicating the POW repository.

## Source and submitted revision

| Item | Reference |
| --- | --- |
| Main repository | [Politécnico Open World](https://github.com/gabrielhuav/PolitecnicoOpenWorld) |
| Team fork | [POW-Equipo-AAZ](https://github.com/GoldPanter21/POW-Equipo-AAZ) |
| Reference revision for my final contribution | [`6bae567`](https://github.com/gabrielhuav/PolitecnicoOpenWorld/commit/6bae56746c9585d266b29dc4fbf5ba8869cc0dcc), the merge of PR #184; [source tree](https://github.com/gabrielhuav/PolitecnicoOpenWorld/tree/6bae56746c9585d266b29dc4fbf5ba8869cc0dcc) |
| Configuration at that revision | `versionName = 1.0.0.24`; `versionCode` reads `APP_VERSION_CODE` or defaults to 12 when the variable is undefined |
| Configuration source | [app/build.gradle.kts](https://github.com/gabrielhuav/PolitecnicoOpenWorld/blob/6bae56746c9585d266b29dc4fbf5ba8869cc0dcc/PolitecnicoOpenWorld/app/build.gradle.kts) |
| Project to open in Android Studio | The `PolitecnicoOpenWorld/` subfolder of the original repository |

I use the revision where my contribution was merged as the reference for this portfolio. It is not a claim about the latest state of POW. I will identify the actual source revision or version used in my final video.

## Features I implemented

| Contribution | Work I completed | Evidence and merge |
| --- | --- | --- |
| Initial multimedia gallery | I added a Multimedia entry to the Android menu, with Characters, Maps and Designs categories and two local images per category. I included names, descriptions, Spanish and English text, return navigation, category preservation after activity recreation, background image loading, downsampling and a fallback message for missing resources. I also added catalog and image-loading tests. | [PR #171](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/171), merged October 8, 2026; [`e59dc62`](https://github.com/gabrielhuav/PolitecnicoOpenWorld/commit/e59dc62153f37895f69eb091678676561a10df8c). Initial implementation: [385e966](https://github.com/GoldPanter21/POW-Equipo-AAZ/commit/385e966dbc0e4ea3f9397914d8452bd62c74e25c). |
| Unified Collectibles gallery | I replaced the Multimedia entry with Collectibles, organized into Fighters and Maps. I added search, an original-image viewer, zoom up to 12×, bounded panning, zoom in/out and fit controls, and frame navigation. The final documented catalog contains 23 fighters, 101 map entries and 276 image paths. I preserved existing progress and unlocks and implemented the shared interface with KMP and bilingual text. | [PR #184](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/184), merged November 6, 2026; [`6bae567`](https://github.com/gabrielhuav/PolitecnicoOpenWorld/commit/6bae56746c9585d266b29dc4fbf5ba8869cc0dcc). Initial implementation: [3487626](https://github.com/GoldPanter21/POW-Equipo-AAZ/commit/3487626614b56a58f21ba59923165c85b0fba201). |

In PR #184, I evolved and replaced the independent gallery from PR #171. The final demonstration therefore starts from **Collectibles**, rather than a separate Multimedia entry.

## Academic documentation and project tracking

| Work I completed | Evidence |
| --- | --- |
| I documented the development environment and baseline walkthrough, then updated the record with corrections and evidence links. | Commits [e0eb713](https://github.com/GoldPanter21/POW-Equipo-AAZ/commit/e0eb7132d6d403f254cae0be234d292634555127), [c12bf8e](https://github.com/GoldPanter21/POW-Equipo-AAZ/commit/c12bf8e6dce1bef0092a09d373751d17d62d5c78) and [54453e3](https://github.com/GoldPanter21/POW-Equipo-AAZ/commit/54453e338fdc5cd4733642646cdda1c7a234ff13), covering `docs/entorno-base.md`. |
| I prepared the gallery QA plan and test record. | [e446896](https://github.com/GoldPanter21/POW-Equipo-AAZ/commit/e44689626dac45dbadbd17f919269bcab2335593): acceptance criteria, risks, cases, results and available evidence. The record retains pending checks. |
| I added the academic presentation and my evidence for the first submission. | [06a78a4](https://github.com/GoldPanter21/POW-Equipo-AAZ/commit/06a78a4786f65d7ca1af9161709a36c8cabcb28e) and [a8a869e](https://github.com/GoldPanter21/POW-Equipo-AAZ/commit/a8a869ee27e8d47960e8a1dd97c4a01106f6557d), in the team fork. |
| I integrated updates from the main repository during gallery development. | [2804c70](https://github.com/GoldPanter21/POW-Equipo-AAZ/commit/2804c70938c3c910ac99f8a5617d8f3adf059a0c): merge of `upstream/main`; this was integration work, not a new feature. |
| I updated the technical documentation alongside the gallery changes. | [PR #184](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/184/files) updates the README and the architecture, other features, conventions and KMP migration documents under `README for IAS`. |

My initial gallery work is linked to [issue #2 in the team fork](https://github.com/GoldPanter21/POW-Equipo-AAZ/issues/2). **Angel Orozco**, **Angel Tellez** and **Gabriel Hurtado Avilés** reviewed PRs #171 and #184, as recorded in their published reviews.

## My reviews of other pull requests

The [search for PRs I reviewed](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pulls?q=is%3Apr+reviewed-by%3ANyaSanchez) identifies **26 PRs** as of the documentation date. I list them as review contributions. I do not claim authorship of these implementations or physical-device testing of every feature they contain.

<details>
<summary>View the 26 PRs in which I participated as a reviewer</summary>

| PR | Reviewed change, using its original title |
| --- | --- |
| [#143](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/143) | feat: integrate La Planchada, ESM and multiplayer input validation |
| [#144](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/144) | refactor(sf): split StreetFighterCpuAi.kt into four files by domain |
| [#146](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/146) | feat(sf): add playable stage Planetario IPN |
| [#147](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/147) | include jump states in keepsNaturalHeight to prevent sprite inflation |
| [#148](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/148) | Add Biblioteca Nacional IPN combat stage |
| [#149](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/149) | feat: add per-fighter win/loss records to combat mode |
| [#151](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/151) | feat(sf): add Extraordinary moves (MK-style finishers) and Resit Exam practice mode |
| [#153](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/153) | fix: apply control size settings to combat mode on Android |
| [#154](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/154) | feat: play reaction voice when a special attack connects |
| [#155](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/155) | feat(streetfighter): Add in-fight pause button asset and interactive pause overlay |
| [#156](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/156) | fix: fix accessibility text clipping and off-screen content at large font sizes (PowButton, Other modes) |
| [#157](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/157) | feat(sf): complete CET 1 day, night and ominous-night stages |
| [#158](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/158) | fix: standardize Alexis Syntaxis sprites, add fighter CI and static CDMX streets |
| [#160](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/160) | fix(combat): intercept system back action to trigger exit confirmation |
| [#161](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/161) | fix: show contextual story control hints and fix release bundle heap |
| [#165](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/165) | fix: station search accents and closed-testing release checkout |
| [#168](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/168) | Improve Settings switch interaction and accessibility |
| [#170](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/170) | fix(audio): synchronize round and match effects with SoundPool readiness |
| [#173](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/173) | Feature/llorona victory sound |
| [#174](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/174) | fix: make tutorial controls visible and responsive with vertical scroll and swipe gestures |
| [#175](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/175) | feat: add accessible inventory slot selection feedback |
| [#177](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/177) | Improve settings exit clarity and character selection feedback |
| [#179](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/179) | fix(map): fall back across several Overpass servers so the open world stops hanging at 25% |
| [#181](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/181) | fix: restore features accidentally reverted in #177 and tidy repo root |
| [#183](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/183) | "La Tzitzimime" Final Voice Audios and Phrases |
| [#188](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/188) | fix: stabilize iPhone combat, update Charro voices and add QA gallery |

</details>

## Technology and platforms

| Item | Implementation or evidence |
| --- | --- |
| Initial gallery, PR #171 | Android, Kotlin and Jetpack Compose |
| Unified gallery, PR #184 | Kotlin Multiplatform and Compose Multiplatform; catalog, screen and viewer in `shared`, with platform-specific image loaders |
| Tools in the submitted revision | Kotlin 2.3.21; Compose Multiplatform 1.11.1; AGP 9.3.0; Gradle 9.5.0 |
| Declared Android support | Minimum API 24; compileSdk and targetSdk 36 |
| Historical test device | Xiaomi 22021211RG, Android 14 / API 34, documented in the initial gallery QA; PR #184 also records manual testing on Xiaomi |
| iOS | PR #184 reports compilation of `shared` for iOS Simulator Arm64. I do not claim a personal gallery UI test on an iPhone or iOS simulator in this portfolio. |

## Build and run instructions

To reproduce the source revision associated with my final contribution:

1. Obtain the original repository in a separate folder and select revision `6bae56746c9585d266b29dc4fbf5ba8869cc0dcc`.
2. Open the `PolitecnicoOpenWorld/` subfolder in Android Studio. It contains `settings.gradle.kts`, `app/` and `shared/`.
3. Use JDK 21, Android SDK Platform 36 and Gradle 9.5.0. The [project setup guide](https://github.com/gabrielhuav/PolitecnicoOpenWorld/blob/6bae56746c9585d266b29dc4fbf5ba8869cc0dcc/PolitecnicoOpenWorld/README%20for%20IAS/SETUP_PC_NUEVA.md) explains the required local files.
4. Allow Android Studio to create `local.properties`. For a local build without a real Maps key, the non-secret example in `secrets.properties` is `MAPS_API_KEY=DEFAULT_API_KEY`; do not leave the value empty.
5. `google-services.json` is optional when building without Firebase. The gallery uses local resources and does not require publishing credentials.
6. Sync the project, select `app` and run it on Android API 24 or later. Open **Collectibles** from the main menu.

From the `PolitecnicoOpenWorld/` subfolder, with Gradle 9.5.0 installed and available in `PATH`:

```powershell
gradle :app:assembleDebug :app:testDebugUnitTest :shared:testAndroidHostTest
```

The referenced revision does not track `gradle/wrapper/gradle-wrapper.jar`. I therefore include the installed-Gradle command used in CI. After configuring the wrapper according to the original setup guide, the same tasks can be run with `gradlew.bat`. Local configuration files and generated binaries are excluded from this submission. I did not run a new build while preparing this portfolio.

**Verification route:** Menu → Collectibles → Fighters → search and open an image → zoom, pan and fit → close → Maps → open an image → return to the menu. For fighters with individual frames, also check previous/next navigation. Change the language in the project settings to check the alternate language. With the Spanish interface, the relevant labels are **Coleccionables**, **Peleadores** and **Mapas**.

## Testing, CI and limitations

| Evidence | Result or limitation |
| --- | --- |
| [PR #171](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/171) and [QA record](https://github.com/GoldPanter21/POW-Equipo-AAZ/blob/e44689626dac45dbadbd17f919269bcab2335593/docs/docs/pruebas.md) | They contain evidence of the initial gallery and navigation. The historical description retains pending traceability and test fields; I do not treat these checks as passed merely because the PR was merged. |
| [PR #184](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/184) | The PR reports a generated debug APK, 492 passing Kotlin/JVM tests (153 in `app` and 339 in `shared`), compilation of the shared module for iOS Simulator Arm64, and tests for the catalog, zoom, pan bounds and image sampling. It also reports passing Detekt and three Leaflet provider tests. These are the PR's recorded results, not new runs for this portfolio. |
| [PR Quality Gate](https://github.com/gabrielhuav/PolitecnicoOpenWorld/actions/runs/42313216772) | The inspected run concluded with `success` on `d0e285e5029bb1eb7c0c47f8546edee84940ff22`, the final head revision of PR #184 before merge. |
| [SF Fighter Assets](https://github.com/gabrielhuav/PolitecnicoOpenWorld/actions/runs/42313216826) | The inspected run concluded with `success` on the same PR #184 commit. |
| November screenshots | The November 5 screenshots show an earlier build: the menu displays `1.0.0.21`, and Fighters displays 22 results. They do not independently verify the final 23-fighter catalog merged on November 6. |
| Final recording | I still need to add it and identify the actual version, device, date and observed behavior. |

My gallery reuses existing resources. It does not add audio/video playback, file uploads or downloads, or changes to combat rules. The recorded iOS compilation does not establish a UI test on that platform.

## Credits, license and documentation

- **My contribution — Sanchez Valadez Zyanya Maxi:** I completed the implementations, documentation and reviews described in this portfolio.
- **Gabriel Hurtado Avilés and the POW community:** original project, maintenance and existing resources.
- **Orozco Aguilar Angel Isai** and **Tellez Giron Angel Ricardo:** academic collaboration and recorded reviews; their own implementations retain their authorship in the team history.
- The original repository includes the [MIT license, copyright 2026 Gabriel Hurtado](https://github.com/gabrielhuav/PolitecnicoOpenWorld/blob/6bae56746c9585d266b29dc4fbf5ba8869cc0dcc/LICENSE). The images are existing game resources and retain the credits and applicable terms from the original project. I did not create that artwork.
- [Original README for IAS](https://github.com/gabrielhuav/PolitecnicoOpenWorld/blob/6bae56746c9585d266b29dc4fbf5ba8869cc0dcc/PolitecnicoOpenWorld/README%20for%20IAS/00_INDEX.md) and [submission context and AI assistance](docs/README-for-IAS.md).

I document the assistance used to prepare this portfolio in the context file. I still need to complete the statement about any AI assistance used during the original implementations.

## Evidence

### Final submission video

**Status: I still need to add the recording.**

| Field | Information I still need to add |
| --- | --- |
| Video link | **[TO COMPLETE: link to my Collectibles and image-viewer demonstration, accessible to the professor.]** |
| Date and device | **[TO COMPLETE: actual recording date, phone model, Android version and screen orientation.]** |
| Version and installation source | **[TO COMPLETE: visible version and the commit I used if building from source; specify Android Studio or Google Play.]** |
| Observed result | **[TO COMPLETE: actions I checked, results and any limitations or defects I observed.]** |

**Planned demonstration:** I will show the version in the menu, open Collectibles, switch between Fighters and Maps, search for an item and open its image. I will demonstrate zoom, panning and fit controls, show previous/next navigation when the item has individual frames, close the viewer and return to the menu. I will explain how my work evolved from PR #171 to #184 and credit the artwork to the original project. This script does not establish results until I perform the walkthrough.

### Historical evidence from PR #184

I include full screenshots from **November 5, 2026**. They come from the original files associated with the PR and show a build from before its final merge.

<img src="docs/img/pow-menu-2026-11-05.png" width="300" alt="POW menu with Collectibles and version 1.0.0.21 visible">

**P-01. Menu integration.** The menu includes Collectibles without a separate Multimedia entry. The visible version is 1.0.0.21. Original file: `Screenshot_20261105_185102.png`.

<img src="docs/img/pow-peleadores-2026-11-05.png" width="300" alt="Collectibles with Fighters and Maps tabs, a search field and 22 results">

**P-02. Catalog and search.** The screenshot shows both sections, the search field and fighter cards. The counter displays 22 results in this earlier build, rather than the 23 documented after the final merge. Original file: `Screenshot_20261105_184901.png`.

<img src="docs/img/pow-visor-2026-11-05.png" width="300" alt="Yoalli Ehécatl image viewer with a sprite sheet and zoom out, fit, zoom in and close controls">

**P-03. Image viewer.** The screenshot shows the sprite sheet and viewer controls. It does not independently demonstrate the maximum zoom level or touch behavior. Original file: `Screenshot_20261105_184954.png`.

[PR #184](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/184) retains the [historical gallery video](https://github.com/user-attachments/assets/09310923-58ac-4e26-aab9-d14e18ced7da) and screenshots. [PR #171](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/171) retains videos and images of my first gallery. This evidence complements the final recording while preserving the distinction between versions.
