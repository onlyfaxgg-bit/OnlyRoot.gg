# ONLYROOT.GG (readme by ai)

**Android Development • Source Builds • Community Project**

ONLYROOT.GG is an Android-based development project focused on providing a customizable application and an accessible source-code build environment.

---

## About

ONLYROOT.GG is designed to provide:

- An Android application package (APK).
- Accessible project source code.
- Automated Android builds through GitHub Actions.
- Community contributions and modifications.
- Downloadable build artifacts and releases.

## Project Structure

```text
ONLYROOT.GG/
├── .github/
│   └── workflows/
│       ├── android.yml
│       └── source.yml
│
├── rootbeer/
│   ├── app/
│   │   └── src/
│   ├── gradle/
│   ├── build.gradle.kts
│   ├── settings.gradle.kts
│   └── gradlew
│
├── LICENSE
└── README.md
```

## Downloads

You can find available builds in the repository's **GitHub Actions → Artifacts** section.

Official releases will be published under:

**Releases:** https://github.com/onlyfaxgg-bit/OnlyRoot.gg/releases

Available packages:

| Package | Description |
|---|---|
| Android APK | Compiled Android application |
| Source ZIP | Project source code |
| GitHub Repository | Complete development files |

## Building From Source

### Requirements

- Android Studio or Android SDK
- Java 17
- Git
- Internet connection for Gradle dependencies

### Clone the repository

```bash
git clone https://github.com/onlyfaxgg-bit/OnlyRoot.gg.git
```

### Enter the project directory

```bash
cd OnlyRoot.gg/rootbeer
```

### Build the APK

```bash
chmod +x gradlew
./gradlew assembleDebug
```

For a release build:

```bash
./gradlew assembleRelease
```

Build outputs are located in:

```text
app/build/outputs/apk/
```

Release builds require valid signing configuration.

## Automated Builds

This repository includes GitHub Actions workflows.

| Workflow | Purpose |
|---|---|
| `android.yml` | Builds the Android release APK |
| `source.yml` | Builds the project and packages its source |

To run a workflow manually:

1. Open the repository on GitHub.
2. Select **Actions**.
3. Choose the workflow.
4. Click **Run workflow**.
5. Download the generated artifact when complete.

## Contributing

Contributions are welcome.

You can contribute by:

- Reporting bugs.
- Suggesting improvements.
- Submitting pull requests.
- Improving documentation.
- Developing compatible features.

Please describe significant changes in your pull request.

## Redistribution

Redistribution and modification of original ONLYROOT.GG contributions are governed by the included `LICENSE` file.

When redistributing:

- Preserve copyright notices.
- Include the applicable license.
- Credit the original project.
- Identify significant modifications.
- Respect third-party licenses.

Third-party components remain subject to their original licensing terms.

## Disclaimer

ONLYROOT.GG is provided for development and educational purposes.

The project is provided "AS IS", without warranties of any kind.

Users are responsible for ensuring that their use and redistribution comply with applicable laws, device requirements, and third-party licenses.

## Links

- **Repository:** https://github.com/onlyfaxgg-bit/OnlyRoot.gg
- **Releases:** https://github.com/onlyfaxgg-bit/OnlyRoot.gg/releases
- **Issues:** https://github.com/onlyfaxgg-bit/OnlyRoot.gg/issues

---

<p align="center">
  <b>ONLYROOT.GG</b><br>
  Community Development Project<br>
  © 2026 ONLYROOT.GG Contributors
</p>
