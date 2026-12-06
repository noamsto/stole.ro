---
title: "I moved to a Mac to keep my Linux setup. It changed my Linux setup instead."
date: 2026-12-06
draft: true
description: "I recreated my NixOS and Hyprland workflow on a work Mac. The scrolling layout is good enough that the Linux side may change too."
---

## Why a Mac

I'm starting a new job at Nvidia. Linux was an option, but the company's device management tools work less well there, and a Mac is simply the better laptop in that world. So I looked for a middle ground: keep the workflow I already had on NixOS, and run it on macOS.

I don't yet know how the management software will treat the tools I rely on. I hope it won't be a problem.

<!-- TODO(noam): once you've used the machine under MDM, say what it actually allowed or blocked. -->

## What I wasn't willing to give up

Three things.

Tiling, with numbered workspaces. Keyboard-driven everything: focus, move, launch, no hunting through a dock. And one Nix configuration across the machines I own, so the same packages, the same shell, and the same muscle memory show up wherever I sit down.

That's what I already have on NixOS with Hyprland. If the Mac couldn't do those, it wasn't going to work.

## The base

The configuration is split the same way it is on Linux. Shared modules live in [nix-config](https://github.com/noamsto/nix-config). A private hosts flake imports them and fills in the machine-specific parts: Homebrew casks, macOS defaults, window manager files.

Nix itself is Determinate Nix. nix-darwin owns the system. nix-homebrew owns Homebrew, so casks are declared and cleaned up on a switch. Home Manager is wired in as a nix-darwin module, which means the same `home/` modules I use on NixOS apply here. The Mac sets `desktop.mode` to `none`, so the Hyprland stack stays off.

Rebuilds are `nh darwin switch`. Fish is the login shell, the fonts I use in the terminal are installed system-wide, and a LaunchAgent follows macOS light and dark and restyles kitty, tmux, and the rest of the terminal tools.

None of this is the interesting part. It's the floor.

## The window manager

I started with AeroSpace. I could configure it from Nix and port the Hyprland binds onto it almost one-to-one, which I did in the public `home/darwin/aerospace.nix` module. It worked. It was also much clunkier than Hyprland, and far less smooth, especially once animations entered the picture. The overview mode is a good example: every window sits very far away.

I replaced it with OmniWM. It is more polished. The overview feels normal.

<!-- TODO(noam): screenshots of AeroSpace overview vs OmniWM overview, if you still have an AeroSpace shot or want a current OmniWM one with a short caption. -->

OmniWM is a Homebrew cask, not a Nix package. That's deliberate. macOS identifies an app by path plus signing identity. A nixpkgs bundle is ad-hoc signed and runs out of `/nix/store`, so the identity *is* the hashed store path, and every version bump looks like a brand-new app. Accessibility grants have to be clicked again. A cask is Developer ID-signed and lives at a fixed path under `/Applications`, so the grants survive upgrades. The config still comes from Nix.

The config is also a copy, not a symlink. OmniWM 0.9.0 reads `settings.luau` and saves atomically next to the resolved target. A Home Manager symlink into the Nix store made every save fail, and the app put up a blocked-writes dialog. Activation now installs a regular file after `linkGeneration`. I edit the template in the flake; GUI changes last only until the next switch, unless I copy them back.

```nix
# in the private hosts flake; nix-config still enables AeroSpace by default
programs.aerospace.enable = lib.mkForce false;

home.activation.omniwmSettings =
  lib.hm.dag.entryAfter ["linkGeneration"] ''
    run mkdir -p "$HOME/.config/omniwm"
    run rm -f "$HOME/.config/omniwm/settings.toml" \
      "$HOME/.config/omniwm/settings.luau" \
      "$HOME/.config/omniwm/init.luau"
    run install -m 0644 ${./omniwm-settings.luau} \
      "$HOME/.config/omniwm/settings.luau"
    run install -m 0644 ${./omniwm-init.luau} \
      "$HOME/.config/omniwm/init.luau"
  '';
```

## The twist

The part I didn't expect is the layout.

Hyprland's tiling looks good, and I like it, but it has a practical problem: each new window splits the space, and apps open small. A scrolling layout, the niri style, keeps every window a usable size. OmniWM can do either dwindle or niri. I set niri as the default, on all nine workspaces.

```luau
general = {
    defaultLayoutType = "niri",
    hyperKeyModifiers = "Option+Command",
    -- ...
},
```

Trying that on the Mac was a really good experience. Good enough that the Linux Nix configuration may change too. I moved to a Mac to keep my Linux setup. The Mac is now the reason I might change the Linux one.

<!-- TODO(noam): screenshot of the niri layout on the Mac, with a few windows at a usable size. -->

## Making the keyboard feel like home

nix-darwin can't do tap-versus-hold on Caps Lock. Karabiner can. Caps tapped is Escape, for vim. Caps held is Hyper, which I defined as Command+Option, not the more common Command+Control+Option.

The Command bit is the point. Terminals and tmux can bind Alt and Ctrl. They can't steal a chord that includes Cmd, so Hyper is exclusive to the window manager, the way Super is on Linux. Leaving Ctrl and Shift out of Hyper keeps both of them free as differentiators, so the Hyprland modifiers map directly: Hyper+Ctrl moves a window, Hyper+Shift moves it to a workspace or cycles workspaces.

The same Caps key becomes Super on the Linux machines, via xremap, so the finger doesn't change.

```nix
# https://github.com/noamsto/nix-config/blob/main/home/darwin/karabiner.nix
{
  type = "basic";
  from = {
    key_code = "caps_lock";
    modifiers.optional = ["any"];
  };
  to = [
    {
      key_code = "left_command";
      modifiers = ["left_option"];
    }
  ];
  to_if_alone = [{key_code = "escape";}];
}
```

The core Hyprland binds came across as they were. Hyper+H/J/K/L focuses. Hyper+Ctrl+H/J/K/L moves the window. Hyper+1 through 9, and Hyper+Shift+1 through 9, switch or send to a numbered workspace. Hyper+Shift+H/L cycles workspaces. Hyper+Q closes. Hyper+R toggles the split. Hyper+T floats. On Linux, Super+X toggles a messaging scratchpad; on the Mac, Hyper+X jumps to workspace 6, where Telegram and ZapFast are assigned.

Launcher muscle memory is split across two tools. Leader Key is a chord launcher, like a Hyprland submap: I hit the leader (Command+Option+Return) and then a mnemonic, C for kitty, B for Firefox, and so on. Tinycast replaced Raycast and took Command+Space, after Spotlight's hotkey was turned off in nix-darwin. Easy Move+Resize holds Hyper and drags: left-drag moves a window, right-drag resizes it, the way Super+drag works on a Hyprland float.

App launches and screenshots live in Karabiner, not in the window manager, so they keep working if the WM changes again.

## macOS fights back

The first surprise was `nh darwin switch` from a tmux pane.

Home Manager activation creates links in other apps' protected data folders, for example `~/Library/Application Support/Firefox`. macOS only allows that if the responsible app holds the app-data grant. A tmux pane has no app bundle, so the grant is refused. kitty holds it. A fish wrapper detects `nh darwin switch` inside tmux and asks kitty to run the command in a new tab.

```fish
# https://github.com/noamsto/nix-config/blob/main/home/darwin/nh.nix
function nh --wraps nh --description 'Run nh darwin switch in a kitty tab when inside tmux'
    if not set -q TMUX; or not test "$argv[1]" = darwin; or not test "$argv[2]" = switch
        command nh $argv
        return
    end
    # find $KITTY_LISTEN_ON, or a socket under /tmp/kitty-*
    kitten @ --to $socket launch --type=tab --cwd=$PWD --hold \
        --tab-title 'nh darwin switch' (status fish-path) -l -c $cmd
end
```

The same TCC rule hit the terminal itself. I run a kitty fork with bidirectional text support, and there is no cask for it. A nix-built `.app` signed ad-hoc would lose Accessibility, Automation, and Full Disk Access on every bump, and every CLI tool running inside the terminal uses those grants. A `postActivation` script copies the bundle to `/Applications/kitty.app` and re-signs it with a self-signed `kitty-bidi codesign` identity from the login keychain. Same path, same signer, grants survive. The bundle being replaced is moved aside rather than deleted, because the switch often runs inside that kitty, and deleting it mid-activation kills the process.

OmniWM was the other class of fight. It grabs hotkeys globally, so a plain Option or Control+Option chord never reaches kitty. Option+Shift+L swallowed tmux's next-window bind. Option+Period swallowed fish's `alt-.`. Control+Option+F swallowed fzf.fish's directory search. Option+T shadowed Claude Code. I moved the ones I still wanted onto Hyper and left the rest unassigned.

A smaller one, in the same family: Hyper includes Option, and Firefox enters Troubleshoot Mode if Option is held at launch. A LaunchAgent sets `MOZ_DISABLE_SAFE_MODE_KEY=1` so a Hyper launch bind doesn't do that.

## Where it still falls short

The Mac still isn't as smooth as Linux. Focus-follows-mouse, which I turned on in OmniWM, behaves a bit weird. Swiping right with it on can lead me right back, because the pointer lands on a large window from the previous view. Focus snaps to that window, and I end up where I started.

<!-- TODO(noam): if you want, spell out the focus-follows-mouse weirdness, and any other daily friction (manual TCC prompts, tools still gated off darwin, the OmniShell bar not being in the flake). -->

And I don't yet know how the company's management software will get along with this stack. The whole point of the middle ground was to keep a keyboard-driven, Nix-managed machine in an environment that prefers a Mac. Whether that holds is something I'll only find out by using it.

<!-- TODO(noam): close this properly after you've been on the managed machine for a while. -->
