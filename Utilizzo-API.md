<h1>Main Markets</h1>
<ul>
<li>Kraken - <a href="https://www.kraken.com/">https://www.kraken.com</a></li>
<li>bitfinex - <a href="https://www.bitfinex.com/">https://www.bitfinex.com</a></li>
<li>bitstamp - <a href="https://www.bitstamp.net/">https://www.bitstamp.net</a></li>
<li>coinbase - <a href="https://www.coinbase.com/">https://www.coinbase.com</a></li>
</ul>

<h1>API - GET SINGLE MARKET</h1>
Request:
<code>exchange?=kraken
</code><br>

Answer: <code style="color:green">{"success":true,"crypto":"BTC","n_exchange":1,"exchange":[{"0":{"nome":"kraken","valore":3202.2}}]}</code>

<h1>API - GET MULTIPLE MARKET</h1>
Request: <code>exchange?=kraken,coinbase,bitfinex,bitstamp</code><br>
Answer:
<code style="background-color:green">
{"success":true,"crypto":"BTC","n_exchange":4,"exchange":[{"0":{"nome":"kraken","valore":3202.6}},{"1":{"nome":"bitstamp","valore":3206.51}},{"2":{"nome":"coinbase","valore":3208.1}},{"3":{"nome":"bitfinex","valore":3273.8}}]}
</code>

