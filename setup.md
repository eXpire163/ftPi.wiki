# Shopping

1. Raspberry Pi
2. Adafruit DC and Stepper Motor HAT for Raspberry Pi

Optional:
- Webcam
- USB Powerbank
- USB Cables
- Lipo for Motor Power (7.4 recommended)


# Setup

(i'm willing to publish a ready to run iso - but thats still in progress)

## 1. Install Wheezy on your Raspberry (just google how-to)
### 1.1 Update

`sudo apt-get update`

`sudo apt-get upgrade`

## 2. Download ftpi Code

`sudo apt-get install git
cd ~
mkdir ftpi
cd ftpi
git clone https://github.com/AlracWebmaven/playground.git
`

## 3. Install NodeJS

`curl -sLS https://apt.adafruit.com/add | sudo bash`

`sudo apt-get install node`

`node -v`

this should output: v0.12.0

## 4. Setup autostart for nodejs via forever

`sudo -i npm install forever -g`

`sudo nano /etc/rc.local`

Add at the end:

`/usr/local/bin/forever start /home/pi/ftpi/noderoot/server.js` 


