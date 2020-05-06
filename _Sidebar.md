mkdir "src" && cd "$_" 
sudo lsof -t -i tcp:4200 | xargs kill -9

