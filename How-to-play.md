# Photon Folly

## The Idea
Photon Folly is a quantum-themed collaborative party game developed for the EQUS Quantum Games competition 2018. Players must measure photons in order to manipulate their ['spin'](https://www.youtube.com/watch?v=ZuvK-od647c) and complete the key.

## The Background
Photons are a type of elementary particle with a property called 'spin'. A photon can have spin in any axis - x, y or z. The spin of a photon can be measured, but to do so, a measurement direction must be chosen. For example, a photon could be measured in the y-axis - the 'up/down' direction. When this measurement is made, the photon will either align with the measurement direction (producing 'up' spin) or not align (producing 'down' spin). This same principle can be carried over for any measurement direction: a photon measured in the 'left/right' direction will end up with left or right spin; in the 'upright/downleft' direction, upright or downleft spin etc. 

Knowing the spin of a photon, the probability with which it will align with a particular measurement direction can be determined. For example, if a photon is measured in the up/down direction and determined to have 'up' spin, then a subsequent measurement in the upright/downleft direction will produce a photon with 'upright' spin 3/4 of the time and 'downleft' spin 1/4 of the time (when the diagonal measurement makes an angle of 60 degrees with the vertical measurement). The following formula:
<p align='center'>`cos<sup>2</sup>(&Theta;/2)`</p>
where &Theta; represents the angle in radians between a photon's spin and the measurement direction, can be used to determine the exact probability with which a photon will align with a particular spin.

## The Game
### Setup
Photon Folly can be played in pretty much any room, by any number of players. You will need a laptop or computer to act as the 'hub' for the game, and each participant must have a mobile device (mobile phone or tablet). All devices must have access to the internet. 

**The Hub** <br>
The hub is where the key is displayed and also where players can acquire new photons or submit them to the key.

**The Players** <br>
Each player must use a mobile device to interact with the hub and measure their photons. 

**The Measurement Stations** <br>
The measurement stations are QR codes that can be found [here](https://github.com/ScriptSmith/NotEscapeRoom/blob/master/qr.pdf). Each measurement station has a direction (up/down, left/right, upright/downleft, upleft/downright). 

### Gameplay
1. Place a laptop or computer in the middle of the space in which you intend to play Photon Folly. This will be the hub. Navigate to the following URL: https://photonfolly.herokuapp.com/
2. Print the measurement station QR codes and post them around the space. 
3. All players should also navigate to the above URL on their mobile devices (using Chrome or Firefox). You must allow access to your device camera when the page requests it. 
4. In order to join the game, players should scan the QR code displayed at the hub using their mobile devices. When you scan the QR code on the hub you will also be given a photon, displayed as a black dot on your mobile device. 
5. You can now measure your photon at the measurement stations. When you scan the QR code at the measurement station, your photon will take on a spin, as described in the background section of this guide. Instead of a dot, you photon will now be represented as an arrow pointing in the direction of your photon's spin. 
6. After measuring your photon, you can choose to either measure it again to change its spin, or submit it, if the key contains a photon with the same spin as yours. To submit, scan the QR code on the hub again. When you do so, you will also be given another photon with unknown spin. 
7. Continue measuring and submitting photons until the key is complete!
