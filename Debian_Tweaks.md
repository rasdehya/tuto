
# BIOS, GRUB and BOOT

## - Autologin with lightdm
    cat << EOF | sudo tee /etc/lightdm/lightdm.conf
    [SeatDefaults]
    autologin-user = remi
    autologin-user-timeout = 0
    EOF

## - Make text boot the default under systemd :
    systemctl set-default multi-user.target
    # systemctl set-default graphical.target        # boot to graphical

## - Custom grub
### No timeout, and hidden menu, with a custom theme and image
    GRUB_TIMEOUT=0
    GRUB_GFXMODE="1280x1024,1024x768x32"
    GRUB_GFXPAYLOAD="1280x1024,1024x768x32"
    GRUB_GFXPAYLOAD_LINUX="1280x1024,1024x768x32"
    GRUB_THEME="/boot/grub/themes/banksy/theme.txt"
    GRUB_BACKGROUND="/boot/grub/images/banksy.png"
### Keyboard
    GRUB_TERMINAL_INPUT=at_keyboard
    LANG="fr_FR"
### Booter en automatique comme le choix précédent.
    GRUB_DEFAULT=saved
    GRUB_SAVEDEFAULT=true
### une entrée de menu par noyau linux disponible
    GRUB_DISABLE_SUBMENU=y



# Xfce4

## - Xfce4 borderless windows by creating an empty theme
    sudo mkdir -p ~/.local/share/themes/empty/xfwm4/
    sudo touch ~/.local/share/themes/empty/xfwm4/themerc

# Shell
## - zsh like completion
    set show-all-if-ambiguous on
    TAB:menu-complete


# Misc
## - Nvidia GPU
### Remove the nouveau default driver and blacklist it, and remove all nvidia related packages
    apt purge *nvidia*
    apt install nvidia-open-kernel-support 
    apt install nvidia-driver firmware-misc-nonfree

## - Journalctl
    adduser $USER systemd-journal
    journalctl --follow --merge --line 80 --catalog --all

## - Testing Disk speed withrandom 4K reads
    fio --name TEST --eta-newline=5s --filename=temp.file --rw=randread --size=2g --io_size=10g --blocksize=4k --ioengine=libaio --fsync=1 --iodepth=1 --direct=1 --numjobs=32 --runtime=60 --group_reporting 

## Remove annoying bip
    xset b off


