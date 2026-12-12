> This template now lives in [Wizzard/void-repo](https://git.deadzone.lol/Wizzard/void-repo) under `srcpkgs/mullvad-vpn`. That repo also publishes prebuilt packages, so you can `xbps-install` it instead of building: its README has the setup.
>
> This repo still gets every template update, pushed automatically from void-repo, so building it with xbps-src keeps working. Please send issues and changes to void-repo.

## Usage

clone this repo into your `void-packages/srcpkgs` folder with the following commands:

```bash
cd void-packages/srcpkgs
git clone https://git.deadzone.lol/Wizzard/mullvad-vpn-void mullvad-vpn
```

(it must be named mullvad-vpn)