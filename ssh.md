# ssh

secure shells and tunnels and more oh my

## shelling

ssh 

## copying

### Copy a local file to a remote host

```bash
scp local-file host:path
```

e.g.

```bash
scp img.png tilde:~
```

### copy a remote file/directory to a local host

```bash
scp host:path/to/file local-dir
```

```bash
scp -r host:path/to/dir local-dir
```

## tunneling

### forward your irc connection:

```bash
ssh -fNL 6667:localhost:6667 user@town
```

### forward your intranet:

```bash
ssh -L 12345:localhost:12345 user@tilde.town
```

## Resources

- http://tilde.town/wiki/socializing/intranet.html
- https://unix.stackexchange.com/questions/46235/how-does-reverse-ssh-tunneling-work/118650#118650
- https://robotmoon.com/ssh-tunnels/
- http://dirk-loss.de/ssh-port-forwarding.htm
