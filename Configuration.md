To configure some parameters globally, the "trade.json" configuration file is used. It will be created in the ".minecraft/confg /oxygen/" folder after the first launch of the game. The parameters of this config are synchronized with the client when connected to the server.

_The type of value specified in brackets_

**Parameters**

"mail_save_delay_minutes" (int) -

Interval of data recording (mailboxes) in minutes. Data is recorded only when there is a change.

"mailbox_size" (int) -

Mailbox size. The maximum number of letters that a player can receive from other players. System mail (returns, etc.) ignore this parameter, but increase the counter of incoming messages. This value can be overridden by the privilege system.

"system_letter_expire_time_hours" (int) -

The system letter storage time (sent by the system, not by the player) in hours. After this time, the mail will be deleted (during server restart). A value of "-1" means unlimited storage.

"letter_expire_time_hours" (int) -

The storage time of the letter (sent by the player) in hours. After this time, the mail will be deleted (during server restart). A value of "-1" means unlimited storage.

"system_remittance_expire_time_hours" (int) -

The storage time of the system money transfer (sent by the system, not by the player) in hours. After this time, the mail will be deleted (during server restart). A value of "-1" means unlimited storage.

"remittance_expire_time_hours" (int) -

The storage time of the money transfer (sent by the player) in hours. After this time, the mail will be returned to the sender (during server restart). A value of "-1" means unlimited storage.

"system_package_expire_time_hours" (int) -

The storage time of the system package (sent by the system, not by the player) in hours. After this time, the mail will be deleted (during server restart). A value of "-1" means unlimited storage.

"package_expire_time_hours" (int) -

Parcel storage time (sent by the player) in hours. After this time, the mail will be returned to the sender (during server restart). A value of "-1" means unlimited storage.

"package_with_cod_expire_time_hours" (int) -

The storage time of the cash on delivery parcel (sent by the player) in hours. After this time, the mail will be returned to the sender (during server restart). A value of "-1" means unlimited storage.

"mail_sending_delay_seconds" (int) -

Cooldown of player mail sending in seconds. This value can be overridden by the privilege system.

"remittance_max_value" (long) -

Maximum amount of money transfer per mail. This value can be overridden by the privilege system.

"package_max_amount" (int) -

The maximum number of items in a package for a player. When set to "-1", the maximum stack size of the item will be used. This value can be overridden by the privilege system.

"package_with_cod_max_value" (long) -

The maximum value of cash on delivery. This value can be overridden by the privilege system.

"letter_postage_value" (long) -

Postage for sending a letter. This value can be overridden by the privilege system.

"remittance_postage_percent" (int) -

Money transfer postage as a percentage of the transfer amount. This value can be overridden by the privilege system.

"package_postage_value" (long) -

Parcel sending postage. This value can be overridden by the privilege system.

"package_with_cod_postage_percent" (int) -

Commission on the sale of an item sent by cash on delivery as a percentage of the specified value. When sending a parcel by cash on delivery, the sender will be charged a postage for sending the parcel. This value can be overridden by the privilege system.
