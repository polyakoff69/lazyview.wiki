<h1 style="text-align: center">Lazy Text View widget</h1>

<p align="center" style="text-align: center"><img alt="" src="http://polyakoff.ucoz.net/lazyview.gif" style="width: 700px; height: 436px;" /></p>

<p align="center" style="text-align: center">Screenshot</p>

<h2>What does it do and how it works</h2>

<p style="text-align: justify;">Lazy Text View widget is intended to display text on a web-page. The key feature is that it does not load whole text in the browser memory, but it displays only fragment (frame) of file. This allows to display large, very large, huge texts. The widget allows to scroll text up and down using<span style="font-family:courier new,courier,monospace;"> arrow keys</span>, <span style="font-family:courier new,courier,monospace;">PgUp</span>, <span style="font-family:courier new,courier,monospace;">PgDn</span>, <span style="font-family:courier new,courier,monospace;">Home</span>, <span style="font-family:courier new,courier,monospace;">End </span>as well as using mouse. On the left side line numbers are displayed and green indicator, which displays the current view position. Unfortunately, current version supports incremental scrolling only, it doesn&#39;t have vertical scrollbar, which could allow to jump to any random view position.</p>

<h2>Requirements</h2>

<p style="text-align: justify;">Lazy Text View widget is written using JavaScript and jQuery. So, it is required to include jQuery. Widget was tested with jQuery v. 1.4.1. Also jquery-mousewheel and jquery-toaster plugins are required.</p>

<h2>Architecture</h2>

<p style="text-align: justify;">The widget provides user interface for text display and requires server-side data source. You have to implement server-side component yourself, it&#39;s logic is quite simple. When the widget needs next chunk of text, it queries server (using POST-method) for the next chunk. The request specifies data source ID, starting number of string and quantity of requested strings. Also request specifies a direction: forward or reverse. So, you have to write program (servlet, controller etc...), which would be&nbsp;able to output some number of text strings starting from specified string in forward or reverse direction. You may use any programming language: Java, PHP, Pyton.... it doesn&#39;t matter. Your controller just must accept POST-request and output JSON-data. The widget accepts data in JSON format.&nbsp;</p>

<h2>License</h2>

<p style="text-align: justify;">Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the &quot;Software&quot;), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:<br />
<br />
The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.<br />
<br />
THE SOFTWARE IS PROVIDED &quot;AS IS&quot;, WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.</p>

<h2>Support</h2>

<p style="text-align: justify;">Write to <a href="mailto:i.polyakoff@inbox.ru" >i.polyakoff@inbox.ru</a>, if you have any questions or need support.
</p>
<h2>Donation</h2>

<p style="text-align: justify;">The&nbsp;software&nbsp;is free, and I hope that you find it useful. If you&#39;d like to support future development and new product features, please make a donation via PayPal - a secure online banking service.<br />
<br />
Please,&nbsp;use one of the following links to make a donation from either your PayPal account or using one of the major credit cards. If you would like to donate different amount please send me an e-mail and I&#39;ll prepare a secure link for your donation.<br />
&nbsp;</p>

<div style="text-align: center;"><strong><u><a href="http://www.paypal.me/ipolyakoff/5usd">Donate $5</a></u>&nbsp; &nbsp; &nbsp; <u><a href="http://www.paypal.me/ipolyakoff/10usd">Donate $10</a></u>&nbsp; &nbsp; &nbsp;&nbsp;<u><a href="http://www.paypal.me/ipolyakoff/15usd">Donate $15</a></u>&nbsp; &nbsp; &nbsp;&nbsp;<u><a href="http://www.paypal.me/ipolyakoff/20usd">Donate $20</a></u></strong></div>

<p><br />
The above method of donating is secure. PayPal guarantees your privacy and security. I never receive details of your payment other than the amount, your name, and your optional entered information.<br />
<br />
Many thanks to those of you have already made a donation. It is truly appreciated. Thank you for your support!</p>

<p>&nbsp;</p>

<hr />


<h2>&raquo; <a href="http://polyakoff.ucoz.net/publ/quick_start/1-1-0-1">Quick start guide</a></h2>

