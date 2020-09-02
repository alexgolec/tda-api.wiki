This example demonstrates the following:
* Using a deque of size=1, the example implements a producer (`read_stream()`) consumer (`main()`) topology. The benefits of this approach are two fold.
** The message stream never gets backed up (when implemented properly, assuming reasonable stream sizes, and assuming normal network performance).
** The consumer has the ability to get the latest or oldest data (deque left vs deque right). Currently the deque size is set to 1, feel free to increase it.
* Executing HTTP API endpoints concurrently using multi-threading. This realizes significant speed improvements.
* Code that allows you to exit your application from the command line using CTRL+C
** NOTE: I do not fully understand how this code works

## Example Code
```python
from tda.auth import easy_client
from tda.client import Client
from tda.streaming import StreamClient
import asyncio
import time
import signal
import sys
from collections import deque
from datetime import datetime, timezone, timedelta

client = easy_client(
        api_key='1111111111111111111',
        redirect_uri='https://localhost:8080',
        token_path='tokens.ini')
stream_client = StreamClient(client, account_id=1111111)

# Exception definition to enable exiting the app with ctrl+c
class GracefulExit(SystemExit):
    code = 1

# Function called when ctrl+c pressed
def raise_graceful_exit(*args):
    loop.stop()
    print("User initiated shutdown")
    raise GracefulExit()

# login to TDA, setup stream, subscribe to streams and add a stream handler
# this setups up a producer loop, using a deque of size=1 to send date to the consumer
async def read_stream(message_queue):
    await stream_client.login()
    await stream_client.quality_of_service(StreamClient.QOSLevel.EXPRESS)
    await stream_client.timesale_equity_subs(['GOOG', 'AAPL', 'GE', 'SPY', 'NFLX', 'WRB', 'CRWD', 'DOCU'])
    stream_client.add_timesale_equity_handler(lambda msg: message_queue.append(msg))

    while True:
        await stream_client.handle_message()

# asyncio.loop.run_in_executor only accepts *args and not **kwargs. Since client.get_price_history()
# accepts 8 arguments, this wrapper is used to keep the code cleaner.
def price_history_wrapper(ticker, start, end):
    request = client.get_price_history(ticker,
            period_type=client.PriceHistory.PeriodType.MONTH,
            frequency_type=client.PriceHistory.FrequencyType.DAILY,
            start_datetime=start,
            end_datetime=end)
    return request

async def main():
    message_queue = deque(maxlen = 1)
    asyncio.create_task(read_stream(message_queue))
    
    # defining date range for price history
    start_date = datetime.now(timezone.utc) - timedelta(days=10)
    end_date = start_date + timedelta(days=4)

    while True:
        begin = time.time()
        # the consumer side of the producer consumer. Since this is a deque of size=1
        # the data on the queue will always be the latest data.
        try:
            timesales = message_queue.pop()
        except:
            await asyncio.sleep(0.001)
            continue

        # enumerate a list of unique stocks, only retain most recent price
        prices_today = {}
        for sale in timesales['content']:
            prices_today[sale['key']] = sale['LAST_PRICE']

        # For each unique ticker found in timesales, in parallel, query that ticker's price history
        # from 10 days ago.
        futures = []
        for ticker in prices_today:
            futures.append(loop.run_in_executor(None, price_history_wrapper, ticker, start_date, end_date))
        
        # Return data from concurrent threads and extract closing prices
        prices_past = {}
        for future in futures:
            response_json = (await future).json()
            ticker = response_json['symbol']
            prices_past[ticker] = response_json['candles'][0]['close']

        # Compare 10 day old price to most recent sale price
        for ticker, price in prices_today.items():
            price_change_10_day = price - prices_past[ticker]
        
        print('Elapsed Time: {}'.format((time.time() - begin)))

# assign signals to raise_graceful_exit function. These signals get fired when
# you press ctrl+c
loop = asyncio.get_event_loop()
signal.signal(signal.SIGINT, raise_graceful_exit)
signal.signal(signal.SIGTERM, raise_graceful_exit)

print('press CTRL-C to exit the application')

try:
    loop.run_until_complete(main())
except GracefulExit:
    pass
```

## Output
```
press CTRL-C to exit the application
Elapsed Time: 0.6163864135742188
Elapsed Time: 0.16338634490966797
Elapsed Time: 0.18345904350280762
Elapsed Time: 0.16280746459960938
Elapsed Time: 0.11044144630432129
Elapsed Time: 0.20300769805908203
Elapsed Time: 0.10935544967651367
Elapsed Time: 0.25236010551452637
Elapsed Time: 0.12500953674316406
Elapsed Time: 0.17186975479125977
Elapsed Time: 0.14059782028198242
Elapsed Time: 0.12502145767211914
Elapsed Time: 0.11170125007629395
Elapsed Time: 0.1874988079071045
User initiated shutdown
```

### References
Pending, I will be linking to all documents that helped me create this example.