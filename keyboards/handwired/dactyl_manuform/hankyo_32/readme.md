# flash
make handwired/dactyl_manuform/hankyo_32:hankyo:flash



# upstream synchronisieren
git checkout main
git fetch upstream
git merge upstream/master
git push origin main

# danach feature branch aktualisieren
git checkout feature/my_keyboard_layout
git rebase main


