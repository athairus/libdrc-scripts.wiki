This guide is more of an info dump, but it should have most of the info you need to get started with libdrc.

WiFi dongle: http://amazon.com/Rosewill-Wireless-Adapter-600Mbps-RNX-N600UB/dp/B00MCZ295A

```
Boot Arch Linux live CD from VMware Workstation 12
	Create VM
		Version: Other Linux 3.x kernel 64-bit
		HDD: 64GB
		RAM: 4GB
		CPU cores: 4
		Display: Accelerate 3D
			Unchecked automatically until tools are installled
	Go back into Virtual Machine Settings after creation
		VMware Tools
			Synchronize guest time with host ON
			VMware Tools updates
				Update automatically
	Boot x86_64
	Arch Wiki: Beginners' Guide
		Update the system clock
		Prepare the storage devices
			Identify the devices
				lsblk: sda
			MBT mode
				VMware has trouble booting in EFI mode
					Only tested with Clover
			Partition (cfdisk is my favorite)
				4GB swap, 60GB root
					Mark swap type as swap, root type as bootable
				Write
				Quit
			Format the file systems and enable swap
				mkfs.btrfs -L Arch /dev/sda2
				mount /dev/sda2 /mnt
				mkswap /dev/sda1
				swapon /dev/sda1
		Installation
			Select the mirrors
			Install the base packages
		Configuration
			fstab
			Change root
			Locale
				en_us.UTF-8 UTF-8
				en_us ISO-8859-1
			Time
			Install a boot loader
				BIOS/MBR
			Configure the network
				Hostname: drc-arch
				Wired
					"ip link" gets interface name
			Root password
			Unmount the partitions and reboot
	General recommendations
		System administration
			Users and groups
				useradd -m -G wheel -s /bin/bash drc
				passwd drc
				Edit /etc/sudoers and uncomment the wheel-related line
		Package Management
			AUR
				Install git
				cower (pacaur dependency): https://aur.archlinux.org/cower.git
					gpg --recv-keys --keyserver hkp://pgp.mit.edu 1EB2638FF56C0C53
					makepkg -sri
				pacaur: https://aur.archlinux.org/pacaur.git
					makepkg -sri
		Booting
			Num Lock activation
		Graphical user interface
			Display server
				Packages
					xorg-server
			Desktop environments
				GNOME
					Packages
						gnome file-roller gedit gedit-code-assistance gitg gnome-logs gnome-nettool gnome-tweak-tool nautilus-sendto seahorse
			Display manager
				gdm
					Package: gdm
					systemctl enable gdm.service
	VMware tools
		Packages
			xf86-video-vmware open-vm-tools gtkmm
		Commands
			systemctl enable vmware-vmblock-fuse.service
		Reboot immediately after (trust me)
	Tab completion
		Edit /etc/inputrc
			set completion-ignore-case on
			set show-all-if-ambiguous on
	Libdrc
		The pile of packages you need (and some you don't)
			abs chromaprint crda ffmpeg glew gnome-nettool gtkmm iw linux linux-headers network-manager-applet networkmanager openssh python-pip python2-pip python2-pygame screen wireless-regdb xf86-video-vmware open-vm-tools yasm 
		Get these from AUR
			python-pygame python2-pygame
		Get these from pip (and pip2)
			construct cffi pyaudio
		Get libdrc packages
			Clone into ~/Documents
				https://github.com/athairus/drc-sim
				https://bitbucket.org/memahaxx/drc-hostap
				https://github.com/justjake/drc-sim-keyboard
				https://bitbucket.org/memahaxx/drc-mac80211
				https://bitbucket.org/athairus/drc-x264
				https://bitbucket.org/athairus/libdrc
				https://github.com/ITikhonov/netboot
		Get source for your kernel
			Package
				abs linux-headers
			Commands
				sudo abs
				sudo abs linux
				cp -r /var/abs/core/linux /path/you/want
				cd /path/you/want
				makepkg -od --skippgpcheck
		Patch src/linux-*.*/net/mac80211/iface.c
			Strat
				Get Linux 3.12.xx source
				git init and commit vanilla files
				Overwrite iface.c with patched one from drc-mac80211
				Get patch file
					git diff > patch.patch 
				Read patch file to see what needs to be changed
			4 parts to the patch
				Before `iee80211_if_add`
				Inside `iee80211_if_add`
				Inside `iee80211_if_remove`
				Inside `iee80211_remove_interfaces`
		Build patched ko
			make -C /lib/modules/`uname -r`/build M=$PWD modules -j8
		If you have networkmanager installed
			Get adapter MAC with "ip link"
			Add to /etc/NetworkManager/NetworkManager.conf
				[keyfile]
				unmanaged-devices=mac:WIIUMAC;mac:DRCMAC;mac:WIFIMAC
					Come back later to fill in DRCMAC if you don't have it now
		Load patched ko
			Auto
				reload.sh (edit first)
			Manual
				Load patched ko
					sudo insmod ./mac80211.ko
				Confirm patched ko is running
					test -f /sys/class/net/$WLANIFACE/tsf && echo ok
		Set up and compile wpa_supplicant (drc-hostap)
			Copy conf/hostapd.config to wpa_supplicant/.config and edit
				Add to the top:
					CONFIG_LIBNL32=y
					CONFIG_CTRL_IFACE=y
		Bring up WiFi
			export WLAN=yourinterfacename
			export WLANIFACE=$WLAN
			sudo ip link set $WLAN up
		Official libdrc directions
			Do step 2 in "Pairing the Wii U GamePad with a computer"
			Do step 3, replace wlanX with $WLAN
				sudo ./wpa_supplicant -Dnl80211 -i $WLAN -c get_psk.conf
			Do step 4-12
				Remember that BSSID = Wii U MAC
		Keep in a safe place:
			Wii U MAC (BSSID)
			Wii U PSK (WiFi password)
			Wii U SSID (this format: WiiUaabbccddeeff not the longer one)
			DRC MAC (Gamepad)
				You'll find this out once you do PC to DRC, check hostap output
			WiFi card MAC
				ip link
			WiFi card interface name
		Apply info to script pack
			
		Choose your destiny:

		Wii U to PC
			Setup
				Enable auto DHCP for your WiFi
					Arch
						sudo systemctl enable dhcpcd@$WLAN
						sudo systemctl start dhcpcd@$WLAN
				Start Wii U, gamepad
				Pull battery from gamepad
				Confirm connection goes through
				FIXME: Is this just because of earlier syncing shenanigans 
				Edit bssid, ssid and psk in ~/Documents/drc-sim-keyboard/wpa_supplicant/connect-to-wii-u.conf
			Connecting
				Run wiiu-connect.sh
			On connection lost
				TODO
		PC to DRC
			Setup
				Change interface, ssid and wpa_psk in ~/Documents/drc-hostap/hostapd/wiiu_ap_normal.conf accordingly
				Copy .config from wpa_supplicant and build hostapd
				Compile netboot
				Compile libdrc (see libdrc.org)
				drc-listen.sh
				hostapd.sh
					Look for connection from gamepad, find its MAC (starts with 18:)
					Make a note of it and modify scripts accordingly
			Note
				"libdrc server" can be anything that uses libdrc like the demos in the demos folder
			Start listening for gamepad
				Run drc-listen.sh
				Monitor WiFi AP and DHCP server
					hostapd.sh
					netboot.sh
			On connection lost
				Stop libdrc server
					FIXME: See other FIXME
				Turn off gamepad
					Hold power for >5s
				Shut down hostap, netboot
					FIXME: Why is this necessary? 
						Demo takes forever to exit, subsequent runs print "Unable to start streamer"
					hostapd.sh
						CTRL+C
					netboot.sh
						CTRL+C
				Start hostap, netboot
					drc-listen.sh
				Turn on gamepad
				Start libdrc server
					Let the gamepad connect fully before doing this
			Bugs
				Video freezes on gamepad, input working
					Options
						Wait long enough and it may work again
						Reset gamepad
				Video freezes on gamepad, input dies
					Reset (see "On connection lost")
						FIXME: Bug with the demos?
```