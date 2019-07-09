### /!\ This guide assumes that you Have RTB installed and working

First, go to your RTB folder
![](https://i.imgur.com/qiR3zq1.png)

Then, select go in your spammer folder and find a file named smconfig.py
![](https://i.imgur.com/Ko5uCvA.png)

Open it with a text editor (for me it's notepad++)
![](https://i.imgur.com/I07PAAP.png)

/!\ The config file is case sensitive, so make sure to use `True` or `False` and not `true` or `false`

### If you want to use bot token(s)
I recommend setting `usemultiple` to `True` then putting your tokens in smtokens.txt (one per line)
`smtokens.txt` can be found in the spammer folder, however there is a known issue about `smtokens.txt` not existing in the spammer folder, in that case just create it. 

You also have to make sure `clienttype` is set to `bot`

### If you want to use a user token
You need to set `usemultiple` to `False`, to set `token` to "[your token]" (the quotes are important), and to set `clienttype`to `user`

### The other options

All the other options are useless as configuring them in now done inside server smasher itself:
![](https://i.imgur.com/g37mqOj.png)