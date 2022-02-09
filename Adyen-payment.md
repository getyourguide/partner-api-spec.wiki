We use the client side encryption method from Adyen for our API payments. Please note that it is not possible to use any other payment provider with our API. For the test system, you can use our dummy credit card information to perform a payment. Note that the name of the credit card holder is arbitrary for the cards below, but still needs to be passed to the Adyen encryption script.

* Test Card 1
    * Credit Card Number: 5555 4444 3333 1111
    * CVC: 737
    * Expiration Date: 03/2030

* Test Card 2 (enforces 3D Secure)
    * Credit Card Number: 6771 8309 9999 1239
    * CVC: 737
    * Expiration Date: 03/2030

This test credit card is maintained by our payment service provider Adyen, so the information might get updated without prior notice. To get an up-to-date list of all Adyen testing credit cards follow [this link](https://docs.adyen.com/development-resources/test-cards/test-card-numbers/). Please keep in mind that we might not support all credit card brands that are available in Adyens' selection, only the ones returned from the [configuration endpoint](https://code.getyourguide.com/partner-api-spec/#/Configuration/configurationPayment).

First of all, you need to create a Form, so that your user can insert the Credit Card data. The template for the form is the following:
```html {attr.source='.numberLines'}
<!DOCTYPE html>
<html lang="en">
  <head>
    <title>Example Payment Form</title>
    <meta http-equiv="Content-Type" content="text/html; charset=UTF-8">
    <link rel="stylesheet" href="css/cse-example-form.css" type="text/css" />
    <!-- <link rel="stylesheet" href="css/adyen.cardtype.css" type="text/css" /> -->
  </head>
  <body>
        <form method="POST" action="#handler" id="adyen-encrypted-form">
            <fieldset>
                <legend>Card Details</legend>
                <div class="field">
                    <label for="adyen-encrypted-form-number">
                        <span>Card Number</span>
                        <input type="text" id="adyen-encrypted-form-number" value="5555444433331111" size="20"
                            autocomplete="off" data-encrypted-name="number" />
                    </label>
                    <span id="cardType"></span>
                </div>

                <div class="field">
                    <label for="adyen-encrypted-form-cvc">
                        <span>CVC</span>
                        <input type="text" id="adyen-encrypted-form-cvc" value="737" size="4" maxlength="4" autocomplete="off"
                            data-encrypted-name="cvc" />
                    </label>
                </div>

                <div class="field">
                    <label for="adyen-encrypted-form-holder-name">
                        <span>Card Holder Name</span>
                        <input type="text" id="adyen-encrypted-form-holder-name" value="John Doe" size="20" autocomplete="off"
                            data-encrypted-name="holderName" />
                    </label>
                </div>

                <div class="field">
                    <label for="adyen-encrypted-form-expiry-month">
                        <span>Expiration (MM/YYYY)</span>
                        <input type="text" value="06" id="adyen-encrypted-form-expiry-month" maxlength="2" size="2"
                            autocomplete="off" data-encrypted-name="expiryMonth" /> /
                    </label>
                    <!-- Do not use two input elements inside a single label. This will cause focus issues on the seoncd and latter fields using the mouse in various browsers -->
                    <input type="text" value="2016" id="adyen-encrypted-form-expiry-year" maxlength="4" size="4"
                        autocomplete="off" data-encrypted-name="expiryYear" />
                </div>

                <input type="hidden" id="adyen-encrypted-form-expiry-generationtime" value="generate-this-server-side"
                    data-encrypted-name="generationtime" />
                <input type="submit" value="Submit" />
            </fieldset>
        </form>

        <!-- How to use the Adyen encryption client-side JS library -->
        <!-- N.B. Make sure the library is *NOT* loaded in the "head" of the HTML document -->
        <script type="text/javascript" src="js/adyen.encrypt.min.js?0_1_24"></script>
        <!-- <script type="text/javascript" src="js/addOns/adyen.cardtype.min.js?0_1_24"></script>--> 
        
        <script type="text/javascript">
            
            // generate time client side for testing only... Don't deploy on a
            // real integration!!!
            document.getElementById('adyen-encrypted-form-expiry-generationtime').value = new Date().toISOString();
        
            // the form element to encrypt
            var form    = document.getElementById('adyen-encrypted-form');
            
            // the public key
            var key     =   "get this from the configuration/payment endpoint"; 
 
            var options = {}; // https://github.com/Adyen/adyen-cse-web/blob/master/adyen.encrypt.simple.html
            
            // Set a element that should display the card type
            options.cardTypeElement = document.getElementById('cardType');
            
            // the form will be encrypted before it is submitted
            var encryptedForm = adyen.encrypt.createEncryptedForm( form, key, options);
            
            
        </script>
    </body>
</html>
```
Testing the payment and going Live with it, can require an extra effort. For this reason, Adyen prepared repositories for the most common architectures. Please check:

*   Web: [https://github.com/Adyen/adyen-cse-web](https://github.com/Adyen/adyen-cse-web)
*   iOS: [https://github.com/Adyen/adyen-cse-ios](https://github.com/Adyen/adyen-cse-ios)
*   Android: [https://github.com/Adyen/adyen-cse-android](https://github.com/Adyen/adyen-cse-android)

You will find that the repositories above are marked as deprecated by Adyen. This has no effect on the implementation, please use them as described.

We can also provide you with a public [github repository](https://github.com/getyourguide/affiliate-partner-api-booking-example) containing a minimal implementation of the checkout for your convenience.