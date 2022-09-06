# Integration steps

0. Make sure that DApp interface is adopted for mobile platforms;
1. Implement [Metamask protocol](https://docs.metamask.io/guide/rpc-api.html) on DApp side to communicate with Nova wallet mobile application [web bridge](https://github.com/nova-wallet/nova-wallet-metamask-js/blob/main/index.js). Follow best practice for [Metamask on mobile](https://docs.metamask.io/guide/mobile-best-practices.html#the-provider-window-ethereum);
2. Make sure DApp properly switches chain using ```wallet_addEthereumChain``` and ```wallet_switchEthereumChain``` [protocol functions](https://docs.metamask.io/guide/rpc-api.html#table-of-contents) if Nova Wallet returns unsupported chain id;
3. Use ```window.ethereum.isNovaWallet``` flag to determine that Nova Wallet connection option is supported and allow user to initiate it manually by choosing the option in the DApp interface. Feel free to use [brand kit](https://drive.google.com/drive/folders/10QbuBxVSASpUVYSGcW3e2gY4EzcR6p46) to display Nova Wallet icon for connection option in the DApp interface;

# Check integration

0. Deploy DApp with Nova Wallet integration on your testing environment and copy the url;
1. Download latest Nova Wallet application from our [website](https://novawallet.io);
2. Launch the app and create watch only wallet by using default NOVA option or by providing your wallet's Substrate and Ethereum addresses;
3. Open DApp by pasting DApp url into search field on DApps (Android)/Browser (iOS) tab;
4. Initiate connection in the DApp interface using Nova Wallet option and make sure that wallet authorisation screen appears in the Nova Wallet;
5. Accept connection in the Nova Wallet and make sure that DApp interface switches to the connected state (address from the Nova Wallet displays correctly);
6. Initiate transaction from DApp interface and make sure that transaction confirmation screen appears in the Nova Wallet;
7. If you encountered any problems contact us either [in telegram](https://t.me/novawallet) or by [by email](mailto:support@novawallet.io) to obtain debuggable build
