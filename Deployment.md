1. in ./ run `npm run build-only`
2. in ./server create an archive of all the content but node_modules
3. run `scp ./server/Archive.zip root@188.245.32.136:uploads`
4. run `ssh root@188.245.32.136`
5. on the server, run `unzip ./uploads/Archive.zip -d ./demo`
6. `cd ./demo`
7. `npm install`
8. install postgres: `sudo apt install postgresql postgresql-contrib`
9. alter user: `sudo -i -u postgres`, `psql`, `ALTER USER postgres PASSWORD 'your_new_password';`
10. change postgres user and pw in .env
11. cd ./demo run `npx prisma migrate dev`
12. `npm run build`
13. `npm install pm2 -g`
14. `pm2 start 'npm run start' --name toplocs` --> check http://toplocs.com:3000
15. `sudo apt install nginx`
16. setup reverse proxy to port 3000 --> check http://toplocs.com