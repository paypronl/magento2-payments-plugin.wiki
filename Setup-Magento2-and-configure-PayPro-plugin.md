I tried to build Magento2 by myself and bitnami, both are failed.

In the end I choose to use a [docker image for Magento2](https://github.com/alexcheng1982/docker-magento2)

### Docker Settings ###
Make sure you have increase SWAP memory in _DOCKER -> PREFERENCES_ from **1.5GB**

### Setup Magento2 ###
- Download repository
  ```
  git clone https://github.com/alexcheng1982/docker-magento2.git
  cd docker-magento2
  ```
- Edit env file
  ```
  MAGENTO_TIMEZONE=Europe/Amsterdam
  MAGENTO_DEFAULT_CURRENCY=EUR
  ```
- Run docker
  ```
  docker-compose up -d
  ```
- Install Magento and sample data, check the _container_name_ with `docker ps`
   ```
   docker exec -it <container_name> install-magento
   docker exec -it <container_name> install-sampledata
   ```
- Test the website
  visit [http://local.magento](http://local.magento) via the browser, you should see the sample website
  
  (make sure you have put below rule in /etc/hosts on your local machine)
  ```
  127.0.0.1    local.magento
  ``` 
### Install PayPro plugin ###
- Enter the docker
  ```
  docker exec -it <container_name> bash
  ```
- Create folder
  ```
  mkdir -p /var/www/html/app/code/Magento/PayProPaymentGateway
  ```
- Put your prepared zip file in `/var/www/html/app/code/Magento/PayProPaymentGateway`
- Extract the zip file
  ```
  unzip magento2-payments-plugin.zip
  ```
- Install plugin
  ```
  cd /var/www/html
  composer require paypro/paypro-php-v1
  bin/magento setup:upgrade
  ```
- Clean cache and reindex (not sure if it is required)
  ```
   bin/magento cache:clean
   bin/magento indexer:reindex
  ```
### Configure PayPro plugin ###
- Login to admin panel [http://local.magento/index.php/admin](http://local.magento/index.php/admin) with `admin/magentorocks1`
- Go to _Stores -> Configuration -> Sales -> Payment Methods -> Other Payment Methods_
- You should see `PayPro Gateway`, `PayPro iDEAL` ... as well as other payment methods
- Configure the **API KEY**, you can find your PayPro API key at [https://www.paypro.nl/api](https://www.paypro.nl/api) or in your dashboard at **Webshop Koppelen**
- Enable **iDEAL** or one of the PayPro payment methods
### Test PayPro plugin ###
- Select a product and click **Add to Cart**
- View your cart -> click **Proceed to Checkout**
- Filling your Shipping Address
- Next you will see the **Payment Method** page, select **iDEAL** and your bank issuer, click **Place Order**
- The payment should be successful
- For local machine testing, we can also set `public static $apiUrl = 'http://localhost:3000/post_api';` in `vendor/paypro/paypro-php-v1/lib/PayPro.php`. (make sure you have also fill in the API key from your local machine)

### Troubleshooting ###
-  Permission issue with `generated` directory: if you got an error regarding to the permission of `generated` folder after executing `setup:upgrade` command, please execute the command below:
   ```
   cd /var/www/html
   find . -type f -exec chmod 644 {} \;
   find . -type d -exec chmod 755 {} \;
   find var pub/static pub/media  generated/ app/etc -type f -exec chmod g+w {} \;
   find var pub/static pub/media generated/ app/etc -type d -exec chmod g+ws {} \;
   chown -R :www-data .
   chmod u+x bin/magento
   ```

### User Guide ###
- Google Doc: https://docs.google.com/document/d/1PD82NUYazXZs0a-CbB0CL5lz2tm270AJVhAInfocYmQ/edit#heading=h.agnfwqnksz99
- Reference
  - https://marketplace.magento.com/media/catalog/product/mollie-magento2-1-12-2-ce/user_guides.pdf
  - https://marketplace.magento.com/media/catalog/product/stripe-stripe-payments-1-9-2-ce/installation_guides.pdf


### Mac OSX Setup ###
- MAMP https://www.mageplaza.com/devdocs/how-install-magento-2-mac-osx.html