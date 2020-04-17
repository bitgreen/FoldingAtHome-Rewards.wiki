# Folding@Home - BitGreen Rewards 


![alt text](https://i.imgur.com/9LnJBMw.png "Logo Title Text 1")  
Weew, first wiki post. Here's the foundations so far.  



### **build.sh**
Set _.py_ files in _src/_ with the appropriate permissions 
```sh
chmod +x 
```
Create cronjob(s)
>0 */3 * * * running **_update_team_stats.py_** (At minute 0 past every 3rd hour.)  
>1 */3 * * * running **_update_worker_stats.py_** (At minute 1 past every 3rd hour.)
