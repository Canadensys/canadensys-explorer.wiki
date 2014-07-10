The tile server used by the Explorer to render all the points is Windshaft.

## Mapnik

On Ubuntu platform:
sudo add-apt-repository ppa:mapnik/v2.2.0
sudo apt-get update
sudo apt-get install libmapnik-dev

## Node.js
Tested with node.js version 0.10.21.

Windshaft relies on Node.js and since they are both under rapid development it is a good idea to use a version manager. We strongly advice you use NVM (Node Version Manager). On Ubuntu, you might need to move the NVM line from .profile file to your .bashrc file see Pull Request #320.

nvm install 0.10.21

## NPM
NPM (Node Package Manager) is used to download and install node.js applications and dependencies.
sudo apt-get install npm

