# 3D Printer monitor using a Raspberry Pi Zero W 
A small, low-cost monitor for keeping an eye on your 3D prints remotely.
## Project Status
in progress
**Planned features:** 
- View all the details of the current print on the dashboard
- Use AI to detect when a print has failed
- Send notifications for the status of the print
## Features 
- Live camera view of the printer through a custom web dashboard
- Camera turns on automatically when someone views the stream and turns off when there is no viewers.
- Secure remote access from anywhere using Tailscale
## Parts List 
- Raspberry Pi Zero W
- webcam (I used a NIVEOLI Webcam 1080P; most USB webcams should work)
- 5v power supply
- MicroSD card (8GB or larger)
## Software 
- **Raspberry Pi OS Lite** - operating system for the Pi
- **uStreamer** - streams the webcam video over the network
- **Tailscale** - creates a secure private network so I can view the stream remotely.
- **Custom server** - serves the web interface using **Node.js**
- **Custom front end** - the dashboard I built for viewing the printer stream using **HTML/CSS/JS**
## Hardware Setup
- **Camera:** The USB   webcam connects to the Pi's micro USB data port through an OTG adapter
- **Mounting:** The Pi and Webcam are both mounted to the frame of the 3d printer angled above the print bed
- **Power:** The Pi is powered directly by a 5v micro-USB supply that is plugged into a wall outlet into the onboard PWR port.
## How It Works
<img width="947" height="127" alt="image" src="https://github.com/user-attachments/assets/ffe76b2f-ba73-4895-a9bd-33b90232796e" />

## Photos

## Installation and Setup Instructions

### 1. Install uStreamer 
sudo apt install ustreamer 

### 2. Test the camera:
ustreamer --device=/dev/video0 --host=0.0.0.0 --port=8080
Then open `http://<pi-hostname>.local:8080` in a browser to check the stream.

### 3. Install Tailscale 
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up

Follow the link it prints to log in. Install Tailscale on the device you plan to use to remotely view the stream (phone/laptop), using the same account.

### 4. Install and run the dashboard 
sudo apt install nodejs npm git
git clone https://github.com/gmogmogmogmo/print_monitor.git
cd print_monitor
npm install
node server.js

### 5. Open the dashboard 
On any device signed into Tailscale, go to:
`http://<pi-tailscale-ip>:<port>`
## Reflection
**Why build this?**

