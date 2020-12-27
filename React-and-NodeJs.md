# Help Document
1. **npm ERR! cb.apply is not a function**
   - ***Problem*** : I am getting this error "npm ERR! cb.apply is not a function" in windows while running npm command "npm install -g create-react-app" to install "create-react-app". Although my npm version is 6.14.9 and my node version is v14.15.3. How to resolve this issue?
   - ***Solution*** : 
     - Go to C:\Users(your username)\AppData\Roaming
     - Delete the npm folder (possibly back it up) and if there is one npm cache folder.
     - Run npm clean cache —force ( — force is now required to clean cache)
     - After that, npm install should work fine.