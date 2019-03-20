## Electron / Node.js Crypto Value application
#### [_base layout / functionality built following:_ [Cousetro Crypto App](https://coursetro.com/courses/22/Creating-Desktop-Apps-with-Electron-Tutorial)]

### Custom functionality (_built by Cole Dixon_):
* Used CryptoCompare API to acquire 24hr HIGH/LOW and PERCENTAGE of valuation change
* Display the stats in MainWindow

![main app](https://github.com/coledixon/electron_crypto_app/blob/master/wiki%20images/main.PNG)

* Used CryptoCompare API to acquire current market values in multiple currencies
* Ability for user to dynamically change currency results between US ($) || EUR (€)

![currency change](https://github.com/coledixon/electron_crypto_app/blob/master/wiki%20images/currency.png)

* Ability to set currency valuation in newly selected currency (US ($) || EUR (€))

![notification](https://github.com/coledixon/electron_crypto_app/blob/master/wiki%20images/notify.PNG)

* HotKey toggle Chrome DevTools from application (_or dropdown menu_)

![dev tools](https://github.com/coledixon/electron_crypto_app/blob/master/wiki%20images/devTools.png)


------


### Base functionality (_from tutorial_):
* Application layout / design (_main window / subscreen_)
* Load current US ($) value of BitCoin from CryptoCompare API
* Set the value at which the user wants to be alerted
* Open subscreen (_Notification value window_) from Main window process

#### This is what the base application looks like after following tutorial

![base app](https://github.com/coledixon/electron_crypto_app/blob/master/wiki%20images/base.png)