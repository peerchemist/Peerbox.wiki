## How to easily backup wallet.dat

**Requires Peerbox-v0.24.2**

You want to update Peerbox but you don't know how to save your wallet.dat?

Insert USB flash drive into Peerbox, Peerbox will autodetect flash drive and mount it in /media.
You can check it out: 

> sudo ls /usb/

Your flash drive should be /usb/FLASH, FLASH being whatever is name of your drive.

Now copy your wallet.dat to USB flash drive:

> sudo cp /var/lib/ppcoind/wallet.dat /usb/FLASH

Just to make sure data is safe, unmount your drive:

> sudo umount /usb/FLASH


Now you are ready to install fresh Peerbox image.

When you want to use this backup again with new Peerbox first stop ppcoind:

> sudo systemctl stop ppcoind

then insert flash drive with wallet.dat and use this commands:

> sudo cp /usb/FLASH/wallet.dat /var/lib/ppcoind/

then fix the permissions:

> sudo chown ppcoind:ppcoind /var/lib/ppcoind/wallet.dat

and start ppcoind:

> sudo systemctl start ppcoind


P.S.

Whenever in shell you can use "Tab" button to autocomplete paths, this will make it easy to navigate /media for example.
