Create a function named equity_sell_trailingstop in equities.py

`def equity_sell_trailingstop(symbol, quantity):
    from tda.orders.common import Duration, EquityInstruction,StopPriceLinkType,StopPriceLinkBasis
    from tda.orders.common import OrderStrategyType, OrderType, Session
    from tda.orders.generic import OrderBuilder

    return (OrderBuilder()
            .set_order_type(OrderType.TRAILING_STOP)
            .set_session(Session.NORMAL)
            .set_duration(Duration.DAY)
            .set_stop_price_link_type(StopPriceLinkType.VALUE)
            .set_stop_price_link_basis(StopPriceLinkBasis.LAST)
            .set_order_strategy_type(OrderStrategyType.SINGLE)
            .add_equity_leg(EquityInstruction.SELL, symbol, quantity))`

 Import the equity_sell_trailingstop in your python file 
