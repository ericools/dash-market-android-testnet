# Dash Market Android (testnet)

Test builds of the Dash Market shopper app for Dash Platform testnet. Download the APK from the Releases page.

**Sign in with Dash** uses DashPay's App Connect link, `dashpay://connect?v=2&n=t&r=…`. The **Open Dash wallet** button opens it in DashPay on the same phone. The QR code and **Copy sign-in link** carry the same link, so you can also scan it from DashPay on another phone. It needs a DashPay testnet build that handles `dashpay://connect` (11.9.2 or newer). A small **Try older link** button opens the earlier `dash-key:` form of the same request.

**Mainnet and testnet DashPay on one phone:** the app opens wallet links (sign-in and payments) in DashPay Testnet by package name: `hashengineering.darkcoin.wallet_test`, then `org.dash.dashpay.testnet`. The mainnet DashPay refuses testnet requests with "QR network does not match wallet network", so it never gets them. If no DashPay Testnet is installed, Android shows an app chooser. Pick DashPay Testnet there.

## License

Released under the MIT License, see [LICENSE](LICENSE).
