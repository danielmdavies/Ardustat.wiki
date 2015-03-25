#Installation and Basic Setup

This has only been tested on OSx and Linux Operating Systems:

###Dependencies:
- Arduino (http://arduino.cc/en/Main/Software)
- FTDI Drivers / Arduino Uno Drivers, depending on which version of arduino you are using (see Getting Started guide for arduino at http://arduino.cc/en/Guide/HomePage).
- We're now a node shop.  
   - Get node [here](http://nodejs.org/)

###If you want remote access and your network doesn't allow that sort of fun:
- We use [hamachi](https://secure.logmein.com/products/hamachi/download.aspx)
- Linux link: [hamachi for linux](https://secure.logmein.com/welcome/labs/)
- Download and install hamachi on all machines that you need to be connected
- Login to hamachi with:`sudo hamachi login`
- Create hamachi network to join: `sudo hamachi create network_name password`
- Join network with: `sudo hamachi join network_name password`
- Get the hamachi addresses of all computers in your networks with `sudo hamachi list`W

###If we gave you a RPi and you don't know how to play with it:
- The RPi will have hamachi on it, and will connected to a network that we have told you about.
- Download hamachi for your computer so that you can join the same network. (see above)
- Open a terminal on your computer
- SSH ([secure shell](http://en.wikipedia.org/wiki/Secure_Shell)) into the RPi by typing `ssh pi@hamachi_address`
- Play in the terminal like it is your own computer 

Once your computers are connected. Start the software - you should be able to view and control the Ardustat from anywhere at http://hamachi_address:3001/

###Installation and Setup of Software:
1. Clone this repository
2. Cd into the repository
3. Type `chmod u+x install.sh` to give your self permission to run the install
4. Run the install.sh script `./install.sh`
5. Connect at least one ardustat (maximum of 3 right now)
6. Make sure the correct firmware is uploaded to the arduino. (firmware_030915)
7. On first use run `./starter.sh` (This also starts the pithy server running on 4001 and 4004)
8. Navigate to `http://localhost:3001` to use the Ardustat
9. On first use, make sure to calibrate the Ardustat
10. For subsequent uses - if "forever" is still running pithy server, start the program with `npm start`

