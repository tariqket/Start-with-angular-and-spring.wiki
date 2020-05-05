## generate
ng new NewProject --create-application false
ng new mini --minimal

## change files
### in src
* index.html
* styles.css

### in src/app



## start
ng serve
localhost:4200

# kill process if "port alredy use" error
## by pid
ps aux|grep "ng-serve"
kill -9 <pid>

## by port
sudo lsof -t -i tcp:4200 | xargs kill -9





