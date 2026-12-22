# Install GNOME on KDE

GNOME can be installed on top of KDE if desired.  This allows you to choose which desktop environment to use on the login screen.

> [!NOTE]
> This will result in duplicate applications being installed such as Dolphin (KDE) and Files (GNOME).  It should generally not be an issue though some user settings may conflict.

```
sudo dnf install git -y

git clone https://github.com/mdinicola/pc-setup.git

cd pc-setup/linux/fedora_kde_plasma

./install_gnome.sh
```