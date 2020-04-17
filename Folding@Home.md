# Folding@Home - BitGreen Rewards 


![alt text](https://i.imgur.com/9LnJBMw.png "Logo Title Text 1")  
Weew, first wiki post. Here's where most info will exist 

***
## Reward mechanism
**BLOCK REWARD** ÷ _3,141,592_ * **credits**  
**BLOCK REWARD** ÷ _17.5_ * **work_units**


##### Example:
Processing 2 Work Unit that yielded 128,000 credits since the last snapshot.  
```
10 ÷ 3141592 * 128,000 = 0.407 BITG  
10 ÷ 17.5 * 2 = 1.142 BITG  
``` 
pay-out: **1.5502 BITG**


***
## File functionality 
### **build.sh**
Set _.py_ files in _src/_ with the appropriate permissions 
```sh
chmod +x 
```
>**Create cronjob(s)**
>>0 */3 * * * running **_update_team_stats.py_** (At minute 0 past every 3rd hour.)  
>>1 */3 * * * running **_update_worker_stats.py_** (At minute 1 past every 3rd hour.)
