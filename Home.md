# My setup
I have a Intel Celeron N2930 at 1.83GHz Zotac Zbox running Ubuntu 16.04. I'm using the Fish shell.

1. For downloading: [Transmission](https://www.transmissionbt.com) with a watchdir. I'm using multiple instances of the Transmission daemon:
    1. `adduser --home /var/lib/transmission-daemon-getme --disabled-login getme`
    1. copy `/var/lib/transmission-daemon/.config` to `/var/lib/transmission-daemon-getme/`
    1. remove everything in the `.config` directory but `settings.json`
    1. `cp /lib/systemd/system/transmission-daemon.service /lib/systemd/system/transmission-daemon-getme.service`
    1. change the user in the service file to `getme`
    1. create a watchdir in the home dir of the user `getme`
    1. change the service file to start with `-c /var/lib/transmission-daemon-getme/watch`
    1. `systemctl daemon-reload`
    1. `systemctl start transmission-daemon-getme.service`
1. For find episodes: [GetMe](https://github.com/haarts/getme) in a Cronjob
    * `@daily /home/account/getme -log-level 5 -u > /home/account/logs/getme.stdout.log ^ /home/account/logs/getme.stderr.log`
1. For renaming/organizing downloads: [Filebot](http://www.filebot.net/) in a Cronjob
    * `@daily filebot --log-file /home/account/logs/filebot.log -rename ~/Downloads/transmission/Series/complete/ -r --output ~/Videos/ --action symlink --format '{n}/{s}/{n}-{s00e00}-{t}{"."+lang}' -non-strict -get-missing-subtitles`
1. For viewing: ... nothing really. I `scp` files around. I'm working on [ShowMe](https://github.com/haarts/getme)
