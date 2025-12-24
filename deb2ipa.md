## Fish (`~/.config/fish/config.fish`)

```fish
function deb2ipa
    if test (count $argv) -eq 0
        echo "Usage: deb2ipa <file.deb>"
        return 1
    end

    set input "$argv[1]"

    if not test -f "$input"
        echo "Error: File not found"
        return 1
    end

    if not string match -q '*.deb' "$input"
        echo "Error: Not a .deb file"
        return 1
    end

    set deb_path (realpath "$input")
    set output (string replace '.deb' '.ipa' "$deb_path")
    set work_dir (mktemp -d)
    set start_dir (pwd)

    cd "$work_dir"

    if not ar -x "$deb_path" 2>/dev/null
        cd "$start_dir"
        rm -rf "$work_dir"
        echo "Error: Extraction failed"
        return 1
    end

    set tarball (find . -maxdepth 1 -name 'data.tar.*' -type f | head -1)

    if test -z "$tarball"
        cd "$start_dir"
        rm -rf "$work_dir"
        echo "Error: No data tarball"
        return 1
    end

    tar -xf "$tarball" 2>/dev/null

    set app_bundle (find . -name '*.app' -type d | head -1)

    if test -z "$app_bundle"
        cd "$start_dir"
        rm -rf "$work_dir"
        echo "Error: No .app found"
        return 1
    end

    mkdir Payload
    mv "$app_bundle" Payload/

    if not zip -r9q "$output" Payload
        cd "$start_dir"
        rm -rf "$work_dir"
        echo "Error: Zip failed"
        return 1
    end

    cd "$start_dir"
    rm -rf "$work_dir"
    echo "Created: $output"
end
```

---

## Bash (`~/.bashrc`)

```bash
deb2ipa() {
    if [[ -z "$1" ]]; then
        echo "Usage: deb2ipa <file.deb>"
        return 1
    fi

    local input="$1"

    if [[ ! -f "$input" ]]; then
        echo "Error: File not found"
        return 1
    fi

    if [[ "$input" != *.deb ]]; then
        echo "Error: Not a .deb file"
        return 1
    fi

    local deb_path=$(realpath "$input")
    local output="${deb_path%.deb}.ipa"
    local work_dir=$(mktemp -d)
    local start_dir=$(pwd)

    cd "$work_dir"

    if ! ar -x "$deb_path" 2>/dev/null; then
        cd "$start_dir"
        rm -rf "$work_dir"
        echo "Error: Extraction failed"
        return 1
    fi

    local tarball=$(find . -maxdepth 1 -name 'data.tar.*' -type f | head -1)

    if [[ -z "$tarball" ]]; then
        cd "$start_dir"
        rm -rf "$work_dir"
        echo "Error: No data tarball"
        return 1
    fi

    tar -xf "$tarball" 2>/dev/null

    local app_bundle=$(find . -name '*.app' -type d | head -1)

    if [[ -z "$app_bundle" ]]; then
        cd "$start_dir"
        rm -rf "$work_dir"
        echo "Error: No .app found"
        return 1
    fi

    mkdir Payload
    mv "$app_bundle" Payload/

    if ! zip -r9q "$output" Payload; then
        cd "$start_dir"
        rm -rf "$work_dir"
        echo "Error: Zip failed"
        return 1
    fi

    cd "$start_dir"
    rm -rf "$work_dir"
    echo "Created: $output"
}
```
