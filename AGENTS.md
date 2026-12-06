# Working with libmpv-android as an AI agent

`libmpv-android` builds and packages `libmpv.so`, FFmpeg shared libraries, and the JNI/Kotlin Android wrapper (`io.github.cd16d:libmpv`) into an Android AAR with 16 KiB ELF page alignment.

## Fork Customizations

Compared to `upstream/main` (`jarnedemeulemeester/libmpv-android`), this fork adds:
- Minimal FFmpeg audio filter support (`pan`, `equalizer`, `lowshelf`, `highshelf`, `acompressor`, `alimiter`, `aresample`, `aformat`, `anull`) for Findroid's Dialogue Boost (`buildscripts/scripts/ffmpeg.sh`).
- Native 10-bit HDR (HDR10/HLG) OpenGL ES EGL output support via `libplacebo` (`colorspace_hint` + SMPTE ST 2086 / CTA-861.3 metadata) and `mpv` (`recreate_surface` + 10-bit `R10G10B10A2` EGLConfig with 8-bit fallback) patches in `buildscripts/patches/`.

## Rules for Working on the Project

1. The active development and release branch is `main` (`upstream/main` merges into `main`).
2. Keep commits clean, written in English, and following Conventional Commits (`type(scope): short description`).
3. Keep native patches in `buildscripts/patches/<dep>/` with strict **LF (`\n`)** line endings and UTF-8 without BOM so `buildscripts/patch.sh` applies cleanly on Linux CI.
4. Keep `buildscripts/check-aar.sh` passing for all 4 ABIs (`armeabi-v7a`, `arm64-v8a`, `x86`, `x86_64`) with 16 KiB alignment on 64-bit ABIs.
5. Never commit, push, or tag unless explicitly requested by the user.

## Automated Release Workflow

When the user explicitly requests a release:
1. Ensure all changes are committed on `main` and pushed (`git push origin main`).
2. Determine the preceding tag chronologically (`git tag -l --sort=-creatordate "v*"`) and the upstream base version (e.g. `1.1.0`).
3. Release tags MUST strictly follow the naming scheme:
   `v<UPSTREAM_VERSION>-hdr-filters.<N>` (for example: `v1.1.0-hdr-filters.1`, `v1.1.0-hdr-filters.2`, etc.).
   - Use lowercase and `-` separators only (never `+`, which breaks Maven Central / Sonatype artifact URLs).
   - Increment `<N>` by 1 from the highest existing `v<UPSTREAM_VERSION>-hdr-filters.*` tag (starting at `.1` for a new base version or suffix).
4. Update the fallback version in `libmpv/build.gradle.kts` (`getOrElse("<VERSION>")`) to match before tagging if needed.
5. Create and push an annotated tag:
   ```bash
   git tag -a <tag_name> -m "libmpv <version>"
   git push origin <tag_name>
   ```
6. Pushing the `v*` tag triggers `.github/workflows/publish.yaml`, which builds all ABIs, runs `check-aar.sh`, creates the GitHub Release (AAR + GPL source tarball), and publishes `io.github.cd16d:libmpv:<version>` to Maven Central.
7. Generate polished English release notes for the GitHub Release description.
