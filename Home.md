# My setup

I have a Intel Celeron N2930 at 1.83GHz Zotac Zbox running Ubuntu 14.04.

1. For downloading: [Deluged](http://deluge-torrent.org/) with a watchdir
2. For find episodes: [GetMe](https://github.com/haarts/getme) in a Cronjob
    * `@daily /home/harm/getme -log-level 5 -u > /home/harm/logs/getme.stdout.log ^ /home/harm/logs/getme.stderr.log`
3. For renaming/organizing downloads: [Filebot](http://www.filebot.net/) in a Cronjob
    * `@daily filebot --log-file /home/harm/logs/filebot.log -rename ~/Downloads/transmission/Series/complete/ -r --output ~/Videos/ --action symlink --format '{n}/{s}/{n}-{s00e00}-{t}{"."+lang}' -non-strict -get-missing-subtitles`
4. For viewing: ... nothing really. I `scp` files around. I'm working on [ShowMe](https://github.com/haarts/getme) or I'll be using [MediaCenterJS](https://github.com/jansmolders86/mediacenterjs/).