Since the dependencies are out of date ... 6 security vulnerabilities ...

Had to run as global install as couldn't purge our files on server:

(Found fix on stackoverflow & didn't copy link)


`npm install -g n`

`n lts`

`n latest`


	added 1 package, and audited 2 packages in 476ms

	found 0 vulnerabilities
	root@Lumsie:/srv/tla-waitlist/frontend# n lts
	n latest
	  installing : node-v18.14.0
		   mkdir : /usr/local/n/versions/node/18.14.0
		   fetch : https://nodejs.org/dist/v18.14.0/node-v18.14.0-linux-x64.tar.xz
		 copying : node/18.14.0
	   installed : v18.14.0 (with npm 9.3.1)

	Note: the node command changed location and the old location may be remembered in your current shell.
			 old : /usr/bin/node
			 new : /usr/local/bin/node
	If "node --version" shows the old version then start a new shell, or reset the location hash with:
	hash -r  (for bash, zsh, ash, dash, and ksh)
	rehash   (for csh and tcsh)
	  installing : node-v19.6.0
		   mkdir : /usr/local/n/versions/node/19.6.0
		   fetch : https://nodejs.org/dist/v19.6.0/node-v19.6.0-linux-x64.tar.xz
		 copying : node/19.6.0
	   installed : v19.6.0 (with npm 9.4.0
```
npm install -g npm
n lts
n latest
node --version
bash -r 	   
n prune
```

Test run after...
```
npm run build
npm install -g npm
npm -g update
npm run build
```