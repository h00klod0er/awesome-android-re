# Awesome Android Reverse Engineering

[简体中文](README.md) · **English**

A curated directory for inspecting Android apps and binaries, from APK and DEX analysis to runtime instrumentation and Model Context Protocol (MCP) integrations. See the [companion reverse-engineering MCP directory](https://github.com/h00klod0er/awesome-re-mcp/blob/main/README.en.md) for desktop and native-binary tools.

The [Chinese edition](README.md) carries the full catalog and automatically refreshed GitHub star counts and last-push dates. This English edition focuses on core tools, integrations, and learning resources.

## Contents

- [Start here](#start-here)
- [Android MCP](#android-mcp)
- [Static analysis](#static-analysis)
- [Runtime analysis](#runtime-analysis)
- [Android frameworks](#android-frameworks)
- [Learning resources and related lists](#learning-resources-and-related-lists)
- [Contributing](#contributing)
- [Responsible use](#responsible-use)
- [License](#license)

## Start here

| Project | What it does |
| --- | --- |
| [skylot/jadx](https://github.com/skylot/jadx) | Decompile DEX to Java-like source and browse an APK in a GUI or from the command line. |
| [iBotPeaches/Apktool](https://github.com/iBotPeaches/Apktool) | Decode Android resources, the manifest, and smali. |
| [JesusFreke/smali](https://github.com/JesusFreke/smali) | Assembler and disassembler for Dalvik DEX bytecode. |
| [pxb1988/dex2jar](https://github.com/pxb1988/dex2jar) | Convert DEX and JAR files for inspection with Java tooling. |
| [androguard/androguard](https://github.com/androguard/androguard) | Python APIs for APK and DEX parsing, cross-references, and control-flow analysis. |
| [frida/frida](https://github.com/frida/frida) | Cross-platform runtime instrumentation for observing Java and native code. |

## Android MCP

| Project | What it does |
| --- | --- |
| [zinja-coder/jadx-ai-mcp](https://github.com/zinja-coder/jadx-ai-mcp) | JADX plugin for exposing decompiled code and other analysis results to MCP clients. |
| [zinja-coder/jadx-mcp-server](https://github.com/zinja-coder/jadx-mcp-server) | Standalone server for the JADX AI integration. |
| [zinja-coder/apktool-mcp-server](https://github.com/zinja-coder/apktool-mcp-server) | Apktool integration for working with manifests, resources, and smali. |
| [boy-offi9-inc/hexforge-gateway](https://github.com/boy-offi9-inc/hexforge-gateway) | Self-hosted Android analysis workspace with local tool integrations and evidence tracking. Listed in the MCP Registry. |
| [cbxss/frida-mcp](https://github.com/cbxss/frida-mcp) | Python MCP integration for inspecting processes and Java runtime behavior. |
| [majimboo/rexd-frida-mcp](https://github.com/majimboo/rexd-frida-mcp) | General Frida integration for runtime analysis. |

## Static analysis

| Project | What it does |
| --- | --- |
| [google/android-classyshark](https://github.com/google/android-classyshark) | Lightweight browser for Android bytecode and package contents. |
| [dwisiswant0/apkleaks](https://github.com/dwisiswant0/apkleaks) | Review packaged strings for URLs, endpoints, and accidentally embedded secrets. |
| [rednaga/APKiD](https://github.com/rednaga/APKiD) | Identify compilers, packers, and obfuscators in Android packages. |
| [linkedin/qark](https://github.com/linkedin/qark) | Static checks for Android application security issues. |
| [patrickfav/uber-apk-signer](https://github.com/patrickfav/uber-apk-signer) | APK signing and alignment utility. |
| [reversenseorg/dexcalibur](https://github.com/reversenseorg/dexcalibur) | Android reverse-engineering workbench combining static and runtime analysis. |
| [bkerler/edl](https://github.com/bkerler/edl) | Qualcomm EDL and Firehose tooling for low-level device and firmware research. |
| [ChowChowSonic/apkhound](https://github.com/ChowChowSonic/apkhound) | Rust CLI for method-level DEX diffs, permission changes, and call graphs across APK versions. |
| [SHalimoosavi/SYJ-RE-Workstation](https://github.com/SHalimoosavi/SYJ-RE-Workstation) | Early Bash toolkit for local APK evidence reports: SHA-256, permissions, manifest data, and archive contents. |

## Runtime analysis

| Project | What it does |
| --- | --- |
| [sensepost/objection](https://github.com/sensepost/objection) | Frida-based CLI for exploring an app's runtime, including class and method inspection. |
| [ReversecLabs/drozer](https://github.com/ReversecLabs/drozer) | Interactive assessment of Android application components and IPC. |
| [m0bilesecurity/RMS-Runtime-Mobile-Security](https://github.com/m0bilesecurity/RMS-Runtime-Mobile-Security) | Web interface for inspecting mobile application behavior with Frida. |
| [nccgroup/house](https://github.com/nccgroup/house) | Web interface for runtime-analysis research. |
| [dpnishant/appmon](https://github.com/dpnishant/appmon) | Runtime monitoring toolkit for mobile applications. |
| [frida/frida-java-bridge](https://github.com/frida/frida-java-bridge) | Frida's Java runtime interoperability component. |
| [chame1eon/jnitrace](https://github.com/chame1eon/jnitrace) | Trace Android JNI calls while investigating native code. |
| [Areizen/JNI-Frida-Hook](https://github.com/Areizen/JNI-Frida-Hook) | Examples for studying interactions at the JNI boundary. |

## Android frameworks

| Project | What it does |
| --- | --- |
| [topjohnwu/Magisk](https://github.com/topjohnwu/Magisk) | Systemless Android root and module framework. |
| [tiann/KernelSU](https://github.com/tiann/KernelSU) | Kernel-based Android root management. |
| [LSPosed/LSPosed](https://github.com/LSPosed/LSPosed) | Xposed-style framework for Android runtime modules. |
| [LSPosed/LSPlant](https://github.com/LSPosed/LSPlant) | ART instrumentation library for module developers. |

## Learning resources and related lists

| Project | What it does |
| --- | --- |
| [OWASP/mastg](https://github.com/OWASP/mastg) | OWASP Mobile Application Security Testing Guide. |
| [r0ysue/AndroidSecurityStudy](https://github.com/r0ysue/AndroidSecurityStudy) | Chinese-language Android security study materials. |
| [maddiestone/AndroidAppRE](https://github.com/maddiestone/AndroidAppRE) | Android application reverse-engineering workshop. |
| [cryptax/androidre](https://github.com/cryptax/androidre) | Notes and scripts for learning Android reverse engineering. |
| [dweinstein/awesome-frida](https://github.com/dweinstein/awesome-frida) | Directory of Frida resources. |
| [ashishb/android-security-awesome](https://github.com/ashishb/android-security-awesome) | Broader collection of Android security resources. |

## Contributing

For a new entry, include a public repository or official documentation link, the category, a short description, and any important platform or dependency limits. Tools should directly support Android reverse engineering or mobile security research.

## Responsible use

This repository is a directory, not an endorsement. Analyze only applications, devices, firmware, and files you own or are authorized to assess. Follow applicable laws and software licenses.

## License

This directory is dedicated to the public domain under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/). Third-party projects retain their own licenses.
