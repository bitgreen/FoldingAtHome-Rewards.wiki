## Required Python libraries
```bash
sudo apt-get install python3-psycopg2
sudo pip3 install xmltodict

git clone https://github.com/jgarzik/python-bitcoinrpc.git
cd python-bitcoinrpc/
python3 setup.py install
```

## Schedule cron jobs
| scheduled job | script |
|--|--|
| **0** minutes past the _3rd_ hour | `update_team_stats.py` |
| **1** minutes past the _3rd_ hour | `update_workers_stats.py` |
| **3** minutes past the _3rd_ hour | `payout.py` |
```bash
./build.sh
```