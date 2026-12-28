<div align="center">

# <img src="https://api.iconify.design/lucide/smartphone.svg?color=%234677ff" width="32" height="32" align="center" alt=""> LiquidBounce iOS

**The original LiquidBounce interface, on iPhone**

![Minecraft](https://img.shields.io/badge/Minecraft-1.21.11-4677ff?style=for-the-badge)
![Fabric](https://img.shields.io/badge/Loader-Fabric-4677ff?style=for-the-badge)
![Platform](https://img.shields.io/badge/Platform-iOS-4677ff?style=for-the-badge&logo=apple)
![Status](https://img.shields.io/badge/Status-Experimental-orange?style=for-the-badge)

</div>

> [!IMPORTANT]
> This is an **unofficial, experimental** port of [LiquidBounce](https://github.com/CCBlueX/LiquidBounce) 0.37.0 by CCBlueX. It is not affiliated with the original team, so please do not report its issues to them.

## <img src="https://api.iconify.design/lucide/sparkles.svg?color=%234677ff" width="24" height="24" align="center" alt=""> Features

| | |
|:-:|---|
| <img src="https://api.iconify.design/lucide/monitor.svg?color=%234677ff" width="20" height="20" align="center" alt=""> | The original web theme, rendered with WKWebView instead of CEF |
| <img src="https://api.iconify.design/lucide/scaling.svg?color=%234677ff" width="20" height="20" align="center" alt=""> | Interface size follows your **GUI Scale** video setting |
| <img src="https://api.iconify.design/lucide/pointer.svg?color=%234677ff" width="20" height="20" align="center" alt=""> | Touches reach the game outside LiquidBounce menus |
| <img src="https://api.iconify.design/lucide/power-off.svg?color=%234677ff" width="20" height="20" align="center" alt=""> | Deep learning and Discord RPC are disabled on iOS |

## <img src="https://api.iconify.design/lucide/package.svg?color=%234677ff" width="24" height="24" align="center" alt=""> Requirements

| | |
|:-:|---|
| <img src="https://api.iconify.design/lucide/rocket.svg?color=%234677ff" width="20" height="20" align="center" alt=""> | A Java Edition launcher for iOS (tested with **Witch**), with JIT if it needs it |
| <img src="https://api.iconify.design/lucide/box.svg?color=%234677ff" width="20" height="20" align="center" alt=""> | Minecraft **1.21.11** with Fabric Loader |
| <img src="https://api.iconify.design/lucide/puzzle.svg?color=%234677ff" width="20" height="20" align="center" alt=""> | Fabric API |
| <img src="https://api.iconify.design/lucide/code.svg?color=%234677ff" width="20" height="20" align="center" alt=""> | Fabric Language Kotlin |

## <img src="https://api.iconify.design/lucide/download.svg?color=%234677ff" width="24" height="24" align="center" alt=""> Installation

1. Download the jar from the **Actions** tab of this repository.
2. Put it in your `mods` folder together with the requirements.
3. Remove the standalone MCEF mod, if you added one.
4. Launch the game.

## <img src="https://api.iconify.design/lucide/hammer.svg?color=%234677ff" width="24" height="24" align="center" alt=""> Building

Run the **Build from zip** workflow from the **Actions** tab, or build on a computer with JDK 21:

```bash
./gradlew assemble
```

## <img src="https://api.iconify.design/lucide/triangle-alert.svg?color=%234677ff" width="24" height="24" align="center" alt=""> Notes

| | |
|:-:|---|
| <img src="https://api.iconify.design/lucide/flask-conical.svg?color=%234677ff" width="20" height="20" align="center" alt=""> | Not guaranteed to work on every device or launcher |
| <img src="https://api.iconify.design/lucide/ban.svg?color=%234677ff" width="20" height="20" align="center" alt=""> | Android is not supported |
| <img src="https://api.iconify.design/lucide/shield.svg?color=%234677ff" width="20" height="20" align="center" alt=""> | Most servers ban cheats. Use it in singleplayer or where it is allowed |

## <img src="https://api.iconify.design/lucide/bug.svg?color=%234677ff" width="24" height="24" align="center" alt=""> Reporting Issues

Open an issue with your `latest.log`, device model, iOS version, launcher and a screenshot. Remove personal data from the log first.

## <img src="https://api.iconify.design/lucide/scale.svg?color=%234677ff" width="24" height="24" align="center" alt=""> License

GPL-3.0, same as the original project. Keep the `LICENSE` file and publish the source of any jar you distribute.
