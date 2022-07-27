# Idunion-blockchain-dashboard Setup
If you are running locally, you must have `git`, `docker` and a bash terminal.

Clone repository with: git clone https://github.com/amosproj/amos2022ss06-idunion-blockchain-dashboard.git

## Python environment
Make sure to be in the python environment that has the requirements of [Indy-vdr](https://github.com/amosproj/amos2022ss06-idunion-blockchain-dashboard/blob/main/src/fetch-validator-status/install_indy-vdr.md) fulfilled.

## Run the setup script

For a full list of script options run:
```bash
cd amos2022ss06-idunion-blockchain-dashboard/src/fetch-validator-status
bash setup_script.sh -h
```

The following will run docker image of prometheus and grafana and output in prometheus format, with the default network of "British Colombia testnet" and sample size of 
120 (1 sample every minute). The node exporter is running by default but will
display the node metrics in the port 9100 only when the prometheus flag (-p) is passed 
```bash
cd amos2022ss06-idunion-blockchain-dashboard/src/fetch-validator-status
bash setup_script.sh -d -p
```

## Connect Grafana with Prometheus

- Open Grafana via UI: http://localhost:3000
- Login with default account username: admin and default password: admin
- Click configuration -> data source -> add data source
- Choose Prometheus database
- Paste the copied URL in format http://URL:9090
- Click save and test
