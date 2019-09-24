**Please note that before using our decentralized advertising ecosystem you can try out the demo version. [Adshares Advertising Ecosystem Demo](https://github.com/adshares/adserver/wiki/How-to-use-Advertising-Ecosystem-Demo) can be used to get familiar with all the features of the platform. It necessary to join Testnet before using the demo.**

We have also created a demo website, which showcases how ad banners can be displayed on publishers' sites, depending on the device and the screen size.


## Introduction

Adshares Advertising Ecosystem is the first genuinely decentralized advertising network for programmatic advertising, with AdServers being some of its key components. 

The first step to join Adshares network as a publisher or as an advertiser is setting up an account on the AdServer. After registering and logging in there are two panels available - one for advertisers and one for publishers. Each of the panels offers a wide range of settings and options. Both, the advertisers and the publishers, also have access to history, as well as to e-mail and password settings. Apart from AdServers the network consists of components listed and described below. 


## Key components

### Advertiser module ###

Defining campaigns, setting campaign budget and targeting. Before launching a campaign the advertiser has to transfer ADS to the account and provide a minimum amount for a 1-hour campaign. Once all is set, the campaign, along with all related information, is distributed across the network. Based on the results, funds are transferred every hour directly to the publisher.

### Publisher module ###

Registering websites on which banners will be displayed, generating code to be placed on websites. The module automatically scans Adshares network in search of ads.

### AdSelect module ###

Handling ads display. AdSelect learns based on interaction history, views, payments and credibility of the advertiser. The module optimises ads selection to maximise publishers' revenue. As soon as the advertisement is selected and the campaign is live, all events are passed to the Advertiser module and the Publisher module.

### AdPay module ###

Calculating funds. Based on campaign results, the AdPay module decides once per hour how much should be transferred from the advertiser to the publisher. The transfer is made every hour, and the publisher can withdraw funds instantly. The advertiser sets the total budget for the entire campaign and the maximum budget for a specific event (CPM and CPC).

## How to use the AdServer – instruction for Advertisers

First, you need to register on the platform and confirm your registration via email. Before you start a new campaign you have add funds to your account. Simply click the "Add funds" button in the dropdown menu in the top right corner and follow the instructions. If you don't have ADS account yet, click [here](https://github.com/adshares/ads/wiki/How-to-get-ADS). The next step is the selection of Advertiser's dashboard, where you will find all campaign settings.

The entire process begins with creating new campaign, choosing settings and uploading ad banners. After clicking the "Create new campaign" button located in the top menu it's necessary to enter some basic information, such as campaign name, max CPC / CPM, start / end date etc. Next, you can set some optional targeting, and move on to creating your ad. It's possible to upload ad banners in HTML or jpg, png and gif formats. 

Your ads will be displayed on our partners' websites. Once your campaign is up and running, you can check how each of the banners is performing and make some adjustments to the campaign in case it's needed. To achieve the best results, we advise to always upload banners in all formats supported by the platform.

All events are balanced on an hourly basis, and payments are made instantly, which helps optimising campaign settings.

## How to use the AdServer – instruction for Publishers

**Please be advised that Adshares network supports only https-based sites and our ad units cannot be displayed on sites that do not use https.**

Once you register and confirm your registration via email, you need to select "Publisher" in the upper left corner. Next, you have to click the "Add new site" button located in the upper right corner and define the site you want to place banner ads on. 

![Step1](https://raw.githubusercontent.com/wiki/adshares/adserver/publisher1.jpg)

Once you enter all the required data, you can set filtering and select the ad unit size. 

![Step2](https://raw.githubusercontent.com/wiki/adshares/adserver/publisher2.jpg)

After you hit the "Publish site" button go to the main Publisher dashboard, click the "Select banners for approval" button located in the upper right corner, and accept banners you wish to display on your site. **It's an important step - please make sure to accept banners you want to display.**

![Step3](https://raw.githubusercontent.com/wiki/adshares/adserver/publisher3.jpg)

The selection procedure described above refers to the Global Classification (it applies to all your sites). You can also select banner ads independently for each of your sites. To do so, go to the main Publisher dashboard, click the website name, then the "Select banners for approval" button and follow the same procedure. In such case, the classification will apply to the selected website only.

![Step4](https://raw.githubusercontent.com/wiki/adshares/adserver/publisher4.jpg)

As soon as you are done with the banner selection, click the website name in the main Publisher dashboard, then the "Get code" button, copy the generated code and place it on your website.

![Step5](https://raw.githubusercontent.com/wiki/adshares/adserver/publisher5.jpg)
![Code](https://raw.githubusercontent.com/wiki/adshares/adserver/code.png)

Payments from advertisers are made on hourly basis, which lets the publisher see immediate effects of campaigns and withdraw funds right away.

## How to place an Ad Unit on a Wordpress website

The code can be generated and placed on a website in a way described above. Additionally, we developed a [plugin](http://adshar.es/wordpress) for WordPress websites, which provides integration with Adshares AdServer for publishers. It makes the implementation even more straightforward and automates the process of placing the code on the website.

The installation is very simple. You just need to go to Your Website -> Plugins -> Add New, search for "Adshares" and click "Install Now". There is also an [alternative installation](https://wordpress.org/plugins/adshares/#installation) for those who prefer to use Composer.

Once the plugin is installed, all you need to do is type in AdServer url address as "Server URL", log in into your Adshares account using your registration credentials, and select which ad units will be displayed. The plugin supports various options for position and visibility.

![WordPress](https://raw.githubusercontent.com/wiki/adshares/adserver/wordpress.png)

In case of high demand for a similar plugin for other popular platforms, we may consider creating dedicated plugins. If you own a website based on a popular platform and would be in interested in such a plugin, please get in touch with us.  

## How to withdraw ADS coins from the platform

If you want to withdraw funds from the platform account you need to:
*	Log in to the platform 
*	Select “Billing & Payments” from the dropdown menu in the upper right corner
*	Click the “Withdraw Funds” button
*	Enter the ADS account address you want to send your funds to. Please double-check if the address is correct
*	Enter the amount you want to withdraw
*	Add a message if necessary (e.g. when transferring funds to exchanges)
*	Click the “Withdraw” button

The transfer should take up to 15 min. It may take longer in case you’re sending your funds to an exchange. 

[Click here](https://github.com/adshares/ads/wiki/How-to-get-ADS#cryptocurrency-exchanges) to learn more about exchanges supporting ADS coins.


***

**Please remember that it is necessary to include a message when transferring ADS coins TO a cryptocurrency exchange. The message to be copy-pasted is always provided by the exchange – please see a relevant part of the deposit section on your trading platform. It is not necessary to include a message when transferring ADS coins to your ADS Wallet or your ADS account on the platform.**
 