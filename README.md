# 3D Printer monitor
A small, low-cost monitor for keeping an eye on your 3D prints remotely.
## Project Status (in progress)
**Planned features:** 
- View all the details of the current print on the dashboard
- Use AI to detect when a print has failed automatically 
- Send status updates of the print
- A way to kill printing once it has failed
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
  <img width="4284" height="5712" alt="IMG_6485" src="https://github.com/user-attachments/assets/4acbc83f-cf90-4f6f-9cf1-529f63baf513" />
  <img width="4284" height="5712" alt="IMG_6489" src="https://github.com/user-attachments/assets/098e410a-9f26-408e-87b2-203ae9b81a87" />
  <img width="4284" height="5712" alt="IMG_6486(1)" src="https://github.com/user-attachments/assets/827f360b-026e-4e65-ba68-c30be69bbbee" />



## How It Works
<img width="947" height="127" alt="image" src="https://github.com/user-attachments/assets/ffe76b2f-ba73-4895-a9bd-33b90232796e" />

## Photos

### Dashboard
<img width="1276" height="1348" alt="dashboard screenshot " src="https://github.com/user-attachments/assets/f7b64a11-8300-45f8-803b-86530efeecbe" />

### Video stream
https://github.com/user-attachments/assets/d78961fe-d903-44bd-853f-339c0c83f3a3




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
-sudo apt install nodejs npm git
-git clone https://github.com/gmogmogmogmo/print_monitor.git
-cd print_monitor
-npm install
-node server.js

### 5. Open the dashboard 
On any device signed into Tailscale, go to:
`http://<pi-tailscale-ip>:<port>`
## Reflection
**Why build this?**
I wanted a way to view my prints away from my computer. As you may know some prints can take more than full day, I didn't want to waste filament on a print that is unusable.

**What I used and why**
The Raspberry Pi Zero W is a small, cheap, low power computer that has built-in Wi-Fi, which was essential to make this project work. It was also something that I had lying around. I chose uStreamer because it's lightweight enough to stream video on the Pi Zero's limited hardware. In order to gain remote access from anywhere I used tailscale because it, too, was lightweight which I knew was important in order to keep the stream from slowing down. On top of that, the setup was very easy. 

**Challenges**
The biggest challenge I have faced so far has been the constraint of the actual Pi hardware which led me to research programs that I feel wouldn't bog down the performance of the Pi. in the first version of the project, I also run into thermal throttling, which hurt the stream quality. To fix this, I made the camera turn on only when someone is viewing the dashboard and turn off when no one is, which reduces the heat load on the Pi.

**What I learned**
SSH, running a Node.js server, how video streaming works, and networking with Tailscale.

