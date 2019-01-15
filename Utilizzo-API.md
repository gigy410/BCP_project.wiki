<h1>Main Markets</h1>
<ul>
<li>Kraken - <a href="https://www.kraken.com/">https://www.kraken.com</a></li>
<li>bitfinex - <a href="https://www.bitfinex.com/">https://www.bitfinex.com</a></li>
<li>bitstamp - <a href="https://www.bitstamp.net/">https://www.bitstamp.net</a></li>
<li>coinbase - <a href="https://www.coinbase.com/">https://www.coinbase.com</a></li>
</ul>

<h1>API - GET SINGLE MARKET</h1>
Request:
<code>API/exchange?=kraken
</code><br>

Answer: <br>
<code>
{"success":true,"crypto":"BTC","n_exchange":1,"exchange":[{"0":{"nome":"kraken","valore":3202.2}}]}
</code>

<h1>API - GET MULTIPLE MARKET</h1>
Request: <code>API/exchange?=kraken,coinbase,bitfinex,bitstamp</code><br>
Answer:
<code>
{"success":true,"crypto":"BTC","n_exchange":4,"exchange":[{"0":{"nome":"kraken","valore":3202.6}},{"1":{"nome":"bitstamp","valore":3206.51}},{"2":{"nome":"coinbase","valore":3208.1}},{"3":{"nome":"bitfinex","valore":3273.8}}]}
</code>

<h1>API - CHANGE CRYPTO ASSET</h1>
Request: <code>API/exchange?=kraken,coinbase&crypto=ETH</code><br>
Answer:
<code>
{"success":true,"crypto":"ETH","n_exchange":2,"exchange":[{"0":{"nome":"kraken","valore":110.99}},{"1":{"nome":"coinbase","valore":111.11}}]}
</code>
> 

