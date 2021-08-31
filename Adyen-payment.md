 <p>We use the client side encryption method from Adyen for our API payments. For the test system, you can use our dummy credit card information to perform a payment.</p>
	<h4>Test Card 1</h2>
		<ul>
			<li>Credit Card Number: 5555 4444 3333 1111</li>
			<li>CVC: 737</li>
			<li>Expiration Date: 03/2030</li>
		</ul>
	<h4>Test Card 2 (enforces 3D Secure)</h2>
		<ul>
			<li>Credit Card Number: 6771 8309 9999 1239</li>
			<li>CVC: 737</li>
			<li>Expiration Date: 03/2030</li>
		</ul>
	<p>This test credit card is maintained by our payment service provider Adyen, so the information might get updated without prior notice. To get an up-to-date list of all Adyen testing credit cards follow <a href="https://docs.adyen.com/development-resources/test-cards/test-card-numbers/">this link</a>. Please keep in mind that we might not support all credit card brands that are available in Adyens' selection, only the ones returned from the <a href="configuration-endpoint">configuration endpoint.</a></p>
    <p>First of all, you need to create a Form, so that your user can insert the Credit Card data. The template for the form is the following:</p>
		<pre><code class="language-markup">&lt;form method="POST" action="#handler" id="adyen-encrypted-form">
			&lt;input type="text" size="20" autocomplete="off"
				   data-encrypted-name="number" />
			&lt;input type="text" size="20" autocomplete="off"
				   data-encrypted-name="holderName" />
			&lt;input type="text" size="2" maxlength="2" autocomplete="off"
				   data-encrypted-name="expiryMonth" />
			&lt;input type="text" size="4" maxlength="4" autocomplete="off"
				   data-encrypted-name="expiryYear" />
			&lt;input type="text" size="4" maxlength="4" autocomplete="off"
				   data-encrypted-name="cvc" />
			&lt;input type="hidden" value="generate-this-server-side"
				   data-encrypted-name="generationtime" />
			&lt;input type="submit" value="Pay" />
		&lt;/form></code></pre>
    <p>Now that you have the Form, you have to include the Adyen Javascript and parse the Form to generate each time the right Adyen string:</p>
		<pre><code class="language-javascript">&lt;script type="text/javascript">(function() {
			var key = "your key as retrieved from the configuration-endpoint";
			var options = {}; // See adyen.encrypt.nodom.html for details
			var cseInstance = adyen.encrypt.createEncryption(key, options);
			function encryptMyData() {
				var postData = {};
				var cardData = {
					number : cardNumber,
					cvc : cvc,
					holderName : holderName,
					expiryMonth : expiryMonth,
					expiryYear : expiryYear,
					generationtime : generationtime
				};
				postData['adyen-encrypted-data'] = cseInstance.encrypt(cardData);
				// AJAX call or different handling of the post data
			}
			// Enable behavior tracking on number and CVC fields
			// Initiate before user interacts with the referenced fields.
			cseInstance.monitor( 'number', document.getElementById('numberField') );
			cseInstance.monitor( 'cvc', document.getElementById('numberField') );
		})();&lt;/script></code></pre>

 <p>Testing the payment and going Live with it, can require an extra effort. For this reason, Adyen prepared repositories for the most common architectures. Please check:</p>
    <ul>
        <li>Web: <a href="https://github.com/Adyen/adyen-cse-web">https://github.com/Adyen/adyen-cse-web</a></li>
        <li>iOS: <a href="https://github.com/Adyen/adyen-cse-ios">https://github.com/Adyen/adyen-cse-ios</a></li>
        <li>Android: <a href="https://github.com/Adyen/adyen-cse-android">https://github.com/Adyen/adyen-cse-android</a></li>
	</ul>
	<p>You will find that the repositories above are marked as deprecated by Adyen. This has no effect on the implementation, please use them as described.</p>
	<p>We can also provide you with a public <a href="https://github.com/getyourguide/affiliate-partner-api-booking-example">github repository</a> containing a minimal implementation of the checkout for your convenience.</p>