## Installation

First add official Peerbox repository.

Open Terminal, copy paste following commands:

My GPG key for verification:

> wget -O - http://peerbox.me/repo/peerbox.gpg.key | sudo apt-key add -


Add Peerbox repository:

> sudo sh -c "echo 'deb http://peerbox.me/repo jessie main' >> /etc/apt/sources.list.d/peerbox.list"


Now install Peerbox.

> sudo apt-get update && sudo apt-get install peerbox