# jambo

This repository builds the GitHub debug APK for [Alimsuni Virtual Dialer](https://github.com/Projectkenya-m/msunivirtual).

To build it, run the **Build Android APK** workflow from the Actions tab. The workflow applies local Gradle compatibility fixes for the upstream project, then builds the documented GitHub debug variant. When it completes, download the `Alimsuni-Github-Debug-APK` artifact from the workflow run.