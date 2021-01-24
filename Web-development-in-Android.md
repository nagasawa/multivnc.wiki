Build a desktop environment that runs at high speed on Android.

1. install multivnc
1. install termux
1. install turbovnc
1. install chromium-browser
1. install joplin

# 1. install multivnc

# 2. install termux

# 3. install turbovnc
```
echo deb https://raw.githubusercontent.com/nagasawa/apt/master/ nagasawa main | sudo tee /etc/apt/sources.list.d/nagasawa.list
wget -qO - https://raw.githubusercontent.com/nagasawa/apt/master/gpg-public.key.backup | sudo apt-key add -
apt update
apt install turbovnc
```

# 4. install chromium-browser