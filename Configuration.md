# Oxygen: Mail Configuration

General configuration information: [link](https://github.com/AustereTony-MCMods/Oxygen-Core/wiki/Configuration)

File structure:

![](https://github.com/AustereTony-MCMods/Oxygen-Mail/blob/info/wiki/images/mail_config.png)

Parameters:

 Client
 - "enable_mail_menu_key" [boolean] - enable the "open mail menu" key

 If "true", then the key binding "open mail menu" will be created and added to the control settings menu.
 
 Server
 - "mailbox_size" [int] (synchronized) - mailbox size

   System mail sent using commands and returns unclaimed mail ignore mailbox capacity.
 - "system_letter_expire_time_hours" [int] (synchronized) - the storage period of the letter sent by the system in hours

   After this time, the server mail will be deleted when the server reboots. The value "- 1" means unlimited storage.
 - "letter_expire_time_hours" [int] (synchronized) - the storage period of the letter sent by the player in hours
 - "system_remittance_expire_time_hours" [int] (synchronized) - the storage period of the money transfer sent by the system in hours
 - "remittance_expire_time_hours" [int] (synchronized) - the storage period of the money transfer sent by the player in hours
 - "system_package_expire_time_hours" [int] (synchronized) - the storage period of the package sent by the system in hours
 - "package_expire_time_hours" [int] (synchronized) - the storage period of the package sent by the player in hours
 - "package_with_cod_expire_time_hours" [int] (synchronized) - the storage period of the package with cash on delivery in hours
 - "mail_sending_cooldown_seconds" [int] - cooldown for sending mail

   The player will not be able to send mail more often than specified in this parameter.
 - "remittance_max_value" [long] (synchronized) - maximum amount of money transfer

   The maximum amount that a player can send in one mail.
 - "package_max_amount" [int] (synchronized) - the maximum number of items in the package

   The maximum number of items (stack size) that a player can send in one mail. This number is limited by the value 
   java Short.MAX_VALUE (32767). The value "- 1" means that the maximum stack size will be used as limit.
 - "package_with_cod_max_value" [long] (synchronized) - the maximum price of cash on delivery

   The maximum price a player can request for package.
 - "letter_postage_value" [long] (synchronized) - a fee for sending a letter

   The money value that will be charged from the player for each text message sent.
 - "remittance_postage_percent" [int] (synchronized) - money transfer fee for sending a money transfer (percentage of the transfer amount)

   Percentage of the amount of the money transfer that will be charged to the player when sending the remittance.
 - "package_postage_value" [long] (synchronized) - fee for sending a package

   The money value that will be charged from the player for each parcel sent (the number of items is not taken into account). This fee is also charged when sending a parcel by cash on delivery.
 - "package_with_cod_postage_percent" [int] (synchronized) - commission for the sale of the item by cash on delivery (percentage of the price)

   Percentage of the requested value of the item that will be charged by the system if the addressee pays for the package.