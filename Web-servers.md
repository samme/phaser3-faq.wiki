For most Phaser work you need to run a web server on your machine ("locally").

Mac OS or Unix
--------------

    python  -m http.server 8000 # Unix
    python3 -m http.server 8000 # MacOS

    ruby -run -ehttpd . -p8000

Node
----

[http-server](https://www.npmjs.com/package/http-server) is a good choice.

Install once:

    npm i -g http-server

Run in your project directory:

    http-server . -c-1 --open

`-c-1` means _don't cache_ and `--open` means _open a browser_.

If there's a `public` folder inside the current directory then `http-server` will serve from there instead.

Windows
-------

- [Laragon](https://laragon.org)

Other
-----

- [Big list of http static server one-liners](https://gist.github.com/willurd/5720255)
- [Live Server extension for VS Code](https://marketplace.visualstudio.com/items?itemName=ritwickdey.LiveServer)
- [Live Server extension for Chrome](https://chrome.google.com/webstore/detail/live-server-web-extension/fiegdmejfepffgpnejdinekhfieaogmj?hl=en-US)