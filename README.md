# Nvidium (Forge 1.19.2 Port)

An unofficial **Minecraft 1.19.2 Forge** port of [Nvidium](https://github.com/MCRcortex/nvidium) (originally created by **Cortex** for Fabric/Sodium), adapted to work with **Embeddium** and **Oculus**.

Nvidium replaces terrain rendering with an NVIDIA Mesh Shaders pipeline, drastically improving performance and allowing extended render distances on compatible GPUs.

## Requirements

- **Minecraft:** `1.19.2`
- **Minecraft Forge:** `43.2.0+` (tested on `43.4.0` / `43.5.2`)
- **Embeddium:** `0.3.18.1+mc1.19.2` (or compatible `0.3.x` release for 1.19.2)
- **GPU:** NVIDIA Turing (GTX 16xx / RTX 20xx) or newer with OpenGL Mesh Shader support
- **Java:** Java 17+

## Mod Compatibility

- **Oculus:** Supported — when a shader pack is enabled, Nvidium automatically disables itself and falls back to Embeddium/Oculus rendering.
- **Async BFS:** Not included on 1.19.2; Embeddium's native chunk graph traversal is used for compatibility with block entities and animated textures.

## Building from Source

Requires **JDK 17**:

```bash
./gradlew build
```

On Windows PowerShell:

```powershell
.\gradlew.bat build
```

The compiled mod JAR will be output to `build/libs/`.

## License

This project is licensed under the **GNU Lesser General Public License v3.0 (LGPL-3.0)** — see [LICENSE.txt](LICENSE.txt) for details.

Original Nvidium mod by **Cortex**.
