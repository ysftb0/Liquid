<div align="center">

<img src="https://raw.githubusercontent.com/CCBlueX/LiquidCloud/master/LiquidBounce/liquidbounceLogo.svg" width="100%" alt="LiquidBounce">

# LiquidBounce iOS

**The original LiquidBounce interface, on iPhone**

![Minecraft_1.21.11](https://img.shields.io/badge/Minecraft_1.21.11-0b2a5b?style=for-the-badge)
![Loader-Fabric](https://img.shields.io/badge/Loader-Fabric-0b2a5b?style=for-the-badge)
![Platform-iOS](https://img.shields.io/badge/Platform-iOS-0b2a5b?style=for-the-badge&logo=apple&logoColor=white)
![Status-Experimental](https://img.shields.io/badge/Status-Experimental-0b2a5b?style=for-the-badge)

</div>

> [!IMPORTANT]
> This is an **unofficial, experimental** port of [LiquidBounce](https://github.com/CCBlueX/LiquidBounce) 0.37.0 by CCBlueX. It is not affiliated with the original team, so please do not report its issues to them.

## <img src="https://api.iconify.design/lucide/sparkles.svg?color=%234677ff" width="24" height="24" align="absmiddle" alt=""> Features

| | |
|:-:|---|
| <img src="https://api.iconify.design/lucide/monitor.svg?color=%234677ff" width="20" height="20" align="absmiddle" alt=""> | The original web theme, rendered with WKWebView instead of CEF |
| <img src="https://api.iconify.design/lucide/scaling.svg?color=%234677ff" width="20" height="20" align="absmiddle" alt=""> | Interface size follows your **GUI Scale** video setting |
| <img src="https://api.iconify.design/lucide/pointer.svg?color=%234677ff" width="20" height="20" align="absmiddle" alt=""> | Touches reach the game outside LiquidBounce menus |
| <img src="https://api.iconify.design/lucide/power-off.svg?color=%234677ff" width="20" height="20" align="absmiddle" alt=""> | Deep learning and Discord RPC are disabled on iOS |

## <img src="https://api.iconify.design/lucide/package.svg?color=%234677ff" width="24" height="24" align="absmiddle" alt=""> Requirements

![iOS_Java_Launcher](https://img.shields.io/badge/iOS_Java_Launcher-0b2a5b?style=for-the-badge&logo=apple&logoColor=white)
![Minecraft-1.21.11](https://img.shields.io/badge/Minecraft-1.21.11-0b2a5b?style=for-the-badge)
![Fabric-Loader](https://img.shields.io/badge/Fabric-Loader-0b2a5b?style=for-the-badge)
![Fabric-API](https://img.shields.io/badge/Fabric-API-0b2a5b?style=for-the-badge)
![Fabric_Language-Kotlin](https://img.shields.io/badge/Fabric_Language-Kotlin-0b2a5b?style=for-the-badge&logo=kotlin&logoColor=white)
![Java-21](https://img.shields.io/badge/Java-21-0b2a5b?style=for-the-badge&logo=openjdk&logoColor=white)

Tested with the **Witch** launcher. Enable JIT if your launcher needs it.

## <img src="https://api.iconify.design/lucide/download.svg?color=%234677ff" width="24" height="24" align="absmiddle" alt=""> Installation

1. Download the jar from the **Actions** tab of this repository.
2. Put it in your `mods` folder together with the requirements.
3. Remove the standalone MCEF mod, if you added one.
4. Launch the game.

## <img src="https://api.iconify.design/lucide/hammer.svg?color=%234677ff" width="24" height="24" align="absmiddle" alt=""> Building

Run the **Build from zip** workflow from the **Actions** tab, or build on a computer with JDK 21:

```bash
./gradlew assemble
```

## <img src="https://api.iconify.design/lucide/triangle-alert.svg?color=%234677ff" width="24" height="24" align="absmiddle" alt=""> Notes

| | |
|:-:|---|
| <img src="https://api.iconify.design/lucide/flask-conical.svg?color=%234677ff" width="20" height="20" align="absmiddle" alt=""> | Not guaranteed to work on every device or launcher |
| <img src="https://api.iconify.design/lucide/ban.svg?color=%234677ff" width="20" height="20" align="absmiddle" alt=""> | Android is not supported |
| <img src="https://api.iconify.design/lucide/shield.svg?color=%234677ff" width="20" height="20" align="absmiddle" alt=""> | Most servers ban cheats. Use it in singleplayer or where it is allowed |

## <img src="https://api.iconify.design/lucide/bug.svg?color=%234677ff" width="24" height="24" align="absmiddle" alt=""> Reporting Issues

Open an issue with your `latest.log`, device model, iOS version, launcher and a screenshot. Remove personal data from the log first.

## <img src="https://api.iconify.design/lucide/scale.svg?color=%234677ff" width="24" height="24" align="absmiddle" alt=""> License

GPL-3.0, same as the original project. Keep the `LICENSE` file and publish the source of any jar you distribute.
