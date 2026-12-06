# Welcome to the OpenChroma Controls Wiki # 

OpenChroma Controls is a free, lightweight desktop app for Linux that lets you customize the RGB lighting and side buttons on your Razer devices—without needing Windows, bloated software, or online accounts.

Whether you want a solid glow, a rainbow wave, or colors that automatically change depending on the game or app you're using, OpenChroma handles it right from your Linux desktop.

## What It Can Do

Control All Your Razer Gear in One Place: Manage your Razer mouse, keyboard, and mousemat from a single, easy-to-read window.

Custom Lighting Effects: Pick from 16 million colors using an interactive color picker, or choose fun animated modes like Breathing, Spectrum Cycle, and Chase (with adjustable speed and clockwise/anticlockwise direction).

Automatic App & Game Profiles: Create custom color setups for specific games or programs. When you switch windows, your lights automatically change to match.

Pre-Login Lighting: Light up your keyboard and mouse in your favorite colors as soon as your computer boots up—before you even type your password.

Side-Button Mapping: Rebind the extra thumb buttons on MMO mice (like the Razer Naga Trinity) to handy keyboard shortcuts or macros.

<img width="600"  alt="Customize" src="https://github.com/user-attachments/assets/2661c3b7-92f0-4bff-9c5e-c4403914fff9" />
<img width="600"  alt="Performance" src="https://github.com/user-attachments/assets/2e77fc13-ffa0-42bf-8871-a6e6ef536cf0" />
<img width="600"  alt="Lighting" src="https://github.com/user-attachments/assets/bad5aa47-eec5-48ee-92b1-8a882a99f579" />
<img width="600"  alt="Keyboard" src="https://github.com/user-attachments/assets/1b7975e2-f9ce-46c7-b3d0-9cd969a0f3a9" />



## Supported Devices
OpenChroma works with most Razer mice, keyboards, and mousemats supported on Linux (including the Razer Naga Trinity, Ornata V2, and Firefly V2).

Don't see your device right away? Click the Rescan button inside the app after plugging in new gear.

## Quick Start Guide
Install the App: Download the latest .deb installer from the Releases page on the right side of this GitHub repository and double-click it to install (or run sudo apt install ./openchroma*.deb in your terminal).

Launch OpenChroma: Open your desktop application menu and search for OpenChroma Controls.

Pick Your Device: Select your Mouse, Keyboard, or MouseMat along the top bar.

Choose a Look: Pick an effect, click a color box to dial in your shade, and hit Save Profile to keep your settings.

## Frequently Asked Questions
Do I need to create an account or log in?
Never. OpenChroma runs 100% locally on your computer with zero subscriptions, cloud syncs, or accounts required.

Why aren't my lights changing?
Make sure your system has the standard Linux Razer drivers (openrazer-daemon) installed and running, and make sure your user account is added to the plugdev group. (A quick reboot after installing drivers usually fixes this!)

Where are my saved profiles stored?
All of your custom colors and button layouts are saved safely in a small configuration folder inside your home directory (~/.config/openchroma), so updating the app won't wipe out your setups.