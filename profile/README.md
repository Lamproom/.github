# Lamproom

A railway's lamp room was where the signal lamps were cleaned, trimmed and lit. This one keeps the lamps in my waybar.

Each app here puts one lamp in the bar. Click it and a drawer slides out of that icon with the rest: what the machine is doing, what's building, which secrets an agent holds right now. They're built for Arch and Hyprland first, and most of them also run on macOS and Windows. They also talk to each other. Opening one drawer closes whichever one was open, a meeting that ends in Logbook queues its transcript in Switchyard behind any build, and Layover won't start the screensaver while Logbook is on air.

| App | The lamp |
|---|---|
| [Roundhouse](https://github.com/Lamproom/roundhouse) | The whole machine in one lamp: CPU, GPU, pressure, disks, shares and the build queue |
| [Switchyard](https://github.com/Lamproom/switchyard) | A dispatch board for the scripts you keep writing: builds, launches and deploys |
| [Waybill](https://github.com/Lamproom/waybill) | A Taskwarrior board for a desk where agents do the building |
| [Signal Box](https://github.com/Lamproom/credential-broker) | Agents run commands with your secrets but never see them, and you approve with a YubiKey touch |
| [Tablet](https://github.com/Lamproom/tablet) | The VPN lamp for openvpn3, with stale-tunnel checks and a way for agents to ask for the VPN |
| [Logbook](https://github.com/Lamproom/logbook) | One On Air lamp for meetings, screen captures, dictation and transcripts |
| [Layover](https://github.com/Lamproom/layover) | A Wayland screensaver that looks after your monitor, burn-in tested in CI |
| [Daypress](https://github.com/Lamproom/daypress) | A new vector botanical wallpaper every day |
| [Tender](https://github.com/Lamproom/tender) | A fuel gauge for paid image, music and 3D generation, so you see the cap before you hit it |
| [Timetable](https://github.com/Lamproom/timetable) | Your calendar in the clock: what's next, one-click join and three time zones |
| [Tannoy](https://github.com/Lamproom/tannoy) | Now playing from any MPRIS player, with cover art and a scrub drawer |
| [bar-anchor](https://github.com/Lamproom/bar-anchor) | The library under every drawer: it opens the panel from the icon you clicked |

When they reach the AUR the packages are named `lamproom-<app>` (`lamproom-switchyard`, `lamproom-tannoy-bin`). Until then each README says how to install it.

To see the whole bar running together, it's in my [dotfiles](https://github.com/NathanielInman/dotfiles).
