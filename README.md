# nixmedia

`nixmedia` declares media consumption and format-shifting for a host: the graphical players a
person opens (`players`), the GStreamer/plugin surface those players load to gain format support
(`plugins`), the tool that re-encodes an artifact already on disk (`transcode`), and the tools that
maintain a collection already owned (`library`). It does not capture, record, author, or stream.

The repository is one module in a family of independently usable `nix*` repositories, each owning a
single concern of a fleet. Its placement rules treat media as four distinct kinds of entry rather
than one list: a tool a person launches, a library an installed application loads, a tool that
re-encodes an existing artifact, and a tool that edits only the metadata of an existing artifact.
The two library-adjacent kinds each have their own group because they do not fit the player test.

Every selection group is empty by default. A host installs only the names it selects; an empty
selection is valid.

## How it fits together

| Layer | File | Role |
|---|---|---|
| Catalogue | `lib/media.nix` | One data table. Each name maps to a pacman package (`arch`), a nixpkgs attribute path (`nixpkgs`, or `null` when absent), and an optional `aur` flag (default `false`). |
| Policy | `modules/nixmedia.nix` | Declares the four selection lists and resolves them into the derived lists below. |
| NixOS backend | `modules/nixos.nix` | Imports the policy module and installs the resolved packages into `environment.systemPackages`. |
| Home Manager backend | `home/nixmedia.nix` | Imports the policy module and installs the resolved packages into `home.packages`. |
| Arch / system-manager backend | `modules/arch.nix` | Imports the policy module and installs nothing; the host's reconciler consumes the published lists. |

The exported modules take `pkgs` from whichever evaluation composes them. The `nixpkgs` input in
`flake.nix` is used only by this repository's own checks.

## Flake outputs

| Output | Points to |
|---|---|
| `nixosModules.nixmedia`, `nixosModules.default`, `nixosModules.install` | `modules/nixos.nix` |
| `homeManagerModules.nixmedia`, `homeManagerModules.default`, `homeManagerModules.install` | `home/nixmedia.nix` |
| `systemManagerModules.nixmedia`, `systemManagerModules.default`, `systemManagerModules.install` | `modules/arch.nix` |
| `lib.catalogue` | `import ./lib/media.nix { }` (the catalogue attribute set) |
| `checks.<system>.catalogue-eval` | `checks/catalogue-eval.nix`, for `x86_64-linux` and `aarch64-linux` |
| `formatter.<system>` | `nixfmt-rfc-style` |

The `nixmedia`, `default` and `install` aliases of each module set point at the same file.

## Options

All options live in the `nixmedia` namespace, declared in `modules/nixmedia.nix`.

| Option | Type | Default | Purpose |
|---|---|---|---|
| `nixmedia.players` | `listOf (enum [ "vlc" "shortwave" ])` | `[ ]` | Graphical media players to install. |
| `nixmedia.plugins` | `listOf (enum [ "gst-plugins-base" "gst-plugins-good" "gst-plugins-bad" "gst-plugins-ugly" "gst-libav" "gst-plugin-pipewire" "vlc-plugins-all" "libdvdcss" ])` | `[ ]` | GStreamer plugin/codec libraries and related runtime-loaded libraries to install. |
| `nixmedia.transcode` | `listOf (enum [ "handbrake" ])` | `[ ]` | Format-shifting/transcoding tools to install. |
| `nixmedia.library` | `listOf (enum [ "easytag" ])` | `[ ]` | Collection-maintenance tools (tag editors and the like) to install. |
| `nixmedia.selected` | `listOf attrs` | computed, read-only (internal) | The resolved catalogue entries for every name in the four groups above, flattened into one list. |
| `nixmedia.archPackages` | `listOf str` | computed, read-only | Selected entries that are official-repo pacman names, for the host's reconciler. |
| `nixmedia.aurPackages` | `listOf str` | computed, read-only | Selected entries that are AUR names, kept separate because `pacman -S` cannot resolve them. Empty for the current catalogue. |
| `nixmedia.nixosPackages` | `listOf str` | computed, read-only | Selected entries as dotted nixpkgs attribute names, for introspection. This is declared intent, not an install guarantee. |
| `nixmedia.unavailableOnNixos` | `listOf str` | computed, read-only | Selected entries with no nixpkgs equivalent, surfaced rather than silently dropped. |

## Catalogue

`lib/media.nix` is the authoritative table. Each entry has an Arch name, a nixpkgs attribute path
(or `null`), and an `aur` flag.

| Group | Name | Arch package | nixpkgs attribute |
|---|---|---|---|
| `players` | `vlc` | `vlc` | `vlc` |
| `players` | `shortwave` | `shortwave` | `shortwave` |
| `plugins` | `gst-plugins-base` | `gst-plugins-base` | `gst_all_1.gst-plugins-base` |
| `plugins` | `gst-plugins-good` | `gst-plugins-good` | `gst_all_1.gst-plugins-good` |
| `plugins` | `gst-plugins-bad` | `gst-plugins-bad` | `gst_all_1.gst-plugins-bad` |
| `plugins` | `gst-plugins-ugly` | `gst-plugins-ugly` | `gst_all_1.gst-plugins-ugly` |
| `plugins` | `gst-libav` | `gst-libav` | `gst_all_1.gst-libav` |
| `plugins` | `gst-plugin-pipewire` | `gst-plugin-pipewire` | `null` (the sink is built into the `pipewire` derivation) |
| `plugins` | `vlc-plugins-all` | `vlc-plugins-all` | `null` (nixpkgs ships vlc as one derivation with plugins built in) |
| `plugins` | `libdvdcss` | `libdvdcss` | `libdvdcss` |
| `transcode` | `handbrake` | `handbrake` | `handbrake` |
| `library` | `easytag` | `easytag` | `easytag` |

A `null` nixpkgs mapping means verified absent, not unverified. Entries with `null` appear in
`nixmedia.unavailableOnNixos`; the NixOS and Home Manager backends emit a warning for them instead
of installing them.

## Usage

### NixOS

```nix
{
  imports = [ inputs.nixmedia.nixosModules.default ];

  nixmedia = {
    players = [ "vlc" "shortwave" ];
    plugins = [
      "gst-plugins-base"
      "gst-plugins-good"
      "gst-plugins-bad"
      "gst-plugins-ugly"
      "gst-libav"
      "gst-plugin-pipewire"
      "vlc-plugins-all"
      "libdvdcss"
    ];
    transcode = [ "handbrake" ];
    library = [ "easytag" ];
  };
}
```

### Home Manager

```nix
{
  imports = [ inputs.nixmedia.homeManagerModules.default ];

  nixmedia.players = [ "vlc" ];
}
```

### Arch / system-manager

The Arch backend installs nothing itself. Wire the published lists into the host's reconciler:

```nix
{
  imports = [ inputs.nixmedia.systemManagerModules.default ];

  nixarch.packages.pacman = config.nixmedia.archPackages;
  nixarch.packages.aur = config.nixmedia.aurPackages;
}
```

## Integration with sibling repositories

- This flake declares no family repository as an input. Its only input is `nixpkgs`, and that input
  is used solely by this repository's own checks. The exported modules take `pkgs` from the
  consumer's evaluation, so composing `nixmedia` does not add a second nixpkgs to a consumer's
  closure.
- No sibling `nix*` flake currently lists this repository as an input. The `systemManagerModules`
  output publishes `nixmedia.archPackages` and `nixmedia.aurPackages` for a host-side reconciler to
  consume; `nixarch.packages.pacman` / `nixarch.packages.aur` are the names used in the module's own
  documentation.
- Ownership boundaries stated in the source: terminal-shaped tools (`ffmpeg`, `mpv`, `cmus`,
  `yazi`, `chafa`, `timg`, `yt-dlp`) belong to `nixsh`; VA-API drivers and other hardware-keyed
  graphics packages belong to `nixgpu`; the PipeWire daemon belongs to `nixaudio`, with
  `gst-plugin-pipewire` carrying only the GStreamer-side sink; streaming transport (sunshine,
  moonlight) belongs to `nixremote`; the file-manager preview pipeline belongs to `nixdesktop`;
  real-world capture belongs to `nixrecord`; authoring belongs to `nixcreative`. The `nixdev`
  repository owns libraries used directly from code.

## Checks and tests

### `checks.<system>.catalogue-eval`

Defined in `checks/catalogue-eval.nix` and exposed for `x86_64-linux` and `aarch64-linux`. It
evaluates `modules/nixmedia.nix` with `lib.evalModules` and asserts the selection and resolution
logic. It does not build packages.

The assertions cover:

- an empty selection resolves to nothing selected;
- `players = [ "vlc" ]` resolves to exactly one entry, with `archPackages = [ "vlc" ]` and no AUR
  names, and `nixosPackages = [ "vlc" ]`;
- `archPackages` and `aurPackages` never share a name;
- names that left the catalogue are rejected at evaluation time (`cmus`, moved to `nixsh`;
  `zathura`, dropped);
- all six GStreamer plugins resolve, `gst-plugin-pipewire` surfaces in `unavailableOnNixos`, and
  the other five carry their `gst_all_1.*` attribute paths;
- players and plugins compose in one selection;
- an unknown plugin name is rejected;
- `vlc-plugins-all` and `libdvdcss` resolve, with `vlc-plugins-all` unavailable on nixpkgs and
  `libdvdcss` present;
- `handbrake` resolves in `transcode` with a nixpkgs equivalent, and `ffmpeg` is rejected there;
- `vlc` and `shortwave` resolve together as players, with `shortwave` available on nixpkgs;
- `easytag` resolves in `library` with a nixpkgs equivalent, and `picard` is rejected there.

If every assertion passes the check returns `pkgs.emptyFile`; otherwise it throws with the list of
failing assertion names.

### Manual verification tools

These live in `experiments/` and are not wired into `nix flake check`:

- `experiments/validate-nixpkgs-names.nix` forces every non-`null` nixpkgs attribute in
  `lib/media.nix` against a real package set, so a renamed-to-`throw` attribute is caught. It is run
  with `nix-instantiate --eval --strict` and reports `checked` and `missing` lists.
- `experiments/verify-package-names.sh` reproduces the full verification: `pacman -Si` for the
  official Arch names, the AUR RPC for names marked `aur = true`, and the nixpkgs force-evaluation
  above.

CI selection is declared in `.ci/ccid.toml` and run by the shared `ccid` runner through
`.ci/run-cached.sh`: the `verify` job selects `native` and `list`, and the manual `heavy` job
selects `all-systems`.

## Repository layout

| Path | Purpose |
|---|---|
| `flake.nix` | Flake outputs listed above. |
| `lib/media.nix` | The catalogue and the placement rules for its four groups. |
| `modules/nixmedia.nix` | The option declarations and the resolution from selections to derived lists. |
| `modules/nixos.nix` | NixOS backend. |
| `home/nixmedia.nix` | Home Manager backend. |
| `modules/arch.nix` | Arch / system-manager backend. |
| `checks/catalogue-eval.nix` | The `nix flake check`-wired module-evaluation check. |
| `experiments/validate-nixpkgs-names.nix` | Force-evaluation check for every catalogued nixpkgs name. |
| `experiments/verify-package-names.sh` | Full Arch, AUR and nixpkgs name verification script. |
| `.ci/` | Check selection (`ccid.toml`, `jobs.json`) and the cached CI runner (`run-cached.sh`). |
| `.forgejo/workflows/` | Generated Forgejo Actions adapters for the `ci` and `heavy` jobs. |

## Licence

Outbound licence is `MIT OR Apache-2.0`. See `LICENSE-MIT` and `LICENSE-APACHE`; every source file carries `SPDX-License-Identifier: MIT OR Apache-2.0`.
