name: Build TriCord

on:
  workflow_dispatch:
    inputs:
      create_release:
        description: "GitHub Releaseを作成する（QRコードによるFBIリモートインストールに必須）"
        type: boolean
        default: true
      include_3dsx:
        description: "成果物に .3dsx と .smdh を含める"
        type: boolean
        default: false

env:
  MAKEROM_URL: "https://github.com/3DSGuy/Project_CTR/releases/download/makerom-v0.19.0/makerom-v0.19.0-ubuntu_x86_64.zip"
  BANNERTOOL_URL: "https://github.com/diasurgical/bannertool/releases/download/1.2.0/bannertool.zip"

jobs:
  build:
    runs-on: ubuntu-latest
    container: devkitpro/devkitarm:latest
    permissions:
      contents: write

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Set build timestamp (JST)
        id: meta
        run: |
          echo "timestamp=$(TZ='Asia/Tokyo' date +'%Y%m%d-%H%M%S')" >> "$GITHUB_OUTPUT"

      - name: Install build tools
        run: |
          set -e
          export DEBIAN_FRONTEND=noninteractive
          apt-get update
          PKGS="git curl ca-certificates unzip zip build-essential cmake pkg-config patch xz-utils bzip2"
          if [ "${{ inputs.create_release }}" = "true" ]; then
            PKGS="$PKGS qrencode"
          fi
          apt-get install -y --no-install-recommends $PKGS

      - name: Cache 3DS libraries (devkitPro portlibs)
        id: cache-dkp
        uses: actions/cache@v4
        with:
          path: /opt/devkitpro/portlibs/3ds
          key: dkp-portlibs-3ds-v3-${{ hashFiles('**/Makefile', '**/CMakeLists.txt') }}
          restore-keys: |
            dkp-portlibs-3ds-v3-

      - name: Install the 3DS libraries
        run: |
          set -e
          PORTLIBS="/opt/devkitpro/portlibs/3ds"
          if [ -f "$PORTLIBS/lib/libz.a" ] && [ -f "$PORTLIBS/lib/libmbedtls.a" ] && [ -f "$PORTLIBS/lib/libcurl.a" ]; then
            echo "All required 3DS libraries are already present."
            exit 0
          fi
          rm -f /var/lib/pacman/db.lck
          for conf in /etc/pacman.conf /opt/devkitpro/pacman/etc/pacman.conf; do
            if [ -f "$conf" ] && ! grep -q '^XferCommand' "$conf"; then
              sed -i '/^\[options\]/a XferCommand = /usr/bin/curl -L -C - -f -A "dkp-pacman" -o %o %u' "$conf"
            fi
          done
          if dkp-pacman -Syu --noconfirm --needed 3ds-dev 3ds-curl 3ds-mbedtls 3ds-zlib; then
            echo "Installed 3DS libraries via dkp-pacman."
            exit 0
          fi
          echo "dkp-pacman failed (e.g. 403 from pkg.devkitpro.org). Building portlibs from devkitPro/pacman-packages..."
          git clone --depth=1 https://github.com/devkitPro/pacman-packages.git /tmp/dkp-pkgs
          build_pkgbuild() {
            local pkg_dir="/tmp/dkp-pkgs/$1"
            local work_dir="/tmp/work-$(basename "$1")"
            local pkg_out="/tmp/out-$(basename "$1")"
            rm -rf "$work_dir" "$pkg_out"
            mkdir -p "$work_dir" "$pkg_out"
            cp -a "$pkg_dir"/. "$work_dir"/
            (
              cd "$work_dir"
              export srcdir="$work_dir"
              export pkgdir="$pkg_out"
              unset -f prepare build package 2>/dev/null || true
              source ./PKGBUILD
              for src in "${source[@]}"; do
                local url="${src#*::}"
                local fname="${src%%::*}"
                if [[ "$src" != *"::"* ]]; then
                  fname="$(basename "$url")"
                fi
                if [[ "$url" == http://* || "$url" == https://* || "$url" == ftp://* ]]; then
                  curl -fsSL -L -o "$fname" "$url"
                  case "$fname" in
                    *.tar.gz|*.tgz) tar -xzf "$fname" ;;
                    *.tar.xz|*.txz) tar -xJf "$fname" ;;
                    *.tar.bz2|*.tbz2) tar -xjf "$fname" ;;
                    *.zip) unzip -q -o "$fname" ;;
                  esac
                fi
              done
              if declare -f prepare >/dev/null; then
                (cd "$srcdir" && prepare)
              fi
              (cd "$srcdir" && build)
              (cd "$srcdir" && package)
            )
            cp -a "$pkg_out"/* /
            rm -rf "$work_dir" "$pkg_out"
          }
          build_pkgbuild 3ds/zlib
          build_pkgbuild 3ds/mbedtls
          build_pkgbuild 3ds/curl
          rm -rf /tmp/dkp-pkgs

      - name: Cache makerom and bannertool
        id: cache-tools
        uses: actions/cache@v4
        with:
          path: bin
          key: 3ds-tools-v3-${{ hashFiles('.github/workflows/build.yml') }}
          restore-keys: |
            3ds-tools-v3-

      - name: Setup makerom in current path
        run: |
          set -e
          BIN_DIR="$GITHUB_WORKSPACE/bin"
          mkdir -p "$BIN_DIR"
          echo "$BIN_DIR" >> "$GITHUB_PATH"
          export PATH="$BIN_DIR:$PATH"
          if [ ! -x "$BIN_DIR/makerom" ]; then
            echo "Downloading makerom from ${{ env.MAKEROM_URL }}"
            curl -fsSL -o makerom.zip "${{ env.MAKEROM_URL }}"
            unzip -o makerom.zip -d makerom-bin
            MAKEROM_SRC="$(find makerom-bin -type f -name makerom | head -n 1)"
            if [ -z "$MAKEROM_SRC" ]; then
              echo "makerom binary not found in archive" >&2
              exit 1
            fi
            install -m 755 "$MAKEROM_SRC" "$BIN_DIR/makerom"
            rm -rf makerom.zip makerom-bin
          fi
          makerom -help | head -n 5 || true

      - name: Setup bannertool in current path
        run: |
          set -e
          BIN_DIR="$GITHUB_WORKSPACE/bin"
          mkdir -p "$BIN_DIR"
          echo "$BIN_DIR" >> "$GITHUB_PATH"
          export PATH="$BIN_DIR:$PATH"
          if [ ! -x "$BIN_DIR/bannertool" ]; then
            echo "Downloading bannertool from ${{ env.BANNERTOOL_URL }}"
            curl -fsSL -o bannertool.zip "${{ env.BANNERTOOL_URL }}"
            unzip -q -o bannertool.zip -d bannertool-src
            SRC_DIR="$(find bannertool-src -maxdepth 2 -name "Makefile" -exec dirname {} \; | head -n 1)"
            if [ -z "$SRC_DIR" ]; then
              echo "Makefile not found in bannertool archive" >&2
              exit 1
            fi
            make -C "$SRC_DIR" -j"$(nproc)"
            BANNERTOOL_BIN="$(find "$SRC_DIR" -type f -executable -name "bannertool*" | head -n 1)"
            if [ -z "$BANNERTOOL_BIN" ]; then
              echo "bannertool binary not found after build" >&2
              exit 1
            fi
            install -m 755 "$BANNERTOOL_BIN" "$BIN_DIR/bannertool"
            rm -rf bannertool.zip bannertool-src
          fi
          bannertool -h | head -n 5 || true

      - name: Build
        run: |
          set -e
          make cia -j"$(nproc)"
          if [ "${{ inputs.include_3dsx }}" = "true" ]; then
            make 3dsx -j"$(nproc)"
          fi

      - name: Upload Artifacts
        uses: actions/upload-artifact@v4
        with:
          name: TriCord-${{ steps.meta.outputs.timestamp }}
          path: |
            TriCord.cia
            ${{ inputs.include_3dsx && 'TriCord.3dsx' || '' }}
            ${{ inputs.include_3dsx && 'TriCord.smdh' || '' }}
          if-no-files-found: error

      - name: Publish Release
        if: ${{ inputs.create_release }}
        uses: softprops/action-gh-release@v2
        with:
          tag_name: build-${{ steps.meta.outputs.timestamp }}
          name: TriCord (${{ steps.meta.outputs.timestamp }})
          files: |
            TriCord.cia
            ${{ inputs.include_3dsx && 'TriCord.3dsx' || '' }}
            ${{ inputs.include_3dsx && 'TriCord.smdh' || '' }}

      - name: Print QR Code in Step Summary
        if: ${{ inputs.create_release }}
        run: |
          set -e
          CIA_URL="https://github.com/${{ github.repository }}/releases/download/build-${{ steps.meta.outputs.timestamp }}/TriCord.cia"
          echo "Download URL: $CIA_URL"
          {
            echo "## 3DS FBI リモートインストール用 QRコード"
            echo ""
            echo "URL: \`$CIA_URL\`"
            echo ""
            echo '```text'
            qrencode -t UTF8 "$CIA_URL"
            echo '```'
          } >> "$GITHUB_STEP_SUMMARY"
