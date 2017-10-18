````
git clone https://github.com/thornmir/dotfiles.git
mv dotfiles .dotfiles
cd .dotfiles/archsetup
# Uncomment next line if you dont have pacaur installed
#./install_pacaur.sh
# This may take a while (check package_deps.txt and pacaur_deps.txt for unwanted programs)
./install_package.sh
cd ~/.dotfiles 
./setup.sh
````