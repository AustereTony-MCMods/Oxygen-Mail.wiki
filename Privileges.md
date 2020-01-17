# Oxygen: Mail Privileges

Privilege System general information: [link](https://github.com/AustereTony-MCMods/Oxygen-Core/wiki/Privilege-System)

Privileges added by Mail:

 - "mail:mailboxSize" [id - 800, type - INT] - determines the size of the mailbox
 - "mail:allowMailSending" [id - 801, type - INT] - the ability to send mail. By default, any player can send mail.
 - "mail:mailSendingCooldownSeconds" [id - 802, type - INT] - cooldown for sending mail
 
 - "mail:remittanceMaxValue" [id - 820, type - LONG] - maximum amount of money transfer
 - "mail:packageMaxAmount" [id - 821, type - INT] - the maximum number of items in the package
 - "mail:packageWithCODMaxValue" [id - 822, type - LONG] - the maximum amount for cash on delivery
 
 - "mail:letterPostageValue" [id - 830, type - INT] - fee for sending a letter
 - "mail:remittancePostagePercent" [id - 831, type - INT] - money transfer sending fee (percentage of the transfer amount)
 - "mail:packagePostageValue" [id - 832, type - LONG] - fee for sending the package
 - "mail:packageWithCODPostagePercent" [id - 833, type - INT] - commission for the sale of an item by cash on delivery (percentage of the price)

Privilege values override the corresponding configuration settings.
