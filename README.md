<div align="center">

<img src="assets/banner.svg" width="100%" alt="LiquidBounce iOS">

![Minecraft_1.21.11](https://img.shields.io/badge/Minecraft_1.21.11-000000?style=for-the-badge&labelColor=000000&color=4677ff)
![Loader-Fabric](https://img.shields.io/badge/Loader-Fabric-000000?style=for-the-badge&labelColor=000000&color=4677ff)
![Platform-iOS](https://img.shields.io/badge/Platform-iOS-000000?style=for-the-badge&labelColor=000000&color=4677ff&logo=apple&logoColor=4677ff)
![Status-Experimental](https://img.shields.io/badge/Status-Experimental-000000?style=for-the-badge&labelColor=000000&color=4677ff)

</div>

> [!IMPORTANT]
> This is an **unofficial, experimental** port of [LiquidBounce](https://github.com/CCBlueX/LiquidBounce) 0.37.0 by CCBlueX. It is not affiliated with the original team, so please do not report its issues to them.

<img src="assets/h-features.svg" width="100%" alt="Features">

<img src="assets/clickgui.svg" width="100%" alt="Feature overview">

- The original web theme, rendered with WKWebView instead of CEF
- Interface size follows your **GUI Scale** setting
- Touches reach the game outside LiquidBounce menus
- Deep learning and Discord RPC are disabled on iOS

<img src="assets/h-requirements.svg" width="100%" alt="Requirements">

![iOS_Java_Launcher](https://img.shields.io/badge/iOS_Java_Launcher-000000?style=for-the-badge&labelColor=000000&color=4677ff&logo=apple&logoColor=4677ff)
![Minecraft-1.21.11](https://img.shields.io/badge/Minecraft-1.21.11-000000?style=for-the-badge&labelColor=000000&color=4677ff)
![Fabric-Loader](https://img.shields.io/badge/Fabric-Loader-000000?style=for-the-badge&labelColor=000000&color=4677ff)
![Fabric-API](https://img.shields.io/badge/Fabric-API-000000?style=for-the-badge&labelColor=000000&color=4677ff)
![Fabric_Language-Kotlin](https://img.shields.io/badge/Fabric_Language-Kotlin-000000?style=for-the-badge&labelColor=000000&color=4677ff&logo=kotlin&logoColor=4677ff)
![Java-21](https://img.shields.io/badge/Java-21-000000?style=for-the-badge&labelColor=000000&color=4677ff&logo=openjdk&logoColor=4677ff)

Tested with the **Witch** launcher. Enable JIT if your launcher needs it.

<img src="assets/h-installation.svg" width="100%" alt="Installation">

1. Download the jar from the **Actions** tab of this repository.
2. Put it in your `mods` folder together with the requirements.
3. Remove the standalone MCEF mod, if you added one.
4. Launch the game.

<img src="assets/h-building.svg" width="100%" alt="Building">

Run the **Build from zip** workflow from the **Actions** tab, or build on a computer with JDK 21:

```bash
./gradlew assemble
```

<img src="assets/h-notes.svg" width="100%" alt="Notes">

- Not guaranteed to work on every device or launcher
- Android is not supported
- Most servers ban cheats. Use it in singleplayer or where it is allowed

<img src="assets/h-issues.svg" width="100%" alt="Reporting Issues">

Open an issue with your `latest.log`, device model, iOS version, launcher and a screenshot. Remove personal data from the log first.

<img src="assets/h-license.svg" width="100%" alt="License">

GPL-3.0, same as the original project. Keep the `LICENSE` file and publish the source of any jar you distribute.
