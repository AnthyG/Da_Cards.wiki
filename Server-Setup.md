## This Page will explain, how to Set-Up an Server for Da_Cards

First of all, you have to Clone or download the Repository.

For this, you may rather want to check out the Releases [here](https://github.com/AnthyG/Da_Cards/releases) as the [Master-Repository](https://github.com/AnthyG/Da_Cards) might contain bugs.

After you cloned or downloaded (and unzipped) everything, you have to create a Sub-Directory called `PRIVATE`, containing a file `loginlist.js` with following content:
```
[
    {
        "user_name": "USERNAME",
        "user_email": "EMAIL",
        "user_password_hash": "PASSWORD"
    },
    ...
];
```

Next you should change the Port (3000) in `index.js` (Line 7).
If you already have a Domain with D-Dns, you could just set it to 80, which would make the Server a normal Website e.g. dacards.com, instead of dacards.com:3000

I won't provide Instructions on how to Port-Forward nor how to Set-Up a D-Dns-Address, just google it!

For the following steps you actually need to have _npm_ and _NodeJS_ installed!
Once finished with changing the Port (or not), you have to run `npm install` first to install all node-modules, and then `node index.js`, both in the Directory where `package.json` and `index.js` are located.

This will start the Server (might take a some time to actually start), on the Port, you defined.
Just enter your IP-Address, or Domain or whatever (conceivably with `:PORT`), and login with some Credentials you set in `PRIVATE/loginlist.js` and voilà 🎉 