## Requirements
* Install [Composer](https://getcomposer.org/)
* Install [Node/NPM](https://nodejs.org/en/download/)

Recommend using [NVM](https://github.com/nvm-sh/) to be able to download and switch between different versions of node.

## Building
* Clone the repo from github and checkout the branch you want to build
* Navigate to that directory.
* Follow [development instuctions](https://github.com/woocommerce/pinterest-for-woocommerce#development) i.e.
  * `composer install`
  * `npm install`
  * `npm build:zip` or `npm run build:zip` (depending on your setup)

This should place a `pinterest-for-woocommerce.zip` with the main plugin root directory that can be installed on a WordPress site.

The [plugin version can be bumped](https://github.com/woocommerce/pinterest-for-woocommerce/commit/d8aa2db15074ecfcabb62af2c5bb925aad18751d) prior to building if you would like play around with different builds/naming yourself.
  
