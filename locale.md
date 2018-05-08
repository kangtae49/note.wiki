```bash
apt-get install language-pack-ko
locale-gen ko_KR.UTF-8
update-locale LANG=ko_KR.UTF-8 LC_MESSAGES=POSIX

cat /etc/default/locale

vi ~/.bashrc
export LANG=ko_KR.UTF-8
```
