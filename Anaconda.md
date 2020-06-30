### Installing Anaconda for multiple users


```
adduser anaconda 
mkdir /opt/anaconda
chmod +x Anaconda3-5.0.1-Linux-x86_64.sh
./Anaconda3-5.0.1-Linux-x86_64.sh
chown -R anaconda:anaconda /opt/anaconda 


#Change the ownership of the /opt/anaconda folder, and all subfolders, from root to ‘anaconda’,

chown -R anaconda:anaconda /opt/anaconda 

#Remove write permission for ‘group’ and ‘others’ — we don’t want them messing up our anaconda directory!

chmod -R go-w /opt/anaconda 

#Explicitly give ‘group’ and ‘others’ read and execute permissions

chmod -R go+rX /opt/anaconda

```