# **ETH CDP Service**

Retrieve the ETH CDP Service through Maker.service('cdp').
The ETH CDP Service exposes the risk parameter information for the Ether CDP type (in single-collateral Dai, this is the only CDP Type)


    const ethCdp = maker.service('cdp');


## **getLiquidationRatio**

**Params:** none

- **Returns:** promise (resolves to liquidation ratio)

`getLiquidationRatio()` returns a decimal representation of the liquidation ratio, e.g. 1.5


    const ratio = await ethCdp.getLiquidationRatio();
## **getLiquidationPenalty**

**Params:** none

- **Returns:** promise (resolves to liquidation penalty)

`getLiquidationPenalty()` returns a decimal representation of the liquidation penalty, e.g. 0.13


    const penalty = await ethCdp.getLiquidationPenalty();
## **getAnnualGovernanceFee**

**Params:** none

- **Returns:** promise (resolves to yearly governance fee)

`getAnnualGovernanceFee()` returns a decimal representation of the annual governance fee, e.g. 0.005.


    const fee = await ethCdp.getAnnualGovernanceFee();

*Note: this is often referred to as the* `*Stability Fee*`*, even though technically the* `*Stability Fee*` *is the fee that is paid in Dai, and the* `*Governance Fee*` *is the fee that is paid in MKR. But since fees are only paid in MKR in Single-Collateral Dai, and only paid in Dai in Multi-Collateral Dai, the fee in Single-Collateral Dai is often referred to as the* `*Stability Fee*` *to be consistent with the term that will be used in Multi-Collateral Dai and to avoid unduly confusing regular users.*



# **Exchange Service**

Retrieve the OasisExchangeService (or alternative implementation) through `Maker.service('exchange')`.
The exchange service allows to buy and sell DAI, MKR, and other tokens. The default OasisExchangeService implementation uses the OasisDEX OTC market for this.


    const exchange = maker.service('exchange');



## **sellDai**

Sell a set amount of DAI and receive another token in return.

- **Parameters**
  - `daiAmount` - Amount of DAI to sell.
  - `tokenSymbol` - Token to receive in return.
  - `minFillAmount` - Minimum amount to receive in return.
- **Returns:** promise (resolves to [OasisOrder](https://makerdao.com/documentation/#oasisorder) once mined)


    // Sell 100.00 DAI for 0.30 WETH or more.
    const sellOrder = await exchange.sellDai('100.0', 'WETH', '0.30');
## **buyDai**

Buy a set amount of DAI and give another token in return.

- **Parameters**
  - `daiAmount` - Amount of DAI to buy.
  - `tokenSymbol` - Token to give in return.
  - `minFillAmount` - Maximum amount to give in return.
- **Returns:** promise (resolves to [OasisOrder](https://makerdao.com/documentation/#oasisorder) once mined)


    // Buy 100.00 DAI for 0.30 WETH or less.
    const buyOrder = await exchange.buyDai('100.0', 'WETH', '0.35');
## **OasisOrder**

`OasisOrders` have a few methods: * `fillAmount`: amount of token received in exchange * `fees()`: amount of ether spent on gas * `created()`: timestamp of when transaction was mined


    const buyOrder = await exchange.buyDai('100.0', 'WETH', '0.35');
    const fillAmount = buyOrder.fillAmount();
    const gasPaid = buyOrder.fees();
    const created = buyOrder.created();
# **System Status**