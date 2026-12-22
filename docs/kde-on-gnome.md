# Install KDE Plasma on GNOME

KDE Plasma can be installed on top of GNOME if desired.  This allows you to choose which desktop environment to use on the login screen.

> [!NOTE]
> This will result in duplicate applications being installed such as Dolphin (KDE) and Files (GNOME).  It should generally not be an issue though some user settings may conflict.

```
sudo dnf install git -y

git clone https://github.com/mdinicola/pc-setup.git

cd pc-setup/linux/fedora_gnome

./install_kde_plasma.sh
```