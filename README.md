# 🐧 If you want to use Arch Linux, I recommend the following systems:
- 🌐 [Arch Linux](https://archlinux.org/download/) (base)
- ⚡ [CachyOs](https://cachyos.org/download/)
- 🚀 [EndeavourOs](https://endeavouros.com/)

# ⚙️ ArchLinux setup
All documentation 📚 was [here](https://archlinux.org/)!

## 🧰 Basic app's
```bash
sudo pacman -S firefox nano discord git vim nvim nmap tor rpi-imager qflipper fish ghostty kvantum john htop wpscan btop macchina fastfetch uwufetch lsd virtualbox reflector networkmanager cava cmatrix cowsay dua-cli felix-rs kitty wine aalib satty wifite 
```
- 💡 I think these app's are good for beginner's.

## 📦 YAY installation
```bash
git clone https://aur.archlinux.org/yay.git
```
```bash
cd yay
```
```bash
makepkg -si
```
- 📥 YAY is an [AUR](https://aur.archlinux.org/) downloader.

## 🎉 Fun app's 
![Screenshot](https://github.com/user-attachments/assets/d9176caf-9c56-44bc-8609-7698162833af)

## 🌐 Enble Network Manager
```bash
sudo systemctl enable NetworkManager.service 
sudo systemctl start NetworkManager.service 
```
<img width="2008" height="391" alt="Screenshot" src="https://github.com/user-attachments/assets/bf557da0-b245-426b-b4a6-405eb83f647f" />
sudo systemctl enable NetworkManager.service 
sudo systemctl start NetworkManager.service 
## 📶 Set WI-FI with iwctl
- Where it says "DEVICE", write the name of your device. Where it says "SSID", write your WI-FI SSID.
  
```bash
iwctl
```
```bash
device list
```
```bash
station DEVICE scan
```
```bash
station DEVICE get-networks
```
```bash
station DEVICE connect SSID
```
```bash
quit
```
## ❌ Disable
```bash
sudo systemctl disable NetworkManager.service 
sudo systemctl stop NetworkManager.service 
```
## 🐚 Bash setup
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/ohmybash/oh-my-bash/master/tools/install.sh)"
```
## 🖥️ Setup for konsole
```bash
sudo nano ~/. bashrc
```
- ✍️ Write Fastfetch or Pokego after
- ▶️ Use:
```bash
pokego --random 1 --no-title
```
## ⚙️ Setup for pacman
```bash
sudo nano /etc/pacman.conf
```
- 🎨 #Color (take down #)
- 🍬 line and ILoveCandy
## 🎮 Minegrub setup
minegrub-themes are 🎨 [there](https://github.com/Lxtharia/minegrub-theme)!

```bash
git clone https://github.com/Lxtharia/minegrub-theme
```
```bash
cd ./minegrub-theme
```
```bash
sudo cp -ruv ./minegrub /boot/grub/themes/
```
```bash
sudo nano /etc/default/grub
```

- ✏️ Edit the GRUB_THEME= line then save:
GRUB_THEME=/boot/grub/themes/minegrub/theme.txt

```bash
sudo grub-mkconfig -o /boot/grub/grub.cfg
```
## 🐱 Fastcat install
- You can find the Themes 🎨 [here](https://m3tozz.github.io/FastCat-Themes/)
```bash 
git clone --depth 1 https://github.com/m3tozz/FastCat.git && cd FastCat && bash ./fastcat.sh --shell
```
## 📦 Snap install 
- 🧩 [Snap](https://snapcraft.io/) is an installer that allows you to install unavailable packages.
```bash 
git clone https://aur.archlinux.org/snapd.git
```
```bash 
cd snapd
```
```bash 
makepkg -si
```
```bash 
sudo systemctl enable --now snapd.socket
```
```bash
sudo systemctl enable --now snapd.apparmor.service
```
```bash
$ hello-world.evil 
Hello Evil World!
This example demonstrates the app confinement
You should see a permission denied error next
/snap/hello-world/29/bin/evil: 9: /snap/hello-world/29/bin/evil: cannot create /var/tmp/myevil.txt: Permission denied
```
```bash
sudo ln -s /var/lib/snapd/snap /snap
```
```bash
$ sudo snap install hello-world
hello-world 6.3 from Canonical✓ installed
$ hello-world
Hello World!
```
## 🧑‍💻 If you can't download VS Code, use this:
```bash
sudo snap install code --classic
```
## 📦 How to install pamac with YAY:
```bash
sudo yay -S pamac-aur
```
## 🔒 How to install Mullvad VPN:
```bash
yay -S mullvad-vpn-bin
```
- 🛡️ Mullvad VPN is one of, if not the, most private VPNs on the market.

# ⏳ More setup information coming soon..
