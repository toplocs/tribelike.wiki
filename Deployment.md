1. in ./ run `npm run build-only`
2. in ./server create an archive of all the content but node_modules
3. run `scp ./server/Archive.zip root@188.245.32.136:uploads`
4. run `ssh root@188.245.32.136`
5. on the server, run `unzip ./uploads/Archive.zip -d ./demo`
6. `cd ./demo`
7. `npm install`