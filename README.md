# William Wang

**Software architect · iOS & smart homes**　 Xiamen, China　 /　 [中文](https://github.com/wangwayhome/wangwayhome/blob/main/README.zh-CN.md)　 /　 [LinkedIn](https://www.linkedin.com/in/william-wang-895a33210/)

I’ve spent over a decade building iOS apps. At Xiamen Leelen Smart Technology Co., Ltd., I work on device setup, access control, and video intercoms.

## [swift-mcp-matter](https://github.com/wangwayhome/swift-mcp-matter#english) · Matter control on macOS

> Turn off the light we just used, then check whether it’s off.

I built a local MCP server in Swift using Apple’s `Matter.framework`. It lets Codex control Matter devices directly from a Mac over the local network.

I tested it with a Matter over Thread light. Codex turned the light on and off, reading its state back after each command. Home Assistant, paired with the same light through Multi-Admin, recorded both changes.

[Connect Codex](https://github.com/wangwayhome/swift-mcp-matter#connect-codex) · [Try the light control example](https://github.com/wangwayhome/swift-mcp-matter#control-a-light-with-natural-language) · [Hardware verification (Chinese)](https://github.com/wangwayhome/swift-mcp-matter/blob/main/docs/hardware-verification.md)

## [RoomClimate](https://github.com/wangwayhome/RoomClimate) · SwiftUI + ESP32

How long should a disconnected sensor keep showing a temperature? This iOS sample discovers an ESP32-C3 over Bonjour and plots SHT40 readings. Try **Demo → Pause** without hardware. After ten seconds the reading turns gray and the app marks it stale.

[Explore the iOS app](https://github.com/wangwayhome/RoomClimate/tree/main/iOS) · [Sensor firmware](https://github.com/wangwayhome/RoomClimate/tree/main/Firmware/RoomNode) · [Packet tests](https://github.com/wangwayhome/RoomClimate/tree/main/Tests)

## Can a voice assistant still find the right light after you move it?

“Turn that light off” sounds simple. But what if someone renamed the light or paired it with a different gateway since the last conversation?

In [my paper on closed-loop control for smart homes](https://kns.cnki.net/kcms2/article/abstract?v=AmeFknL5qUNqBoB_3Gz7c_2MzlbpDwx6vajYzSz3mR4rWCfhjM-OsuOmK-6gM_Z8AOq-NpN9ebZxf6QcHA0Ge3j3eplr_qsTYmkev0krM6TBNcHLnvnJZjFZV9EFXM52pgR6UUrQkeDKnk-Xzv2NV5i_rqnp-1-XdFxu-L-6aKjCwqS4C6VRIA==), I explored two checks. Before sending a command, refresh the device list and verify the target. Afterwards, read the device state again. A gateway can acknowledge a command while the light is still on.

Published in *中国安防*, 2026, issue 9, pp. 29–31, under my Chinese name 王伟宏.

## iOS projects & notes

| Project | What to explore |
| --- | --- |
| [WHPocketNotes](https://github.com/wangwayhome/WHPocketNotes) | An offline notes app with local search. See [how one note stores multiple images](https://github.com/wangwayhome/WHPocketNotes/pull/2). |
| [TaggedPointer](https://github.com/wangwayhome/TaggedPointer) | An Objective-C crash investigation comparing behavior with tagged pointers enabled and disabled. In Chinese. |
| [UITextField-Category](https://github.com/wangwayhome/UITextField-Category) | An Objective-C category that limits text input without repeating delegate code. |
| [3DARKitWDemo](https://github.com/wangwayhome/3DARKitWDemo) | An early experiment with 3D content in ARKit. |

## Smart home patents

I’m a named inventor on three granted Chinese patents. I co-invented the multi-channel control method with 楼泽君.

| Granted | Engineering question | Patent |
| --- | --- | --- |
| 2026-11-17 | How can installers hand over a preconfigured home and retire their temporary access? | [CN121485940B](http://epub.cnipa.gov.cn/patent/CN121485940B) |
| 2026-07-21 | How should an app switch control channels as network conditions change? | [CN121325636B](https://patents.google.com/patent/CN121325636B/zh) |
| 2025-12-19 | How can devices stagger their replies during setup on a local network? | [CN119946663B](http://epub.cnipa.gov.cn/patent/CN119946663B) |

I’m experimenting with Home Assistant and Apple Home. If you work on device discovery, HomeKit, or testing iOS apps with real hardware, [let’s compare notes](https://www.linkedin.com/in/william-wang-895a33210/).
