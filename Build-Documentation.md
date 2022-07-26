# Idunion-blockchain-dashboard Setup
Clone repository with: git clone https://github.com/amosproj/amos2022ss06-idunion-blockchain-dashboard.git

## Python environment
Make sure to be in the python environment that has the requirements of [Indy-vdr](https://github.com/amosproj/amos2022ss06-idunion-blockchain-dashboard/blob/main/indy-node-monitor/fetch-validator-status/install_indy-vdr.md) fulfilled.

## Run the setup script 
```bash
cd amos2022ss06-idunion-blockchain-dashboard/indy-node-monitor/fetch-validator-status
bash setup_script.sh -d -p
```

## Connect Grafana with Prometheus

- Open Grafana via UI: http://localhost:3000
- Login with default account username: admin and default password: admin
- Click configuration -> data source -> add data source
- Choose Prometheus database
- Paste the copied URL in format http://URL:9090
- Click save and test
