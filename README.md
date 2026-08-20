To deploy poulpy-pir USDC/USDT ERC20 token retrieval demo on netlify under sub-domain: pir.phantom.zone.

First, generate-client specific files in `poulpy-eth-pir-demo`:
```
cd poulpy-eth-pir-demo
./client/build.sh web
```

Then copy over only the require client files for netlify deployment:
```
cd poulpy-eth-pir-demo
./scripts/transfer-frontend.sh
```

Set enviroment variable under the project on netlify:
```
PIR_BACKEND_URL = ...
```
